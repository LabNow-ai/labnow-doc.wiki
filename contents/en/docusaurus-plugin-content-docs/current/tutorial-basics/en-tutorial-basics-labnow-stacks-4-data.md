---
sidebar_position: 14
id: labnow-stacks-4-data
slug: /tutorial-basics/labnow-stacks-4-data
---
# LabNow Stacks - Data

The [Lab Foundation database workflow](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-db.yml) builds PostgreSQL images for major versions 16, 17, and 18.

| Image                                                   | Workflow-defined contents                                                                                                                             |
| :------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `postgres-16`, `postgres-17`, `postgres-18`             | Based on the corresponding upstream `postgres:<major>-bookworm` image, with the LabNow base environment and Python 3.13.                              |
| `postgres-16-ext`, `postgres-17-ext`, `postgres-18-ext` | Corresponding PostgreSQL image with additional extensions, including `pg_search`, `pgroonga`, `pgvectorscale`, Apache AGE, `pg_duckdb`, and `pg_net`. |

The workflow builds each major version from a matrix and publishes to the registry configured by `REGISTRY_DST` (default: `quay.io`). See the linked workflow and [extension Dockerfile](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_db_postgres/postgres-ext.Dockerfile) for the current details.
