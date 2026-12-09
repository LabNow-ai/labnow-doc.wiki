---
sidebar_position: 14
id: labnow-stacks-4-data
slug: /tutorial-basics/labnow-stacks-4-data
---
# LabNow Stacks - Data

[Lab Foundation 数据库工作流](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker-db.yml)会构建 PostgreSQL 16、17 和 18 的镜像。

| 镜像                                                    | 工作流定义的内容                                                                                               |
| :---------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| `postgres-16`、`postgres-17`、`postgres-18`             | 基于对应的上游 `postgres:<major>-bookworm` 镜像，并加入 LabNow 基础环境和 Python 3.13。                                   |
| `postgres-16-ext`、`postgres-17-ext`、`postgres-18-ext` | 对应 PostgreSQL 镜像的扩展版本，包含 `pg_search`、`pgroonga`、`pgvectorscale`、Apache AGE、`pg_duckdb` 和 `pg_net` 等扩展。 |

工作流通过矩阵构建各 PostgreSQL 主版本，并发布到 `REGISTRY_DST` 指定的镜像仓库（默认为 `quay.io`）。当前构建细节请参阅上方工作流和[扩展镜像 Dockerfile](https://github.com/LabNow-ai/lab-foundation/blob/main/docker_db_postgres/postgres-ext.Dockerfile)。
