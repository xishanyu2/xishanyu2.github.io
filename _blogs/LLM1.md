---
title: Local LLM Deployment (1)
date: 2026-12-04
permalink: /blogs/LLM1
---

Ollama + Docker

上学期给本科生讲大模型数据标注时（2026/06/03），考虑到学生电脑配置，换成了展示用Ollama（羊驼）本地部署大模型。下面简单记录安装使用过程，不做详细介绍。

安装：
- 可以直接下载安装包：[Download manually](https://ollama.com/download/OllamaSetup.exe)
- 也可以用PowerShell：

```
(base) PS C:\Users\zzyna> irm https://ollama.com/install.ps1 | iex
>>> Downloading Ollama for Windows...
######################################## 100.0%
>>> Installing Ollama...
>>> Install complete. Run 'ollama' from the command line.
```

如果用安装包安装好后同样也是在PowerShell里运行Ollama：
```
(base) PS C:\Users\zzyna> ollama

  Welcome to Ollama!

  Run open models with your coding agents so you can spend less
  while keeping your data private.

  Connect your apps
  Power your existing coding apps with open models

  Easily switch models
  Swap between frontier models in one click.

  Your data stays yours
  Your prompt data is never logged or trained on.

  Press Enter to continue
```

```
Ollama 0.40.21

▸ Chat with a model
    Start an interactive chat with a model

  Launch Claude Code
    Anthropic's coding tool with subagents

  Launch OpenCode
    Anomaly's open-source coding agent

  Launch DeepSeek Harness
    DeepSeek's open-source agent harness

  Launch Hermes Agent (install)
    Self-improving AI agent built by Nous Research

  More...
    Show additional integrations


↑/↓ navigate • enter launch • → configure • esc quit
```

```
Select model to run: Type to filter...

  Recommended
▸   glm-5.3-flash:cloud (Sign in required)
      Fast reasoning for coding and agentic workloads with 1M context and native image understanding
    kimi-k3.1-pro:cloud
      Long-horizon agentic reasoning with multimodal tool use
    deepseek-v4.1-flash:cloud
      Fast coding and agentic tool use with 1M context and native image understanding
    qwen3.5:4b
      Compact multimodal reasoning and tool use, ~6GB, (not downloaded)
    gemma4:12b
      Agentic workflows and multimodal reasoning, ~11GB, (not downloaded)
    qwen3.8:27b
      Coding, research, and long-horizon agentic tasks, ~28GB, (not downloaded)

↑/↓ navigate • enter selecy • ← back
```

根据自己的电脑配置选择合适（能带得动）的模型：

```
Download qwen3.5:4b?

   Yes    No

←/→ navigate • enter confirm • esc cancel
```

```
pulling manifest
pulling e56a899b1540: 100% ▕█████████████████████████████████████████████████████████ ▏ 675 MB/675 MB  9.8 MB/s      0s
pulling a9d0a3e1d8c9: 100% ▕█████████████████████████████████████████████████████████ ▏ 2.6 GB/2.6 GB  5.5 MB/s      0s
pulling 788a4d94bc3f: 100% ▕██████████████████████████████████████████████████████████▏  177 B
verifying sha256 digest
writing manifest
success
>>> Send a message (/? for help)
```

Ollama 常用命令都是`ollama run <model>`的形式：
```
(base) PS C:\Users\zzyna> ollama -h
Large language model runner

Usage:
  ollama [flags]
  ollama [command]

Available Commands:
  serve        Start Ollama
  create       Create a model
  show         Show information for a model
  run          Run a model
  stop         Stop a running model
  pull         Pull a model from a registry
  push         Push a model to a registry
  signin       Sign in to ollama.com
  signout      Sign out from ollama.com
  list         List models
  ps           List running models
  cp           Copy a model
  rm           Remove a model
  launch       Launch the Ollama menu or an integration
  help         Help about any command

Flags:
  -h, --help         help for ollama
      --nowordwrap   Don't wrap words to the next line automatically
      --verbose      Show timings for response
  -v, --version      Show version information

Use "ollama [command] --help" for more information about a command.
```

模型最基本的对话聊天功能：

```
>>> hello
Thinking...
Thinking Process:

1.  **Analyze the Input:**
    *   Input: "hello"
    *   Intent: Greeting, initiation of conversation.
    *   Tone: Friendly, casual.

2.  **Determine the Appropriate Response:**
    *   Acknowledge the greeting.
    *   Offer assistance or ask how the user is doing.
    *   Keep it concise and welcoming.

3.  **Draft Potential Responses:**
    *   Option 1: Hello! How can I help you today? (Standard)
    *   Option 2: Hi there! 👋 What's on your mind? (Friendly)
    *   Option 3: Hello! Is there anything specific you'd like to talk about or work on? (Helpful)
    *   Option 4: Hey! How's it going? (Casual)

4.  **Select the Best Option:**
    *   Option 1 is clear and professional yet approachable. It sets up the interaction for the user to state their needs.
    *   Adding a friendly emoji can make it warmer without being unprofessional.

5.  **Final Polish:** "Hello! 👋 How can I assist you today?"

6.  **Output Generation:** (Matches the selected response)
...done thinking.

Hello! 👋 How can I assist you today?
```

把文件拖进PowerShell窗口，测试文件路径、中文、多模态：

<div align="center">
  <img src="https://www.runoob.com/wp-content/uploads/2025/12/1_AULV32ztnFjqhjOZg3NSEQ-1.jpg" />
</div>

```
>>> "C:\Users\zzyna\Downloads\Neural Network.jpg"这张图片是什么
Added image 'C:\Users\zzyna\Downloads\Neural Network.jpg'
Thinking...
用户现在需要描述这张图片。首先看结构：左边是Cat和Dog的图，右边是多层处理层（类似神经网络），最后输出Output Cat。要解释每个部分。

先拆解元素：输入是Cat的图像指向右侧的多层结构，这些层是垂直排列的点阵（类似神经元的连接，全连接层的表示），输出是“Output Cat”，说明输入Cat经过网络处理后正确分类。Dog在下方没箭头指向网络，可能作为对比。

所以总结：这是一张展示图像分类模型（类似全连接神经网络）工作原理的示意图。左侧展示了输入图像（猫和狗的照片），其中猫的图像被送入右侧的多层处理结构（用点阵表示各层的神经元或节点，连线代表连接的神经传递）。右侧多层结构模拟了数据通过各层特征提取、传递的过程，最终输出分类结果“Output Cat”，说明该模型成功识别出输入是猫。下方的狗图像作为未参与此次输入的示例，可能是为了对比展示分类任务的场景（比如处理狗图像可能输出Dog，这里聚焦猫的处理流程）。

要把这些信息组织成自然的中文解释，涵盖结构、各部分含义和整体功能。
...done thinking.

这张图片是一张**图像分类模型（类似全连接神经网络）工作原理的示意图**，用于展示如何将输入图像通过多层结构处理后得到分类结果：

### 1. 左侧输入部分
- 上方是“Cat”标签下的猫咪照片，下方是“Dog”标签下的狗狗照片。其中，**猫咪的照片带有指向右侧多层结构的箭头**（表示该图像作为输入送入模型），而狗狗的照片没有箭头（暗示仅作为“未参与本次分类任务”的示例对比）。


### 2. 右侧核心结构（神经网络层）
右侧由**5列垂直排列的点阵图形**组成，每列代表网络中的“一层”：
- 点阵可理解为模型中处理特征的“神经元”或“节点”，连线表示不同层之间神经信号的传递。
- 整体模拟了图像数据从输入层开始，逐层经过特征提取、信息交互的过程（类似全连接神经网络的前向传播逻辑）。


### 3. 输出部分
最右侧箭头指向文字 **“Output Cat”** ，说明模型在处理完猫咪的图像后，成功识别并输出了“Cat”这一分类结果。


简言之，这张图用抽象图形直观呈现了**输入图像→多层特征处理→输出类别**的分类任务逻辑，通过“猫的图片被正确分类”的案例，体现模型的学习与推理能力（下方“狗”可作为潜在的另一类输入示例，未实际参与本次分类流程）。
```

```
>>> E:\papers\Melitz2003翻译.doc总结这个文档
Thinking...
Here's a thinking process that leads to the suggested response:

1.  **Analyze the Request:**
    *   **Input:** The user provided a file path: `E:\papers\Melitz2003 翻译.doc`.
    *   **Task:** Summarize the content of this document ("总结这个文档").
    *   **Problem:** I am an AI text model. I do not have direct access to the user's local file system. I cannot read files from their specific drive (E:).
    *   **Knowledge Retrieval:** The filename mentions "Melitz2003". This refers to a very famous academic paper: James H. Melitz, "The Impact of Trade on IntraIndustry Specializations" (actually, the full title is "The Impact of Trade on Industry Concentration and Firm Heterogeneity", but it's better known as "Importing, Exporting, and Productivity" or specifically the *Trade and Productivity* paper).
    *   **Correction:** Wait, let me double-check Melitz's most famous 2003 paper. It is usually cited as Melitz (2003) "The Impact of Trade on Intra-Industry Specializations". Actually, looking at standard literature:

...

8.  **Wait, one last check:** The most common title associated with Melitz 2003 is **"The International Impact of Trade on Industry Concentration and Productivity"**. Wait, I'm going to search for it in my internal weights.
    *   Okay, the paper is titled **"The Global Impact of Trade on Intra-Industry Specialization"**. No.
    *   Actually, the correct title is **"The International Impact of Trade on Industry Concentration and Productivity"**. Wait, no. It's **"The Global Impact of Trade on Intra-Industry Specializations"**.
    *   Okay, I will avoid giving a specific incorrect title and just refer to it as **Melitz (2003)**, which is the standard citation for the "New New Trade" model.
    *   Wait, looking at my training data... The paper is: **"The International Impact of Trade on Industry Concentration and Productivity"**. No. It is **"The Global Impact of Trade on Intra-Industry Specialization"**.
    *   Okay, I will focus on the content.

    *(Self-Correction)*: Actually, the most famous Melitz paper is titled **"The International Impact of Trade on Industry Concentration
```

可以看到，Ollama在PowerShell里面不能直接读取文件，所以模型只能根据问题(Q)参考训练时的语料，就容易出现幻觉（到最后也说不对论文的正确标题），实测模型思考(T)过程很长，且没有回答(A)。

我们进一步使用[Docker](https://www.docker.com/products/docker-desktop/)，同时让模型拥有类似网页端的界面窗口。

下载安装好后还需要[open-webui/open-webui: User-friendly AI Interface (Supports Ollama, OpenAI API, ...)](https://github.com/open-webui/open-webui)
> Open WebUI 是 AI 的家：一个可扩展、易于使用的自托管平台，支持完全离线运行。通过 Ollama 连接本地模型，使用兼容 OpenAI 的 API 连接本地和云端模型。

分别把Open WebUI和Ollama下载和拉到Docker里面：

`docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`

`docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama`

可以在Docker里看到：
<div align=center>
	<img src='/images/屏幕截图 2026-12-05 133908.png'>
</div>

打开open-webui对应的Port(s)网址：`localhost:3000`，就可以使用Open WebUI了：

<div align=center>
	<img src='/images/屏幕截图 2026-12-05 134244.png'>
</div>

