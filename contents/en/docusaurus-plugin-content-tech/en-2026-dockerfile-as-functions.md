---
slug: dockerfile-as-functions
date: 2026-12-11
title: "Dockerfile as Functions: A Composable, Reusable Image Build Pattern"
description: "Move repeated component installation logic into shell functions and compose the required components in a Dockerfile."
authors: [haobibo]
tags: [LabNow, docs]
---
# Dockerfile as Functions: A Composable, Reusable Image Build Pattern

If twenty images maintain separate Node.js installation logic, one security update may require modifying twenty Dockerfiles. Moving repeated installation steps into shared scripts concentrates changes in one place, after which only images that use that component need rebuilding.

<!-- truncate -->

## Organize Installation Steps as Functions

Write installation procedures for Node.js, Python, Caddy, or other components as independently callable shell functions. The Dockerfile still declares the base image, build arguments, and installation order. Its `RUN` instructions load the scripts and invoke the functions required by the current image. In Lab Foundation, `base.Dockerfile` loads `script-setup-core.sh` and `script-setup-sys.sh` before calling installation functions. `core.Dockerfile` calls the appropriate functions according to the selected component configuration. [Lab Foundation base image definition](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_base/base.Dockerfile) · [Core image definition](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_core/core.Dockerfile)

Script reuse and image-layer reuse can be used together. Different images can share identical base layers. When the base image changes from Debian to Ubuntu or the build target changes from `amd64` to `arm64`, teams must still verify package names, system dependencies, and upstream binaries for compatibility. Shared scripts make it possible to manage these differences centrally. [Docker build cache](https://docs.docker.com/build/cache/) · [Docker multi-platform builds](https://docs.docker.com/build/building/multi-platform/)

## Update Images with a Pipeline

Update dependencies, rebuild and test images, then deploy the new builds on a regular schedule. Managing dependency and base-image versions makes it possible to trace what changed in an update and to rebuild with the same configuration when needed. [Docker image build practices](https://docs.docker.com/build/building/best-practices/#rebuild-your-images-often)
