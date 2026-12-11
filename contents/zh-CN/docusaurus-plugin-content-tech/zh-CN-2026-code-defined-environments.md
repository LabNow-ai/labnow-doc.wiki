---
slug: code-defined-environments
date: 2026-12-11
title: 代码定义环境：容器化工程的哲学与价值
description: 把环境定义纳入版本控制，让团队能够重建、审查和验证开发环境。
authors: [haobibo]
tags: [LabNow, docs]
---
# 代码定义环境：容器化工程的哲学与价值

“在我机器上能跑”往往源于代码之外的差异，例如系统库版本、环境变量或某次手动安装。程序可以从 Git 重新检出，那台机器上的环境却很难照原样重建。物理机时代，团队用部署文档记录配置。虚拟机让整个操作系统可以通过镜像分发。容器又把运行时和应用依赖打包成可构建、可分发的镜像，让团队更容易追踪环境从何而来。 [LinuxServer.io 容器入门](https://docs.linuxserver.io/general/containers-101/)

<!-- truncate -->

## 从维护好的镜像开始

每次从 `ubuntu:latest` 起步，再手动安装和配置同一套组件，会让多个项目重复处理相似的问题。Bitnami 和 LinuxServer.io 等镜像项目把常见软件的安装、默认配置和运行约定集中维护。团队可以先复用合适的现有镜像。多个项目需要共享特定工具链、包版本或权限约定时，就可以把这些选择写进自己维护的基础镜像。 [Bitnami 镜像](https://bitnami.com/) · [LinuxServer.io 镜像文档](https://docs.linuxserver.io/)

## 把环境变更纳入代码审查

将 Dockerfile 和安装脚本纳入 Git 后，团队可以审查依赖升级，重建历史版本，也可以在 CI 中验证镜像是否还能启动。开发、测试和生产可以复用同一套构建基础，再分别声明端口、挂载和运行参数。固定关键依赖和基础镜像版本，也能减少重建同一提交时发生的版本漂移。 [LabNow 容器化开发与 DevOps 实践](/tech/2025-labnow-dev-container-practice) · [Docker 镜像构建实践](https://docs.docker.com/build/building/best-practices/#pin-base-image-versions)
