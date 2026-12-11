---
slug: local-https
date: 2026-12-11
title: 本地开发也要 HTTPS：mkcert、OpenResty 与 *.localtest.me
description: 在 macOS 或 Windows + WSL 中用 mkcert 签发本地开发证书，并通过 Docker 中的 OpenResty 按子域转发 HTTPS 请求。
authors: [haobibo]
tags: [LabNow, docs]
---
# 本地开发也要 HTTPS：mkcert、OpenResty 与 \*.localtest.me

本地调试单点登录、OAuth 回调、Secure Cookie 或 Service Worker 时，经常需要用 HTTPS 模拟生产环境。这个方案适用于 macOS 和 Windows + WSL，通过 `mkcert` 创建本地 CA，用 `localtest.me` 解析开发域名，并由 OpenResty 统一终结 HTTPS。

<!-- truncate -->

下面是可以配置的开发域名，无需手动修改 `hosts`。文中的 OpenResty 配置包含 `cas` 和 `xyx` 两个子域，`api` 可按同样的方式添加。

```text
https://cas.localtest.me
https://xyx.localtest.me
https://api.localtest.me
```

## 一、先理解逻辑：谁负责什么

这套方案由四部分组成：

1. **DNS**：`localtest.me` 及其子域名解析到 `127.0.0.1`，无需 hosts 或本地 DNS。

2. **信任**：`mkcert` 创建本地 CA，并将 CA 加入宿主机的受信任根证书库。

3. **证书**：使用该 CA 签发 `*.localtest.me`，由 OpenResty 加载。

4. **分流**：OpenResty 在 443 终结 HTTPS，再按域名转发到不同后端。

```mermaid
flowchart LR
    DNS["localtest.me DNS<br/>*.localtest.me → 127.0.0.1"]
    MK["mkcert<br/>本地开发 CA"]

    subgraph HOST["宿主机 (Mac / Windows)"]
        B["浏览器 Chrome / Edge"]
        T["受信任的根证书库"]
        M["Mihomo / Clash<br/>可选"]
    end

    subgraph DOCKER["容器 (Docker)"]
        G["OpenResty<br/>HTTPS · 按域名分流"]
        A1["后端应用 cas"]
        A2["后端应用 xyx"]
    end

    DNS -->|"127.0.0.1"| B
    MK -->|"rootCA.pem"| T
    MK -->|"*.localtest.me.crt/key"| G
    T -.->|"验证证书"| B
    B -->|"HTTPS :443"| G
    G -->|"HTTP"| A1
    G -->|"HTTP"| A2
```

最容易踩的坑是：**谁验证证书，CA 就必须安装在哪里。** Windows + WSL 中浏览器运行在 Windows，因此不能只在 WSL 中安装 CA。

### 为什么不用 `*.localhost`

`.localhost` 有浏览器和操作系统层面的特殊处理。实际在 Windows + WSL 环境中，即使 `*.localhost` 证书本身正确，也可能遇到 Windows Schannel 的主机名匹配问题。

`localtest.me` 则是普通公网域名，更适合配合标准 wildcard 证书使用。

## 二、准备根证书和证书

### macOS

```bash
brew install mkcert
mkcert -install
```

### Windows + WSL

```bash
sudo apt install -y mkcert libnss3-tools
mkcert -install

cp "$(mkcert -CAROOT)/rootCA.pem" \
  /mnt/c/Users/Public/mkcert-rootCA.pem
```

然后在 PowerShell 中导入：

```powershell
Import-Certificate `
  -FilePath 'C:\Users\Public\mkcert-rootCA.pem' `
  -CertStoreLocation Cert:\CurrentUser\Root
```

只需导入 `rootCA.pem`。`rootCA-key.pem` 是 CA 私钥，可以签发受信任的证书，应留在生成它的开发机上。

### 生成站点证书

```bash
mkdir -pv certs && cd certs

mkcert \
  -cert-file './_.localtest.me.crt' \
  -key-file './_.localtest.me.key' \
  localtest.me \
  '*.localtest.me' \
  127.0.0.1 \
  ::1
```

文件名里的 `_` 只是表示 wildcard `*` 的命名约定。

检查证书：

```bash
openssl x509 \
  -in ./_.localtest.me.crt \
  -noout -subject -issuer -ext subjectAltName
```

应包含：

```text
DNS:localtest.me
DNS:*.localtest.me
```

`*.localtest.me` 可以匹配 `cas.localtest.me`，但不能匹配 `a.cas.localtest.me`。

## 三、用 OpenResty 容器做 HTTPS 入口

项目目录：

```text
.
├── certs/
│   ├── _.localtest.me.crt
│   └── _.localtest.me.key
├── docker-compose.yml
└── nginx.conf
```

**`docker-compose.yml`**

```yaml
services:
  gateway:
    image: quay.io/labnow/openresty:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/opt/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/ssl:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

如果在 Apple Silicon 上拉取镜像时提示没有 `linux/arm64` 构建，在 `gateway` 下与 `image` 同级加上 `platform: linux/amd64`，让 Docker Desktop 运行 amd64 版本。

**`nginx.conf`**

```nginx
events {}

http {
    ssl_certificate     /etc/nginx/ssl/_.localtest.me.crt;
    ssl_certificate_key /etc/nginx/ssl/_.localtest.me.key;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    server {
        listen 80;
        server_name localtest.me *.localtest.me;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name cas.localtest.me;
        location / {
            proxy_pass http://host.docker.internal:8000;
        }
    }

    server {
        listen 443 ssl;
        server_name xyx.localtest.me;
        location / {
            proxy_pass http://host.docker.internal:3000;
        }
    }
}
```

在 `docker-compose.yml` 所在目录运行 `docker compose up -d`，然后访问：

```text
https://cas.localtest.me
https://xyx.localtest.me
```

新增子域时，只需要增加一个 `server` 块，然后：

```bash
docker compose exec gateway nginx -s reload
```

## 四、Mihomo / Clash 开启后无法访问

这是 `localtest.me` 与 `localhost` 方案相比需要特别注意的一点。如果关闭 Mihomo：

```text
cas.localtest.me → 127.0.0.1
```

但开启 TUN + Fake-IP 后变成：

```text
cas.localtest.me → 198.18.x.x
```

说明 DNS 被 Fake-IP 接管了。

将本地开发域名加入 `fake-ip-filter`：

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-filter:
    - "localtest.me"
    - "*.localtest.me"
```

然后重新加载配置并测试：

```powershell
Resolve-DnsName cas.localtest.me
curl.exe -v https://cas.localtest.me/
```

重点是确认最终得到：

```text
127.0.0.1
```

而不是：

```text
198.18.x.x
```

`fake-ip-filter` 让这些域名使用正常的 DNS 查询。若配置了 `nameserver`、`fallback` 或 `nameserver-policy`，仍需确认查询返回 `127.0.0.1`。

### Windows + WSL 的 DNS 不一定相同

排查 Windows 浏览器时，应优先使用 Windows：

```powershell
Resolve-DnsName cas.localtest.me
curl.exe -v https://cas.localtest.me/
```

而：

```bash
getent ahosts cas.localtest.me
```

测试的是 WSL 自己的 DNS 路径。

两者可能经过不同的 DNS / TUN / 代理链路，因此不要仅根据 WSL 的结果判断 Windows Chrome / Edge。

## 五、常见问题

### 浏览器仍然提示不安全

按顺序检查：

1. CA 是否安装在浏览器所在的宿主机；

2. `Resolve-DnsName` 是否得到 `127.0.0.1`；

3. 证书 SAN 是否包含 `*.localtest.me`；

4. 是否完全重启浏览器；

5. 是否开启 Mihomo / Clash Fake-IP；

6. Firefox 是否需要启用 `security.enterprise_roots.enabled`。

按 DNS、TCP、TLS 证书、OpenResty、后端的顺序排查。例如：

```powershell
Resolve-DnsName cas.localtest.me
Test-NetConnection cas.localtest.me -Port 443
curl.exe -v https://cas.localtest.me/
```

### 容器中无法访问 `cas.localtest.me`

容器之间使用 Compose 服务名来访问，例如：

```text
http://casdoor:8000
```

需要访问宿主机时使用：

```text
http://host.docker.internal:8000
```

### 跨子域共享 Cookie

使用：

```text
cas.localtest.me
app.localtest.me
api.localtest.me
```

可以模拟真实生产环境的跨子域场景，例如：

```http
Domain=.localtest.me
```

同时注意 `Secure`、`SameSite`、`Path` 等 Cookie 属性。

### 443 端口被占用

Windows：

```powershell
netstat -ano | findstr :443
```

或者：

```powershell
Get-NetTCPConnection -LocalPort 443
```

WSL 环境下看到的监听进程也可能是 `wslrelay` 等 Windows → WSL 端口转发进程，不一定就是 OpenResty 本身。

## 六、小结

这套方案可以概括为：

```text
localtest.me
    ↓
127.0.0.1
    ↓
OpenResty :443
    ↓
按域名分流
    ├── cas.localtest.me
    ├── xyx.localtest.me
    └── api.localtest.me
```

其中：

* `localtest.me`：解决本地 DNS；

* `mkcert`：解决 HTTPS 证书和信任；

* OpenResty：解决 HTTPS 终结和域名分流；

* Docker：提供统一的本地 Gateway；

* Mihomo / Clash：需要通过 `fake-ip-filter` 排除本地开发域名。

最重要的两个原则：

> **谁验证证书，CA 就安装在哪里。**
>
> **遇到访问问题，先查 DNS，再查 TLS，最后查 OpenResty 和后端。**

这套方案只适用于本地开发。`rootCA-key.pem` 不要提交到仓库，也不要拷贝给其他人。
