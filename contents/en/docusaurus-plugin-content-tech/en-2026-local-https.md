---
slug: local-https
date: 2026-12-11
title: "Local Development with HTTPS: mkcert, OpenResty, and *.localtest.me"
description: "Issue local development certificates with mkcert on macOS or Windows + WSL, then route HTTPS requests by subdomain through OpenResty in Docker."
authors: [haobibo]
tags: [LabNow, docs]
---
# Local Development with HTTPS: mkcert, OpenResty, and \*.localtest.me

Local testing for single sign-on, OAuth callbacks, secure cookies, or service workers often requires HTTPS to approximate production. This setup targets macOS and Windows + WSL: `mkcert` creates a local certificate authority, `localtest.me` resolves development domains, and OpenResty terminates HTTPS centrally.

<!-- truncate -->

The development domains below require no manual `hosts` edits. The OpenResty configuration in this article includes the `cas` and `xyx` subdomains; `api` can be added in the same way.

```text
https://cas.localtest.me
https://xyx.localtest.me
https://api.localtest.me
```

## 1. Understand the Components

This setup consists of four parts:

1. **DNS**: `localtest.me` and its subdomains resolve to `127.0.0.1`, with no hosts-file or local-DNS configuration.

2. **Trust**: `mkcert` creates a local CA and installs it in the host's trusted root certificate store.

3. **Certificate**: the CA issues `*.localtest.me`, which OpenResty loads.

4. **Routing**: OpenResty terminates HTTPS on port 443 and forwards requests to different backends based on hostname.

```mermaid
flowchart LR
    DNS["localtest.me DNS<br/>*.localtest.me → 127.0.0.1"]
    MK["mkcert<br/>Local development CA"]

    subgraph HOST["Host (Mac / Windows)"]
        B["Browser: Chrome / Edge"]
        T["Trusted root certificate store"]
        M["Mihomo / Clash<br/>Optional"]
    end

    subgraph DOCKER["Container (Docker)"]
        G["OpenResty<br/>HTTPS termination and routing"]
        A1["Backend: cas"]
        A2["Backend: xyx"]
    end

    DNS -->|"127.0.0.1"| B
    MK -->|"rootCA.pem"| T
    MK -->|"*.localtest.me.crt/key"| G
    T -.->|"Validate certificate"| B
    B -->|"HTTPS :443"| G
    G -->|"HTTP"| A1
    G -->|"HTTP"| A2
```

The most common mistake is: **the CA must be installed where the certificate is verified.** In Windows + WSL, the browser runs on Windows, so installing the CA only inside WSL is insufficient.

### Why Not `*.localhost`?

`.localhost` has special browser and operating-system behavior. In Windows + WSL, even a correct `*.localhost` certificate can encounter Windows Schannel hostname-matching issues.

`localtest.me` is an ordinary public domain and works better with a standard wildcard certificate.

## 2. Prepare the Root and Site Certificates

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

Then import it in PowerShell:

```powershell
Import-Certificate `
  -FilePath 'C:\Users\Public\mkcert-rootCA.pem' `
  -CertStoreLocation Cert:\CurrentUser\Root
```

Import only `rootCA.pem`. `rootCA-key.pem` is the CA private key and can issue trusted certificates, so keep it on the development machine that generated it.

### Generate the Site Certificate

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

The `_` in the filename is a naming convention that represents the wildcard `*`.

Inspect the certificate:

```bash
openssl x509 \
  -in ./_.localtest.me.crt \
  -noout -subject -issuer -ext subjectAltName
```

It should include:

```text
DNS:localtest.me
DNS:*.localtest.me
```

`*.localtest.me` matches `cas.localtest.me`, but not `a.cas.localtest.me`.

## 3. Use an OpenResty Container as the HTTPS Gateway

Project directory:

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

If Apple Silicon reports that no `linux/arm64` image is available, add `platform: linux/amd64` beside `image` under `gateway` so Docker Desktop runs the AMD64 build.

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

From the directory containing `docker-compose.yml`, run `docker compose up -d`, then open:

```text
https://cas.localtest.me
https://xyx.localtest.me
```

To add a subdomain, add a `server` block and reload:

```bash
docker compose exec gateway nginx -s reload
```

## 4. Unreachable with Mihomo or Clash Enabled

This is a key difference from a `localhost`-based setup. With Mihomo disabled:

```text
cas.localtest.me → 127.0.0.1
```

With TUN + Fake-IP enabled, it becomes:

```text
cas.localtest.me → 198.18.x.x
```

The DNS result was intercepted by Fake-IP.

Add the local development domains to `fake-ip-filter`:

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-filter:
    - "localtest.me"
    - "*.localtest.me"
```

Reload the configuration and test:

```powershell
Resolve-DnsName cas.localtest.me
curl.exe -v https://cas.localtest.me/
```

Confirm that the final result is:

```text
127.0.0.1
```

instead of:

```text
198.18.x.x
```

`fake-ip-filter` makes these domains use normal DNS queries. If `nameserver`, `fallback`, or `nameserver-policy` is configured, verify that DNS still returns `127.0.0.1`.

### Windows and WSL May Use Different DNS Paths

When troubleshooting a Windows browser, run checks in Windows:

```powershell
Resolve-DnsName cas.localtest.me
curl.exe -v https://cas.localtest.me/
```

and in WSL:

```bash
getent ahosts cas.localtest.me
```

tests WSL's own DNS path.

The two hosts may use different DNS, TUN, or proxy paths, so do not judge Windows Chrome or Edge from WSL results alone.

## 5. Troubleshooting

### The Browser Still Reports an Insecure Connection

Check in this order:

1. Is the CA installed on the host running the browser?

2. Does `Resolve-DnsName` return `127.0.0.1`?

3. Does the certificate SAN include `*.localtest.me`?

4. Was the browser fully restarted?

5. Is Mihomo or Clash Fake-IP enabled?

6. Does Firefox need `security.enterprise_roots.enabled`?

Troubleshoot in this order: DNS, TCP, TLS certificate, OpenResty, and backend. For example:

```powershell
Resolve-DnsName cas.localtest.me
Test-NetConnection cas.localtest.me -Port 443
curl.exe -v https://cas.localtest.me/
```

### A Container Cannot Reach `cas.localtest.me`

Containers should use Compose service names to reach one another, for example:

```text
http://casdoor:8000
```

Use the host gateway to reach the host:

```text
http://host.docker.internal:8000
```

### Sharing Cookies Across Subdomains

Using:

```text
cas.localtest.me
app.localtest.me
api.localtest.me
```

can simulate cross-subdomain scenarios from production, for example:

```http
Domain=.localtest.me
```

Also verify Cookie attributes such as `Secure`, `SameSite`, and `Path`.

### Port 443 Is Already in Use

On Windows:

```powershell
netstat -ano | findstr :443
```

Or:

```powershell
Get-NetTCPConnection -LocalPort 443
```

A listener visible inside WSL may belong to Windows-to-WSL forwarding such as `wslrelay`; it may not be OpenResty itself.

## 6. Summary

This setup can be summarized as:

```text
localtest.me
    ↓
127.0.0.1
    ↓
OpenResty :443
    ↓
Route by hostname
    ├── cas.localtest.me
    ├── xyx.localtest.me
    └── api.localtest.me
```

The components are:

* `localtest.me` resolves local DNS.

* `mkcert` provides HTTPS certificates and trust.

* OpenResty terminates HTTPS and routes by domain.

* Docker provides a consistent local gateway.

* Mihomo or Clash requires `fake-ip-filter` for the local development domains.

The two most important principles are:

> **Where the certificate is verified is where the CA must be installed.**
>
> **When access fails, check DNS first, then TLS, and finally OpenResty and the backend.**

This setup is for local development only. Do not commit or share `rootCA-key.pem`.
