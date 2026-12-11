---
slug: cloud-ide-workstation
date: 2026-12-11
title: "云端多 IDE 工作站：一个容器内的开发环境"
description: "用基础镜像、Supervisord 和 Caddy 在同一个容器内组织 JupyterLab、VS Code、RStudio Server 和 Shiny Server。"
authors: [haobibo]
tags: [LabNow, docs]
---
# 云端多 IDE 工作站：一个容器内的开发环境

数据科学家可以从浏览器打开部署在云端 GPU 机器上的 JupyterLab。团队可以在公司内网或远程计算节点使用统一的开发环境。开发者也可以打开同一个工作区，查看 AI Agent 写入的代码和任务产物。这些场景的共同需求，是在计算和数据所在的地方提供浏览器可访问的工具。

<!-- truncate -->

## 工作站的三层结构

1. **基础镜像**提供语言运行时、依赖和 IDE。镜像变体可以选用不同的基础环境，并共享同一套镜像构建流程。 [镜像构建模式](/tech/dockerfile-as-functions)
2. **进程管理**由 Go 版 Supervisord 负责。每个 IDE 对应一个服务进程，由它启动并按配置管理退出和重启。 [容器内多进程管理](/tech/container-process-management)
3. **浏览器入口**由 Caddy 提供。它根据请求路径，把流量转发给容器内对应的服务，各 IDE 可以使用各自的端口。 [labnow-open 的 Caddy 路由](https://github.com/LabNow-ai/labnow-open/tree/main/src/labnow-open-etc/CaddyRoutes)

## labnow-open 的路由示例

以 `labnow-open` 的配置为例，安装了相应服务的镜像会注册下列进程和路由。JupyterLab 接收未匹配到其他服务的请求。表中的路径按未设置额外前缀的情况展示。 [labnow-open](https://github.com/LabNow-ai/labnow-open)

| 工具                   | 浏览器路径       | 容器内端口  |
| -------------------- | ----------- | ------ |
| JupyterLab           | 默认入口        | `8888` |
| VS Code（code-server） | `/vscode/`  | `9999` |
| RStudio Server       | `/rserver/` | `8787` |
| Shiny Server         | `/rshiny/`  | `3838` |

增加一个 IDE 时，除了安装服务和准备启动命令，还要注册 Supervisord 进程并配置 Caddy 路由。Caddy 可以把多个服务收敛到统一入口。若要让它们共享访问控制，应在对外入口配置认证，并确保请求无法绕过它直接访问后端端口。
