---
sidebar_position: 12
id: labnow-stacks-2-gpu
slug: /tutorial-basics/labnow-stacks-2-gpu
---
# LabNow Stacks - GPU

The [Lab Foundation GPU workflow](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-gpu.yml) defines the GPU-enabled images below. The versions and aliases reflect the current workflow.

## Lab Foundation GPU images

| Image                         | Workflow-defined contents                                                                                    |
| :---------------------------- | :----------------------------------------------------------------------------------------------------------- |
| `cuda_12.6`, `cuda`           | CUDA 12.6.3 with cuDNN development libraries on Ubuntu 24.04; `cuda` is an alias of `cuda_12.6`.             |
| `cuda_12.8`                   | CUDA 12.8.1 with cuDNN development libraries on Ubuntu 24.04.                                                |
| `tf2`                         | TensorFlow profile built on CUDA 12.6 (`tf2-cuda126` in the workflow).                                       |
| `torch`                       | PyTorch profile built on CUDA 12.8 (`torch-cuda128` in the workflow).                                        |
| `paddle-3.0`                  | PaddlePaddle 3.0 profile built on CUDA 12.6.                                                                 |
| `py-nlp`, `py-cv`             | Python NLP and computer-vision profiles built on CUDA 12.8 with PyTorch.                                     |
| `full-cuda-12.8`, `core-cuda` | Full Python, R, Node.js, Java, and LaTeX profiles on CUDA 12.8; `core-cuda` is an alias of `full-cuda-12.8`. |
| `nvidia-ctk`                  | Container image that packages `libnvidia-container` assets for copying into a mounted directory.             |

## GPU development environment

The [Lab Dev workflow](https://github.com/LabNow-ai/lab-dev/blob/main/.github/workflows/build-docker.yml) also builds `cuda-dev`, based on `core-cuda`, with JupyterLab, kernels, extensions, and VS Code. It is also published as `full-cuda`.

The image registry is configurable through `REGISTRY_DST` (default: `quay.io`). Refer to the linked workflows for current tags and build profiles.
