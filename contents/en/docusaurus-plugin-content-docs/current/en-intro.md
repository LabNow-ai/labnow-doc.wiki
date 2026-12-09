---
sidebar_position: 1
id: intro
slug: /intro
---
# Quick Start

Create a cloud Lab from a template and open its tools in your browser. This walkthrough uses the Open Data Science template and JupyterLab.

## 1. Sign in and choose a template

1. Open the [LabNow Console](https://labnow.cn/console/dashboard/) and sign in to your LabNow account.
2. In the sidebar, go to **Labs → Lab Template**.
3. Select **Open Data Science Environment** and click **Use this template**. See the [Lab Templates guide](en-lab-templates) for the other environments.

## 2. Create your Lab

1. Give your Lab a name if you want to identify it easily in **My Labs**.
2. Choose a compute option available on your plan and review the **Auto Shutdown** setting.
3. Click **Create Lab**. When the Lab is ready, the Console opens its details page.

## 3. Open JupyterLab

1. Under **Services** on the Lab details page, find **JupyterLab**. If it is stopped, click **Start** and wait for it to be ready.
2. Click **Open** to launch JupyterLab in a new tab. Create a Python notebook and run `print("Hello, LabNow!")` to verify the environment.
3. To return later, go to **Labs → My Labs**. To stop the Lab after saving your work, use **Stop Lab** on its details page. Use **Start Lab** when you want to resume.

## Related guides

* Compare the environments and open Linux Desktop or Obsidian in [Lab Templates](en-lab-templates).
* Check availability before connecting a model provider in [TokenGrid](en-tokengrid).
* To run an environment on your own machine or server, start with [Docker Self-Hosting](en-tutorial-basics-docker-quick-start), then explore the [LabNow Open Docker guide](https://github.com/LabNow-ai/labnow-open#quick-start) and [LabNow development images](en-tutorial-basics-labnow-stacks-5-dev).
