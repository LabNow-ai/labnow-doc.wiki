---
slug: container-network-localization
date: 2026-12-11
title: "Adapt Containers to Cloud Networks: Localization and Mirror Acceleration"
description: "Keep package-manager mirror settings separate so one base image can work across different network environments."
authors: [haobibo]
tags: [LabNow, docs]
---
# Adapt Containers to Cloud Networks: Localization and Mirror Acceleration

The same Dockerfile may build successfully locally but time out in another cloud region with `pip install` or `apt-get update`. An image defines the software and configuration inside a container, while package managers still depend on the current network to reach repositories. Manually changing configuration for every environment makes deployment procedures difficult to reuse.

<!-- truncate -->

## Leave Region-Specific Configuration to Localization Scripts

A base image can retain generic defaults and keep mirror configuration in scripts that are applied only when needed. The build process or container startup process selects the configuration for the target network. Apply it before installation if packages are downloaded during a build. Apply it at startup if package repositories are accessed after the container starts.

Lab Foundation's `script-localize.sh` reads the profile name from a command-line argument or the `PROFILE_LOCALIZE` environment variable and uses `default` when neither is specified. Profile scripts centrally configure mirrors for tools such as APT, PyPI, and npm. The project includes public-network and VPC profiles for Alibaba Cloud and Tencent Cloud; the deployment environment and mirror reachability determine the appropriate choice. [Localization script](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_atom/work/script-localize.sh) · [Mirror profiles](https://github.com/LabNow-ai/lab-foundation/tree/main/docker_atom/work/localize)

This lets the same image be reused across environments. Keeping mirror selection in explicit build or startup parameters also makes it easier to determine which configuration was in effect when a download failed.
