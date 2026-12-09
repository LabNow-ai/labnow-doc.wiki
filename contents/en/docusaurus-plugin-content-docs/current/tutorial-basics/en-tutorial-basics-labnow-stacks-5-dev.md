---
sidebar_position: 15
id: labnow-stacks-5-dev
slug: /tutorial-basics/labnow-stacks-5-dev
---
# LabNow Stacks - Lab Dev

The [Lab Dev build workflow](https://github.com/LabNow-ai/lab-dev/blob/main/.github/workflows/build-docker.yml) builds development environments and service images.

## Development environments

| Image                   | Base and workflow configuration                                                                                           |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| `base-dev`, `developer` | `base-dev` is built from `node` with JupyterLab, kernels, extensions, and VS Code; `developer` is an alias of `base-dev`. |
| `data-science-dev`      | Based on `data-science-stack`, with JupyterLab, kernels, extensions, VS Code, RStudio, and RShiny.                        |
| `full-stack-dev`        | Based on `full-stack`, with JupyterLab, kernels, extensions, VS Code, RStudio, and RShiny.                                |

The GPU-enabled `cuda-dev` image (also published as `full-cuda`) is listed on the separate [GPU stacks](en-tutorial-basics-labnow-stacks-2-gpu) page.

## Other service images

The same workflow also builds `clash`, `gui-linux`, `casdoor`, `keycloak`, `dev-hub`, `dev-hub-traefik`, `openresty`, `searxng`, `storebox`, `logent`, `nocobase`, `coder`, `openclaw`, `hermes`, `ignis`, and `litellm`. Their build definitions and current configuration are maintained in the linked workflow.
