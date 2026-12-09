---
sidebar_position: 13
id: labnow-stacks-3-kube
slug: /tutorial-basics/labnow-stacks-3-kube
---
# LabNow Stacks - Kubernetes

Lab Foundation 的 [Kubernetes 工作流](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-kube.yml)会构建以下镜像：

| 镜像           | 构建定义                                                                                                                     | 内容                                                         |
| :----------- | :----------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------- |
| `k3s-ctk`    | [`k3s-ctk.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_kube/k3s-ctk.Dockerfile)             | K3s 发行文件、`kubectl`、Helm 和 k9s。镜像将文件放在 `/opt/k3s`，供复制到挂载目录。 |
| `k0s-ctk`    | [`k0s-ctk.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_kube/k0s-ctk.Dockerfile)             | K0s 发行文件、`kubectl`、Helm 和 k9s。镜像将文件放在 `/opt/k0s`，供复制到挂载目录。 |
| `docker-kit` | [`docker-kit.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_docker_kit/docker-kit.Dockerfile) | 包含 `yq`、Docker Compose 和 image-syncer 等工具，供工作流同步镜像使用。      |

工作流使用 `K8S_VERSION=1.37.1` 构建 K3s 和 K0s，并发布 `latest` 与对应版本标签。目标镜像仓库可通过 `REGISTRY_DST` 配置，默认值为 `quay.io`。
