---
title: Local LLM Deployment (2)
date: 2026-12-04
permalink: /blogs/LLM2
---

LM Studio + DeepSeek Harness

1、下载LM Studio：[Download LM Studio and Bionic](https://lmstudio.ai/download)  
注意不要下成LM Studio Bionic，下载后点击安装。

2、运行LM Studio：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 083619.png'>
</div>

打开后自动推荐下载`gemma-4-e4b`体验：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 083645.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-04 090151.png'>
</div>

3、新建一个对话，加载`gemma-4-e4b`：
<div align=center>
	<img src='/images/Pasted image 20261204091224.png'>
</div>

---

先打个招呼看看是否成功安装加载：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 085815.png'>
</div>

---

测测多模态能力：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 090042.png'>
</div>

---

在LM Studio里我们能输入文件/文件路径（如上一步的图片）:
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 090622.png'>
</div>

---

但没有办法输出（生成）文件：
<div align=center>
	<img src='/images/Pasted image 20261204090424.png'>
</div>

<div align=center>
	<img src='/images/Pasted image 20261204090533.png'>
</div>

---

4、在Model Search里可以选择其它模型，这里我们选择`qwen3.8-27b`下载：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 091537.png'>
</div>

---

[Qwen3.8-Flash-Next：全新架构，迈向极致性价比](https://qwen.ai/blog?id=qwen3.8-flash-next)

<div align=center>
	<img src='/images/score.png'>
</div>

---

2026-08-14: Qwen3.8-27B is now available on [Hugging Face](https://huggingface.co/collections/Qwen/qwen38) and [ModelScope](https://www.modelscope.cn/collections/Qwen/Qwen38)
> Hugging Face 是全球最大的 AI 模型开源社区，ModelScope 是国内阿里主导的魔搭社区，两者都是模型托管平台，Hugging Face 侧重国际生态和前沿模型，ModelScope 侧重中文场景和国内下载速度。

<div align=center>
	<img src='/images/Pasted image 20261204094238.png'>
</div>

---

<div align=center>
	<img src='/images/Pasted image 20261204094320.png'>
</div>

---

5、接下来我们给模型套一个Agent“外壳”，下载DSH：[DeepSeek Harness｜共探智能上限](https://www.deepseek.com/harness/)  
安装好后登录，不需要充API，点击左下角头像进入设置：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 095342.png'>
</div>

点击「添加模型供应商」，「自定义模型 API」：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 095750.png'>
</div>

「Provider ID」随便填一个（但一定要有），比如`lmstudio`  
「显示名称」是在上一张图里模型显示的名称，随便填比如`lmstudio`  
「API 协议」保持/选择「OpenAI Chat Completions」  
「API 密钥」随便填  
「API 地址」在LM Studio里，在Model Server里「Reachable at:」，复制后填入DSH时需要在写成`http://127.0.0.1:1234/v1`  
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 102740.png'>
</div>
> 先加载模型(Load Model)选择下载好的`qwen3.8-27b`，再点状态(status)：Stopped->(Starting)->Running

点击「添加模型」，「模型ID」写`qwen/qwen3.8-27b`（即上图中各个模型llm后的蓝色字段）  
「显示名称」是在DSH界面换选时显示的名称可以填`Qwen3.8-27B`：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 10243.png'>
</div>

保存后可以在DSH界面选择我们已经本地部署好的`qwen3.8-27b`：
<div align=center>
	<img src='/images/屏幕截图 2026-12-04 103817.png'>
</div>

6、同样测试是否能简单对话：
<div align=center>
	<img src='/images/Pasted image 20261204104223.png'>
</div>

---

需要在LM Studio里修该上下文长度：在左下角点击齿轮图标进入设置，Context Length（上下文长度）把数值从`8192`手动改成更大，重新加载模型让新配置生效。
<div align=center>
	<img src='/images/Pasted image 20261204182519.png'>
</div>

---

重新测试：
<div align=center>
	<img src='/images/Pasted image 20261204104248.png'>
</div>

这样我们就能用DSH这个Agent，只不过模型“大脑”接的是Qwen3.8-27B，但已经能够长出“手脚”操作和新建、修改电脑文件了！
