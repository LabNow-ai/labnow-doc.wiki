---
sidebar_position: 12
id: labnow-stacks-2-gpu
slug: /tutorial-basics/labnow-stacks-2-gpu
---
# LabNow Stacks - GPU

[Lab Foundation GPU 工作流](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-gpu.yml)定义了以下 GPU 镜像。版本和别名以当前工作流配置为准。

## Lab Foundation GPU 镜像

| 镜像                           | 工作流定义的内容                                                                              |
| :--------------------------- | :------------------------------------------------------------------------------------ |
| `cuda_12.6`、`cuda`           | Ubuntu 24.04 上的 CUDA 12.6.3 与 cuDNN 开发库；`cuda` 是 `cuda_12.6` 的别名。                     |
| `cuda_12.8`                  | Ubuntu 24.04 上的 CUDA 12.8.1 与 cuDNN 开发库。                                              |
| `tf2`                        | 基于 CUDA 12.6 构建的 TensorFlow 配置（工作流中的名称为 `tf2-cuda126`）。                               |
| `torch`                      | 基于 CUDA 12.8 构建的 PyTorch 配置（工作流中的名称为 `torch-cuda128`）。                                |
| `paddle-3.0`                 | 基于 CUDA 12.6 构建的 PaddlePaddle 3.0 配置。                                                 |
| `py-nlp`、`py-cv`             | 基于 CUDA 12.8 和 PyTorch 构建的 Python NLP 与计算机视觉配置。                                       |
| `full-cuda-12.8`、`core-cuda` | 基于 CUDA 12.8 的完整 Python、R、Node.js、Java 和 LaTeX 配置；`core-cuda` 是 `full-cuda-12.8` 的别名。 |
| `nvidia-ctk`                 | 打包 `libnvidia-container` 文件、供复制到挂载目录的容器镜像。                                            |

## GPU 开发环境

[Lab Dev 工作流](https://github.com/LabNow-ai/lab-dev/blob/main/.github/workflows/build-docker.yml)还会构建基于 `core-cuda` 的 `cuda-dev`，其中包含 JupyterLab、kernels、extensions 和 VS Code。该镜像也以 `full-cuda` 发布。

镜像仓库可通过 `REGISTRY_DST` 配置（默认为 `quay.io`）。当前标签和构建配置请参阅上述工作流。
