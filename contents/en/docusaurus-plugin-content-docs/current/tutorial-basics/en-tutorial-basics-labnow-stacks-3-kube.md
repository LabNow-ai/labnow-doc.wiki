---
sidebar_position: 13
id: labnow-stacks-3-kube
slug: /tutorial-basics/labnow-stacks-3-kube
---
# LabNow Stacks - Kubernetes

The [Kubernetes workflow](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-kube.yml) in Lab Foundation builds the following images:

| Image        | Build definition                                                                                                         | Contents                                                                                                                             |
| :----------- | :----------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `k3s-ctk`    | [`k3s-ctk.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_kube/k3s-ctk.Dockerfile)             | K3s distribution assets, `kubectl`, Helm, and k9s. The image contains the files under `/opt/k3s` for copying to a mounted directory. |
| `k0s-ctk`    | [`k0s-ctk.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_kube/k0s-ctk.Dockerfile)             | K0s distribution assets, `kubectl`, Helm, and k9s. The image contains the files under `/opt/k0s` for copying to a mounted directory. |
| `docker-kit` | [`docker-kit.Dockerfile`](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_docker_kit/docker-kit.Dockerfile) | Utilities including `yq`, Docker Compose, and the image-syncer used by the workflow to mirror images.                                |

The workflow builds K3s and K0s with `K8S_VERSION=1.37.1` and publishes `latest` and version-specific tags. The destination registry is configurable through `REGISTRY_DST` and defaults to `quay.io`.
