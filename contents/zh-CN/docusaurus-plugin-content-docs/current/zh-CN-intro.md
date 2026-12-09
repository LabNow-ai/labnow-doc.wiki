---
sidebar_position: 1
id: intro
slug: /intro
---
# 快速开始

从模板创建一个云端 Lab，即可在浏览器里使用其中的工具。本指南以开放数据科学环境和 JupyterLab 为例。

## 1. 登录并选择模板

1. 打开 [LabNow 控制台](https://labnow.cn/console/dashboard/)，登录你的 LabNow 账号。
2. 在侧栏进入 **Labs → Lab模板**。
3. 选择**开放数据科学环境**，点击**使用此模板**。其他环境见 [Lab 模板指南](zh-CN-lab-templates)。

## 2. 创建 Lab

1. 可以给 Lab 起个名字，方便在 **My Labs** 中找到它。
2. 选择当前套餐下可用的计算资源，并按需设置**自动休眠**。
3. 点击**创建Lab**。Lab 就绪后，控制台会打开它的详情页。

## 3. 打开 JupyterLab

1. 在 Lab 详情页的**服务管理**中找到 **JupyterLab**。如果服务处于停止状态，先点**启动**，等待服务就绪。
2. 点击**打开**，在新标签页中进入 JupyterLab。新建一个 Python 笔记本，运行 `print("Hello, LabNow!")`，确认环境可以正常执行代码。
3. 下次使用时，从 **Labs → My Labs** 找到这个 Lab。用完后先保存工作，再在详情页点击**停止Lab**。继续使用时点击**启动Lab**。

## 相关指南

* 对比环境选项，了解如何打开 Linux 桌面或 Obsidian，见 [Lab 模板](zh-CN-lab-templates)。
* 接入模型前，先在 [TokenGrid](zh-CN-tokengrid) 查看开放状态。
* 如需在自己的电脑或服务器上运行环境，请先阅读 [Docker 自托管指南](zh-CN-tutorial-basics-docker-quick-start)，再参考 [LabNow Open Docker 指南](https://github.com/LabNow-ai/labnow-open#quick-start)和 [LabNow 开发环境镜像](zh-CN-tutorial-basics-labnow-stacks-5-dev)。
