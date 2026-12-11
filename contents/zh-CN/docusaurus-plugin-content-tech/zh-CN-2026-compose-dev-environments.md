---
slug: compose-dev-environments
date: 2026-12-11
title: 用 Docker Compose 定义开发环境
description: 通过开发用的 Compose 文件统一项目服务、依赖和工作目录，并显式管理开发环境与生产环境之间的差异。
authors: [haobibo]
tags: [LabNow, docs]
---
# 用 Docker Compose 定义开发环境

开发容器让团队共享系统依赖、语言版本和工具。Dev Container 是一套开放规范，可以在编辑器和命令行工具中使用，也支持基于 Docker Compose 定义环境。当团队已经用 Compose 管理应用、数据库和缓存，开发者又主要通过终端进入环境时，可以直接维护一份开发用的 Compose 文件。 [Dev Container 规范概览](https://containers.dev/overview) · [VS Code 开发容器文档](https://code.visualstudio.com/docs/devcontainers/create-dev-container)

<!-- truncate -->

## 为开发场景声明所需服务

在 `docker-compose.DEV.yml` 中声明开发需要的服务、环境变量和端口，将本地工作目录挂载到容器后，就能在宿主机编辑代码，在统一环境里运行它。启动后进入相应的容器。将 `<container>` 替换为实际容器名。

```bash
docker compose -f docker-compose.DEV.yml up -d
docker exec -it <container> bash
```

LabNow Open 的开发配置采用了这一模式。它声明了开发镜像，映射应用端口，并将代码目录挂载进容器。团队成员可以从自己习惯的编辑器使用同一套容器环境。 [LabNow Open 开发配置](https://github.com/LabNow-ai/labnow-open/blob/main/tool/cicd/docker-compose.labnow-open.DEV.yml)

## 让开发与生产共享构建基础

开发和生产可以复用同一套基础镜像或公共服务配置，并分别声明源码挂载、调试端口等差异。这样既能缩小运行环境之间的差距，也让评审者清楚看到哪些设置只在开发时启用。Compose 支持通过多份文件合并公共配置和环境专用配置。 [Docker Compose 配置合并](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
