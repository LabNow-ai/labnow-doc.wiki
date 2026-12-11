---
slug: cloud-ide-workstation
date: 2026-12-11
title: "Cloud IDE Workstation: Multiple IDEs in One Container"
description: "Organize JupyterLab, VS Code, RStudio Server, and Shiny Server in one container with a base image, Supervisord, and Caddy."
authors: [haobibo]
tags: [LabNow, docs]
---
# Cloud IDE Workstation: Multiple IDEs in One Container

Data scientists can open JupyterLab from a browser on a cloud GPU machine. Teams can use a consistent development environment inside a corporate network or on a remote compute node. Developers can also open the same workspace to inspect code and task artifacts written by AI agents. These scenarios share a need to provide browser-accessible tools where compute and data reside.

<!-- truncate -->

## Three Layers of the Workstation

1. **Base image**: provides language runtimes, dependencies, and IDEs. Image variants can use different base environments while sharing the same image build process. [Image build pattern](/tech/dockerfile-as-functions)
2. **Process management**: Go-based Supervisord starts each IDE service and manages exit and restart behavior according to configuration. [Managing multiple processes in a container](/tech/container-process-management)
3. **Browser entry point**: Caddy forwards traffic to the matching in-container service based on the request path. Each IDE may use its own upstream port. [Caddy routes in labnow-open](https://github.com/LabNow-ai/labnow-open/tree/main/src/labnow-open-etc/CaddyRoutes)

## Routing Example in labnow-open

In the `labnow-open` configuration, an image with the corresponding services registers the processes and routes below. JupyterLab receives requests that do not match any other service. The paths assume no additional prefix is configured. [labnow-open](https://github.com/LabNow-ai/labnow-open)

| Tool | Browser path | Container port |
| ---- | ------------ | -------------- |
| JupyterLab | Default entry | `8888` |
| VS Code (code-server) | `/vscode/` | `9999` |
| RStudio Server | `/rserver/` | `8787` |
| Shiny Server | `/rshiny/` | `3838` |

When adding an IDE, install the service and prepare its startup command, then register a Supervisord process and configure a Caddy route. Caddy can aggregate multiple services behind one entry point. To share access control across them, configure authentication at the external entry point and ensure that requests cannot bypass it to reach backend ports directly.
