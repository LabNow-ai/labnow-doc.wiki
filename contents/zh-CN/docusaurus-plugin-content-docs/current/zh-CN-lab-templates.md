---
sidebar_position: 2
id: lab-templates
slug: /lab-templates
---
# Lab 模板

模板决定 Lab 预装的工具和服务。第一次使用 LabNow，可以先看[快速开始](zh-CN-intro)。

## 选择模板

| 模板                                                                            | 适用场景                                                         |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [通用开发环境](https://labnow.ai/portal/zh/labs/labnow/labnow-open-dev/)            | 在 JupyterLab 或 VS Code 中用 Python 或 Node.js 开发。               |
| [开放数据科学环境](https://labnow.ai/portal/zh/labs/labnow/labnow-open-data-science/) | 使用 Python、R 或 Julia 分析数据，可打开 JupyterLab、RStudio 和 Shiny 等工具。 |
| [OpenClaw](https://labnow.ai/portal/zh/labs/labnow/labnow-open-openclaw/)     | 在自己的 Lab 中运行 OpenClaw。                                       |
| [Hermes](https://labnow.ai/portal/zh/labs/labnow/labnow-open-hermes/)         | 运行 Hermes 智能体，并在浏览器中打开其面板。                                   |
| [Linux 桌面](https://labnow.ai/portal/zh/labs/labnow/labnow-open-gui/)          | 在浏览器里使用 Linux 桌面应用。                                          |
| [Obsidian](https://labnow.ai/portal/zh/labs/labnow/labnow-open-ignis/)        | 在浏览器里打开和编辑 Obsidian 笔记库。                                     |

## 创建 Lab 并打开服务

1. 登录控制台，进入 **Labs → Lab模板**，在所选模板上点击**使用此模板**。
2. 从账户可选的算力配置中选择一项，创建 Lab。
3. Lab 运行后，在 **My Labs** 进入该 Lab，找到**服务管理**中的对应服务并点击**打开**。如果服务已停止，先点击**启动**。

创建 OpenClaw 或 Hermes Lab 时，如果账户可以使用**自动模型访问**且有已保存的可选路由，可以在此选择模型路由。配置方式见 [TokenGrid](zh-CN-tokengrid)。

## Linux 桌面

用 **Linux 桌面**模板创建 Lab，在 Lab 详情页打开 Linux 桌面服务。桌面加载后，就可以在浏览器中用鼠标和键盘打开应用。

## Obsidian

用 **Obsidian** 模板创建 Lab，在 Lab 详情页打开笔记服务。打开 Lab 中已有的笔记库（vault），或新建笔记库，然后创建一条 Markdown 笔记。
