---
sidebar_position: 11
id: labnow-stacks-1-foundation
slug: /tutorial-basics/labnow-stacks-1-foundation
---
# LabNow Stacks - Foundation

[Lab Foundation 构建工作流](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker.yml)定义了以下标准镜像。GPU 镜像已单独整理在 [GPU Stacks](zh-CN-tutorial-basics-labnow-stacks-2-gpu)。

## 基础与语言环境

| 镜像                                       | 工作流定义的内容                                           |
| :--------------------------------------- | :------------------------------------------------- |
| `atom`                                   | 基于 Ubuntu 的基础镜像，包含基础工具。                            |
| `base`                                   | 常用系统工具与 Python 3.13；工作流将 `python-3.13` 别名为 `base`。 |
| `python-3.7`、`python-3.13`、`python-3.14` | 对应版本的 Python 基础镜像。                                 |
| `node`、`bun`                             | Node.js 与 Bun 环境。                                  |
| `jdk`                                    | Java 镜像，构建 JDK 8、17、25、27；`jdk` 别名指向 JDK 17。       |
| `go`、`go-stack`                          | Go 环境；`go-stack` 还包含基础 Node.js 环境。                 |
| `julia`、`rust`                           | Julia 与 Rust 环境。                                   |

## 标准软件栈

| 镜像                   | 构建配置与说明                                                                                      |
| :------------------- | :------------------------------------------------------------------------------------------- |
| `core`               | 综合 Python、R、Node.js、Java 和 LaTeX 配置，包含 Python 数据科学、数据库、NLP、计算机视觉、化学、TensorFlow 和 PyTorch 配置。 |
| `py-data`            | Python 数据科学、MKL 和数据库配置。                                                                      |
| `py-chem`            | Python 数据科学、MKL、化学和 PyTorch 配置。                                                              |
| `py-std`             | Python 数据科学、MKL、数据库、NLP、计算机视觉和化学配置。                                                          |
| `py-jdk`             | Python 标准配置加 Java。                                                                           |
| `r-base`、`r-std`     | 基础 R 配置；`r-std` 包含 R 基础与数据科学配置，并带有 Java。                                                     |
| `data-science-stack` | Python 基础与数据库、R 基础与数据科学、Node.js 和 Julia。                                                     |
| `full-stack`         | Python 基础与数据库、R 基础与数据科学、Node.js、带 Maven 的 Java、Julia、Go 和 Rust。                              |

工作流将镜像发布到 `REGISTRY_DST` 指定的仓库（默认为 `quay.io`）。镜像及构建配置可能更新，请以链接中的工作流为准。
