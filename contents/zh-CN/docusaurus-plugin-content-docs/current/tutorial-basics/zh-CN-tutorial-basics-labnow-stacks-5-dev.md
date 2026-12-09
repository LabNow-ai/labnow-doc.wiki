---
sidebar_position: 15
id: labnow-stacks-5-dev
slug: /tutorial-basics/labnow-stacks-5-dev
---
# LabNow Stacks - Lab Dev

[Lab Dev 构建工作流](https://github.com/LabNow-ai/lab-dev/blob/main/.github/workflows/build-docker.yml)会构建开发环境和服务镜像。

## 开发环境

| 镜像                     | 基础镜像与工作流配置                                                                                       |
| :--------------------- | :----------------------------------------------------------------------------------------------- |
| `base-dev`、`developer` | `base-dev` 基于 `node` 构建，包含 JupyterLab、kernels、extensions 和 VS Code；`developer` 是 `base-dev` 的别名。 |
| `data-science-dev`     | 基于 `data-science-stack`，包含 JupyterLab、kernels、extensions、VS Code、RStudio 和 RShiny。               |
| `full-stack-dev`       | 基于 `full-stack`，包含 JupyterLab、kernels、extensions、VS Code、RStudio 和 RShiny。                       |

支持 GPU 的 `cuda-dev` 镜像（也以 `full-cuda` 发布）单独列在 [GPU Stacks](zh-CN-tutorial-basics-labnow-stacks-2-gpu) 页面。

## 其他服务镜像

同一工作流还会构建 `clash`、`gui-linux`、`casdoor`、`keycloak`、`dev-hub`、`dev-hub-traefik`、`openresty`、`searxng`、`storebox`、`logent`、`nocobase`、`coder`、`openclaw`、`hermes`、`ignis` 和 `litellm`。各镜像的构建定义与当前配置请参阅上方工作流。
