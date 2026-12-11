---
slug: containers-as-agent-sandboxes
date: 2026-12-11
title: "容器作为 AI Agent 的沙箱"
description: "为 AI Agent 提供可重建的任务环境，并明确容器隔离、工作区和网络访问的边界。"
authors: [haobibo]
tags: [LabNow, docs]
---
# 容器作为 AI Agent 的沙箱

AI Agent 需要运行命令、安装依赖、访问获准的网络服务，并把结果写入工作区。容器可以为每个任务提供一份从同一基础镜像启动的环境，让这些操作在明确的权限和资源范围内进行。任务结束后可以移除容器，需要保留的日志和结果则单独保存。

<!-- truncate -->

## 从镜像创建任务环境

把常用语言和工具放进基础镜像。任务还缺少特定依赖时，可以在权限允许的范围内调用镜像内已有的 `install_*` 函数，复用镜像构建阶段的安装逻辑。新任务从基础镜像重新开始，写入容器可写层的临时安装和改动随旧容器删除。挂载的工作区和外部存储各自管理保留范围。 [镜像构建模式](/tech/dockerfile-as-functions)

Agent、IDE 和日志进程若需要随任务一起启动和停止，可以由 Supervisord 统一管理。开发者通过浏览器 IDE 查看工作区的变更和任务日志，需要时再接手。 [容器内多进程管理](/tech/container-process-management) · [云端多 IDE 工作站](/tech/cloud-ide-workstation)

## 按任务风险设置隔离边界

常规 Linux 容器共享宿主内核，隔离强度取决于运行时权限、文件挂载和网络策略。按任务授予最少权限，只开放必要的工作区和获准的网络服务，并避免把宿主 Docker 套接字或敏感目录交给任务容器。面对不可信代码或租户之间需要强隔离的场景，可根据风险选用更强的运行边界，例如独立虚拟机。 [Docker Engine 安全文档](https://docs.docker.com/engine/security/)
