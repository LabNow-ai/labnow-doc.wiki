---
slug: container-process-management
date: 2026-12-11
title: "容器内多进程管理：如何选择 Supervisord"
description: "什么情况下适合在容器内运行多个进程，以及如何选择 Python 或 Go 版 Supervisord。"
authors: [haobibo]
tags: [LabNow, docs]
---
# 容器内多进程管理：如何选择 Supervisord

Docker 建议按服务划分容器，让每个容器承担一项职责。同一服务本身可以启动多个工作进程。需要把几个服务一起交付时，可以考虑让它们在同一个容器中运行。 [Docker 多进程容器文档](https://docs.docker.com/engine/containers/multi-service_container/)

<!-- truncate -->

## 什么时候放在同一个容器里

容器里的 Caddy 和 Python 应用可以一起提供 Web 入口。JupyterLab、code-server 和 RStudio Server 可以组成一套开发工作站，共用工作目录和语言环境。Agent 及其日志采集进程也可以随任务一起启动和停止。

这些场景的共同点是，服务通常共享文件、网络或生命周期，可以作为一个单元维护。若各服务需要独立扩容、升级或隔离故障，拆成独立容器更合适。

## 让进程管理器负责生命周期

由 `supervisord` 以前台进程启动容器内的服务，可以集中管理启动顺序、异常退出后的重启策略和日志输出。停止容器时，应确认各子进程收到预期的停止信号，并能在超时前退出。启动顺序只能保证进程先后启动，服务何时能处理请求还要看它的就绪状态。

## 如何在 Python 版和 Go 版之间选择

镜像已经包含 Python、团队已有配置时，可以沿用 Python 版 Supervisor。对于没有 Python 的精简镜像，Go 版可以用一个编译好的可执行文件运行，减少额外的运行时依赖。切换实现时，需要核对现有配置、日志输出和停止行为。 [Python 版 Supervisor](https://supervisord.org/) · [Go 版上游实现](https://github.com/ochinchina/supervisord)

LabNow 在 Steven Ou（`ochinchina`）的 Go 版实现基础上维护了自己的版本，仓库许可证保留了上游署名。 [LabNow Supervisord](https://github.com/LabNow-ai/supervisord) · [许可证](https://github.com/LabNow-ai/supervisord/blob/main/LICENSE)
