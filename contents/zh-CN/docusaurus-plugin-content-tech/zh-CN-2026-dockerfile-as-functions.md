---
slug: dockerfile-as-functions
date: 2026-12-11
title: Dockerfile as Functions：可组合、可复用的镜像构建模式
description: 将重复的组件安装逻辑移入 Shell 函数，再由 Dockerfile 组合所需的组件。
authors: [haobibo]
tags: [LabNow, docs]
---
# Dockerfile as Functions：可组合、可复用的镜像构建模式

如果二十个镜像各自维护一份 Node.js 安装逻辑，一次安全更新就可能涉及二十份 Dockerfile。把重复的安装步骤收进共享脚本，可以把变更集中在一处，再让需要该组件的镜像重新构建。

<!-- truncate -->

## 用函数组织安装步骤

把 Node.js、Python 或 Caddy 的安装配置写成可独立调用的 Shell 函数。Dockerfile 仍然负责声明基础镜像、构建参数和安装顺序，`RUN` 指令加载脚本，再调用当前镜像需要的函数。以 Lab Foundation 为例，`base.Dockerfile` 加载 `script-setup-core.sh` 和 `script-setup-sys.sh` 后调用安装函数。`core.Dockerfile` 则按所选的组件配置调用对应函数。 [Lab Foundation 的基础镜像定义](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_base/base.Dockerfile) · [核心镜像定义](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_core/core.Dockerfile)

脚本复用与镜像层复用可以同时使用。相同的基础层可以由不同镜像共享。当基础镜像从 Debian 换成 Ubuntu，或者构建目标从 `amd64` 换成 `arm64`，仍要确认包名、系统依赖和上游二进制是否兼容。共享脚本让这些差异可以集中处理。 [Docker 构建缓存](https://docs.docker.com/build/cache/) · [Docker 多平台构建](https://docs.docker.com/build/building/multi-platform/)

## 用流水线更新镜像

定期更新依赖、重建并测试镜像，然后部署新构建的版本。将依赖版本和基础镜像版本纳入管理，可以追溯某次更新究竟引入了哪些变化，也能在需要时用同一份配置重建。 [Docker 镜像构建实践](https://docs.docker.com/build/building/best-practices/#rebuild-your-images-often)
