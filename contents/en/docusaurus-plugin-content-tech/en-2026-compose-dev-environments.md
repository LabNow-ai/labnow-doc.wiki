---
slug: compose-dev-environments
date: 2026-12-11
title: "Define Development Environments with Docker Compose"
description: "Use development Compose files to standardize project services, dependencies, and working directories while explicitly managing differences from production."
authors: [haobibo]
tags: [LabNow, docs]
---
# Define Development Environments with Docker Compose

Development containers let teams share system dependencies, language versions, and tools. The Dev Container open specification works across editors and command-line tools and supports environments defined with Docker Compose. When a team already uses Compose to manage an application, database, and cache, and developers primarily enter the environment through a terminal, maintaining a dedicated development Compose file is straightforward. [Dev Container specification overview](https://containers.dev/overview) · [VS Code development containers documentation](https://code.visualstudio.com/docs/devcontainers/create-dev-container)

<!-- truncate -->

## Declare Services for Development

Declare development services, environment variables, and ports in `docker-compose.DEV.yml`, then mount the local working directory into the container. This lets developers edit code on the host and run it in a consistent environment. After startup, enter the relevant container. Replace `<container>` with the actual container name.

```bash
docker compose -f docker-compose.DEV.yml up -d
docker exec -it <container> bash
```

LabNow Open uses this pattern. Its configuration declares a development image, maps application ports, and mounts the source directory into the container. Team members can use the same container environment from their preferred editor. [LabNow Open development configuration](https://github.com/LabNow-ai/labnow-open/blob/main/tool/cicd/docker-compose.labnow-open.DEV.yml)

## Share a Build Foundation Between Development and Production

Development and production can reuse the same base images or shared service configuration while declaring differences such as source mounts and debug ports separately. This reduces the gap between environments and makes development-only settings explicit during review. Compose supports merging shared configuration with environment-specific files. [Merge Docker Compose configurations](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
