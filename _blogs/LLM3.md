---
title: Local LLM Deployment (3)
date: 2026-12-17
permalink: /blogs/LLM3
---

Strata + Hermes Agent

<div align=center>
	<img src='/images/llm.jpg'>
</div>

> 写在前面：当地时间2026年12月11日，OpenAI推出GPT-6.3 Astra，这一次可以说是把多模态玩出了一个新高度：快速搭建3D游戏和建模、靠声音和运动轨迹推测书写内容、听辨骰子点数、还原碎纸文件......  
> 黑神话悟空创始人冯骥用“惨绝人寰”来形容前沿AI带来的震撼。在AGI（人工通用智能，是一种假设的智能，指机器能够理解或学习人类能够执行的任何智力任务）爆发的前夜，我们正在经历一段阵痛期......

本期带来本地部署大模型的第三期，在上一期用大肥鱼作Agent可能面临`已达到输出token上限`的问题，本期使用[Strata](https://strata.org.cn/)，一个开源本地大模型推理引擎，主打在消费级硬件上通过GPU、内存（RAM）、CPU与固态硬盘（SSD）协同运行大规模MoE模型；配合最新的Qwen4-35B，再任选一个Agent（比如WorkBuddy），本期以Hermes Agent为例，跑通与加速研究全流程。

一、在Strata的GitHub仓库下载最新版本（Strata更新速度极快，基本一天一更新）：

[GitHub - Niko1221/Strata: Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware. · GitHub](https://github.com/Niko1221/Strata)

| 版本号             | 发布时间            | 核心更新内容                                                                         |
| --------------- | --------------- | ------------------------------------------------------------------------------ |
| **v0.2.30**     | 2026年12月12日     | 支持国内魔搭社区（ModelScope）下载源；新增Qwen4-35B-A3B v3模型文件；支持双Intel Arc显卡张量并行推理。           |
| **v0.2.31**     | 2026年12月14日     | 同步更新Mac版；新增7种Qwen4社区量化/微调模型；大体积引擎包支持16线程并行下载。                                  |
| **v0.2.32**     | 2026年12月15日~16日 | 新增ISTA-DASLab的4种Qwen4-35B-A3B K-quant量化版本，并在NVIDIA、Intel Arc与Mac平台上统一切换至主推理引擎。 |
| **v0.2.33**（最新） | 2026年12月16日~17日 | 将AMD显卡上的Qwen4-35B-A3B`.strata`档位迁移至主推理引擎；修复DFlash2草稿加载路径问题。                    |

下载对应系统的安装包后安装，打开后自动检测电脑配置并下载相应引擎：
<div align=center>
	<img src='/images/屏幕截图 2026-12-15 084150.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-16 142051.png'>
</div>

---

二、根据指引下载Qwen4-35B模型：
<div align=center>
	<img src='/images/屏幕截图 2026-12-15 101520.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-15 101627.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-15 101656.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-16 142124.png'>
</div>

下载好后如果做纯文本分析可以取消勾选图片识别能力，否则容易报错：

<div align=center>
	<img src='/images/屏幕截图 2026-12-19 161555.png'>
</div>

<div align=center>
	<img src='/images/屏幕截图 2026-12-19 161612.png'>
</div>

进入后的页面如下，可以在左下角看到下载加载的模型：
<div align=center>
	<img src='/images/屏幕截图 2026-12-17 105143.png'>
</div>

可以在｢监控｣里查看模型实时运行状态：
<div align=center>
	<img src='/images/Strata-Monitor.png'>
</div>

Strata已经是一个Agent了，但是添加文件有数量和大小限制：
<div align=center>
	<img src='/images/Pasted image 20261217111019.png'>
</div>

<div align=center>
	<img src='/images/Pasted image 20261217105938.png'>
</div>

---

三、再外接一个Agent（以Hermes为例，WorkBuddy等同理）

在官网下载安装[Hermes AI Agent by Nous Research](https://hermesagent.com/)

通过API密钥连接Strata下载的本地模型和Agent，在Strata里｢更多｣>｢API 服务｣>｢API 基础 URL｣，`http://127.0.0.1:47831/v1`复制粘贴到Agent相应的位置里即可：
<div align=center>
	<img src='/images/屏幕截图 2026-12-16 223510.png'>
</div>

---

写在后面：以下内容整理自今天和博子哥聊天时他对AI能力边界、对各行业/学科的冲击以及未来具身智能发展的看法。

1、实验科学领域：受限于物理操作，短期内难被完全取代

· AI已开始冲击实验学科： 物理、化学、医学等需要做实验的学科已受到AI冲击。  
· 实验仍需人类实操： AI无法凭空得知实验结果，不能仅靠推演，必须真拿材料去操作；因此真正做实验的工作要很多年后才可能被替代。

2、具身智能与蓝领/操作类工作：门槛极高，但一旦突破后果严重

· 具身智能还很遥远： AI与具身智能机器人结合还差得远，目前仍停留在数字层面，实体层面没大动静。  
· 白领/推演类 vs 体力类：厨师、电工、排水工、流水线工人等体力劳动者，一旦AI批量具身化就会消亡，人类唯一的优势只剩工资低，AI以后甚至可能“懒得消耗token”去做。  
· 突破后的终极威胁： 若具身智能能批量准确做实验，下一步就是挑战做手术；发展到能做精密手术，也就意味着能给AI一副身体全方位吊打人类，开枪或一招击中人类轻而易举，届时人类没有能比得过AI的地方。

3、纯推演、数据与理论学术领域：几乎被AI全面碾压

· 数学、经济金融： 纯推演或挖数据、不用做真切实验的学科，AI确实随便胜任并超越；连数学证明这种强开拓性工作都会被AI“肘击”。  
· 哲学：哲学主要靠文献阅读积累、概念定义与范畴把握、形式逻辑推演以及寻找关联并进行充分论证，而这些全是AI的“甜区”，AI比人读得多、更有逻辑，几乎所有环节都打不赢AI。

4、文学创作：最难被替代的高地

· 低端可替，高阶难替： AI写论文和网文很强，但写世界名著或极高水平文学作品不行。  
· 缺乏去味与高度： AI文章的“AI味”根本去不掉，极少看到看不出是AI且水平高的文章。

5、总体判断

· 数字层面 vs 实体层面： AI在数字、逻辑、知识储备层面已展现压倒性优势；但在实体操作层面尚未有大动静，人类暂时还保有物理实操的缓冲期。
