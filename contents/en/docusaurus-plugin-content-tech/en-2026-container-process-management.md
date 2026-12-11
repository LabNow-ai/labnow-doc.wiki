---
slug: container-process-management
date: 2026-12-11
title: "Managing Multiple Processes in Containers: Choosing Supervisord"
description: "When it makes sense to run multiple processes in one container, and how to choose between the Python and Go implementations of Supervisord."
authors: [haobibo]
tags: [LabNow, docs]
---
# Managing Multiple Processes in Containers: Choosing Supervisord

Docker recommends dividing containers by service, with each container responsible for one role. A single service can itself start multiple worker processes. When several services must be delivered together, it may be appropriate to run them in the same container. [Docker multi-service container documentation](https://docs.docker.com/engine/containers/multi-service_container/)

<!-- truncate -->

## When to Use One Container

Caddy and a Python application can provide a web entry point from the same container. JupyterLab, code-server, and RStudio Server can form a development workstation that shares working directories and language environments. An agent and its log-collection process can also start and stop with a task.

What these scenarios have in common is that the services usually share files, network resources, or lifecycle and can be maintained as one unit. If services need to scale, upgrade, or isolate failures independently, separate containers are a better fit.

## Let a Process Manager Own the Lifecycle

Starting container services with `supervisord` in the foreground centralizes startup order, restart policies for unexpected exits, and log output. When stopping a container, verify that each child process receives the expected signal and exits before the timeout. Startup order only determines when processes start; whether a service is ready to handle requests depends on its readiness state.

## Choosing the Python or Go Implementation

Use the Python implementation of Supervisor when the image already contains Python and the team has existing configuration. For minimal images without Python, the Go implementation runs from a compiled executable and removes the extra runtime dependency. When switching implementations, verify existing configuration, log output, and shutdown behavior. [Python Supervisor](https://supervisord.org/) · [Go implementation](https://github.com/ochinchina/supervisord)

LabNow maintains its own version based on Steven Ou's (`ochinchina`) Go implementation, preserving upstream attribution in the repository license. [LabNow Supervisord](https://github.com/LabNow-ai/supervisord) · [License](https://github.com/LabNow-ai/supervisord/blob/main/LICENSE)
