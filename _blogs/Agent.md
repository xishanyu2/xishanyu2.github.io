---
title: Core Insights in the AI Agent Era (2)
date: 2026-11-24
permalink: /blogs/Agent
---

What is left for people in the AGI era?

> 本文使用ChatGPT、Grok辅助写作，由本人提出论点与思考，AI负责查找补充论据。

## 一、信息爆炸与认知稀缺

AI每天都在生产海量内容，但真正有用的极少；换言之，信息密度比信息量更重要。AI降低的是信息生产成本，而不是信息甄别成本；甚至可能因为信息供给暴增，导致甄别成本上升。诺贝尔经济学奖得主赫伯特·西蒙（Herbert A. Simon）在1971年就指出：“信息的丰富意味着注意力的贫乏。”这是现代“注意力经济”（_The Attention Economy_）概念的重要源头，即：信息本身不会凭空被接收，它需要消耗人的认知资源和注意力；而信息可以快速生产、无限复制，但人的时间和注意力总量是有限的；信息越多，每个单条信息能分到的注意力就越少。瓶颈发生了转移，过去的问题常常是“找不到信息”，现在的问题则是“信息太多、没法筛选和专注”。AI时代的变化在于过去我们需要付出成本获取信息，现在我们需要付出成本判断信息。而在短视频、算法推荐和AI生成内容大量普及的当下，信息生产成本更低、分发更快，注意力争夺也更加激烈；当内容越来越多，人们刷屏、跳转和浅阅读变多，深度思考和持续专注更难维持。

加州理工学院研究人员2024年在Neuron上发表了一篇论文：《无法忍受的存在之缓慢：为什么我们的生活速度只有10比特/秒？》（_The Unbearable Slowness of Being: Why Do We Live at 10 Bits/s?_）[^1]研究指出：我们的感官系统（比如感知和运动系统）输入极快，每秒能接收约**10亿比特(1 Gbps)** 甚至更高的数据，通常采用**并行**处理的方式，能够同时处理多个信息通道；但认知与行为输出很慢，更高层次的认知处理（如决策和行为控制）这个系统采用**串行**处理的方式，一次只能处理一个信息流；所以无论是说话、打字、玩游戏还是记忆比赛，人类主动处理并输出信息的有效速率通常只落在**10比特/秒**左右（不同任务常见在5～18比特/秒之间）。按照“10比特/秒 × 24小时 × 365天 × 100年”粗略计算一个理论上限，一个人一生所学不过4GB（现实中人不会24小时不间断高速编码，大脑也不是硬盘式按比特存文件）。

> “一个本地大模型也就几十GB，完全断网的情况下，居然还能上知天文，下知地理，甚至能写代码、解数学题。”  
> “知识没有你以为的那么大。英文维基百科的纯文本压缩后大小约为26.80GB。”  
> "The entire human genome is only 3 gigabytes. Wikipedia is only 20 gigabytes. We've gotten very sloppy in our programs and forgotten that a gigabyte is actually a lot of information."

凯文·凯利（Kevin Kelly）在2026年7月的文章《潜空间作为一种新媒介》（_Latent Space as a New Medium_）[^2]中指出，大语言模型就像一个**几百GB大小的超级压缩包**，既装下了海量人类知识，也能通过内部的“潜空间”推演并创造出从未存在过的新世界。大模型把互联网和图书里的大量文本信息压缩进了高维参数中，甚至能在一张卡或单块GPU上运行推理。但需要说明的是，知识不等于文本数据，知识中还有大量无法直接编码的部分。一个人知道某个公式，与一个人能够理解它、推导它、在陌生情境中使用它，是完全不同的事情。既然人类的核心知识可以被高度压缩，几十GB量级就能覆盖相当多领域，我不禁想问：我们的学习是否还有必要呢？

当外部可调用的AI知识无限、且AI能即时调用时，继续以记忆和复述为主的学习方式边际收益极低。新的学习方式可能是：快速建立高质量的先验知识，再让AI成为验证与扩展的工具，而不是直接把AI当成知识源。人的先验知识（Prior Knowledge/background knowledge）是有效使用AI、过滤低密度信息、发现错误的关键前提，没有先验知识，AI输出就只是看起来合理的噪音；AI 越强大、越能帮你“查”和“写”，你自己脑子里已有的知识就越值钱，因为大脑只有通过已有知识才能发现错误、预测误差、真正学习。[^3]先验知识正从“需要死记硬背的现成答案”，转变为“指导AI思考的底层框架、领域直觉与判断力”。如果把所有学习都转成向AI提问，学习者可能获得答案，却没有形成能够独立调用的知识结构。因此，AI时代最重要的学习内容，不是Prompt Engineering，而是快速建立一个可迁移的认知模型。“因为最可怕的不是我们变笨，而是我们失去了辨别自己是否变笨的能力。”[^4]

同时，我认为绝大多数传统的通过课堂学习的方式已经变得效率十分低下了。[^5]传统课堂中，一个老师需要面对几十名学生，教学内容和节奏相对固定；AI让标准化知识讲解、例题生成、个性化反馈的成本显著下降。当下很多课堂的真实写照是：一边是老师用AI备课、做PPT，另一边是学生用AI写作业、交报告，最后可能还要靠AI批改或查“含AI量”。[^6]我首先肯定是鼓励学生使用AI辅助完成作业与开展研究的，但需要通过声明、留痕来划定边界；其次，学生面临着两个层次的能力分化：一是学生使用AI的能力不同，二是能够使用到的模型能力不同；最后可能演变成评分标准是看学生完成作业的态度，排版精美、内容精确、逻辑顺畅、改掉生硬的“AI味”与精简凝练AI生成的冗杂内容成了最基本的考量——老师对学生作业的预期被拉高，作业标准“水涨船高”。

## 二、AI Adoption and Impacts

> 2026年8月10日，Claude首次尝试黎曼猜想；[^7]11月20日，Anthropic数学家Levent Alpöge宣布与Claude合作，在约六周内给出了黎曼猜想及广义黎曼猜想的形式化证明，并公开了约1700万行Lean代码（175,187 个文件）；数小时后，斯坦福发布了一份原本并未打算公开、历时十二年的人类证明。2026年11月25日，Luke Sernau及其合作者发布了更短的Lean证明版本。[^8]

AI目前尚未大规模、彻底地取代画师、演员、数学家、程序员或经济学家等完整职业，但已经开始渗透这些职业的工作流程，并逐步替代其中标准化、重复性较高的任务和初级岗位。例如，AI图像生成工具正在分流商业插画师的部分低价素材订单；AI数字人、虚拟形象和声音克隆技术降低了短剧制作与配音的成本，压缩了部分演员和配音人员的就业空间；翻译、文案创作等内容生产工作受到明显冲击，数据录入、行政文书和基础客服等重复性工作正逐渐实现自动化；初级程序员的代码编写、测试与调试任务也越来越多地由AI辅助完成；科研助理承担的文献检索、数据清洗和基础计量分析等任务也开始被AI接手。**因此，真正受到影响的未必是某个完整职业，而是那些依赖重复执行、信息整理和标准化技能获取报酬的工作任务，以及围绕这些任务形成的初级岗位和职业入口。**

Anthropic在2026年发布了多份与AI和就业、企业相关的报告。3月的报告《Labor market impacts of AI: A new measure and early evidence》区分了AI的理论能力（Theoretical Capability）与实际使用（Observed Usage），并追踪了对美国劳动力市场的早期影响。[^9]按职业类别对比，当前AI在各职业中的理论可覆盖任务比例远高于真实工作场景中的实际使用/暴露程度。报告衡量的是AI对职业任务的实际观察到的覆盖程度，不是这些职业已经被AI取代的比例，也不是失业率。高暴露岗位集中在白领与结构化信息工作，比如计算机程序员（约74.5%）、客户服务代表（约70.1%）、财务分析师以及数据录入员（约67%）；约30%的劳动者“零覆盖”，厨师、摩托车修理工、救生员、调酒师、洗碗工等线下体力或现场服务岗位几乎没有被覆盖；而在高暴露职业中，女性、高学历和高薪人群的占比相对更高。冲击更早体现在“新人入场”而非“现有员工失业”，对现有从业者总体失业率的影响尚不明显，但22～25岁年轻劳动者在高暴露职业中的新就业/招聘增速出现初步放缓迹象。

<div align="center">
  <img src='https://assets.claude.com/d8cef6e456ee1d2339bc08cef94a0b80d6605406.png?w=1080&q=70&fm=webp&fit=max' />
</div>

---

《How cooked is your job?》是一张在社交媒体上爆火的数据可视化散点图，英语俚语中的“cooked”意为“遇到麻烦、陷入困境，完蛋了、没救了”，图片展示了不同职业的薪资水平与被生成式AI替代风险之间的关系。[^10] [^11]过去人们容易认为高收入职业因为需要专业知识所以比较安全，但基于国际劳工组织（ILO）和美国劳工统计局（BLS）等机构的研究数据显示，专业知识并不天然构成抵御AI的屏障。常规文字翻译目前处于最危险/最容易被替代的状态，但高端同声传译和本地专家依然难以被完全替代。

<div align="center">
  <img src='/images/how-cooked-chart.png' />
</div>

---

AI时代真正重要的竞争优势可能不再来自单纯使用更先进的模型，而是来自组织如何围绕AI重新设计工作方式。11月的报告《Working with AI》通过对58家企业的66次访谈发现，高价值的AI应用往往伴随着更深层次的组织变革。[^12]简单地让员工使用AI写邮件、制作PPT或总结文件，只能提高个人效率；而真正具有变革性的应用，则会重新分配岗位职责、改变部门之间的协作方式，甚至重构整个业务流程。企业开始让员工负责从需求识别到产品交付的完整工作流程，将人力转移到AI尚不能解决的判断、决策和客户沟通等瓶颈任务，并建立共享的数据和技术基础设施。由此，AI的价值不再局限于降低人工成本，而是通过提高产出、改善产品质量和创造新服务来扩大企业的能力边界。对个人而言，这也意味着未来的竞争力不只是比AI更快地完成某项任务，而是能够利用AI整合不同领域的知识、协调资源，并对完整工作流程和最终结果负责。

<div align="center">
  <img src='https://assets.claude.com/c31ec00df169743b88562ec419df063053313cfd.png?w=1440&q=70&fm=webp&fit=max' />
</div>

---

那么企业是否真的开始采用AI了呢，以及这种采用如何改变招聘和用工结构？北大国发院与世界银行研究团队在2026年7月发表的《Now Hiring: Firm-Level Adoption of Generative AI in China》，利用2015-2025年中国三大招聘平台的约7200万条招聘信息，追踪了中国企业对生成式AI的采用情况。[^13]将企业首次发布明确要求生成式AI工具或技术技能的招聘信息视为该企业开始采用生成式AI的标志。研究发现，中国企业的生成式AI采用在ChatGPT于2022年11月发布后逐渐增长，并在DeepSeek-R1于2025年1月开放后明显加速，但企业之间存在巨大的差异：截至2025年底，约21%的上市公司已经发布过生成式AI相关岗位，而非上市公司的比例仅约为0.2%；企业规模越大、属于市场服务业、此前拥有AI人才的企业，越有可能采用生成式AI；换句话说，AI并不是以同样的速度进入所有企业，拥有更多资金、技术人才和组织能力的企业，往往更早开始布局。值得注意的是，AI相关人才需求已经不再局限于传统的计算机和信息技术部门，研究将招聘岗位划分为技术、生产、销售、行政和财务五类，发现生成式AI技能要求正在向非技术岗位扩散；这意味着，AI逐渐从一个独立的技术部门工具，变成跨部门的工作技能和生产要素。

另一篇NBER工作论文《Firm Data on AI》从企业管理者的角度，提供了AI采用与就业、生产率之间关系的跨国证据。[^14]研究在2026年夏季调查了美国、英国、德国、澳大利亚、加拿大、墨西哥和南非近9,000名企业CEO、CFO及高级管理人员，结果显示，截至2026年年中，约78%的受访企业已经使用某种形式的AI技术；企业高管每周平均使用AI约2.1小时，高于2026年初的1.5小时。

<div align="center">
  <img src='/images/w34836_34.png' />
</div>

---

AI采用率快速上升，并不意味着企业已经大规模裁员。调查显示，过去三年，平均约87%的企业认为AI对自身就业人数没有影响；未来三年，预计AI将使就业人数平均下降约0.4%。早期调查揭示了企业高管与普通员工对AI就业的影响存在明显认知差异，高管预计AI将使所在企业未来三年的员工人数减少约0.7%，而普通员工却预计AI将使就业人数增加约0.5%。企业报告的生产率收益更加明显，受访企业估计AI在过去三年使劳动生产率累计提高约0.5%，而在未来三年预计劳动生产率还将提高约1.7%。

AI对企业的影响不仅取决于技术能力，也取决于不同层级员工如何理解和使用这项技术：约80%的高管在工作周内会使用AI，且CEO的使用频率高于其他高管；高管个人使用AI的时间越长，对AI未来生产率提升的预期越高；企业管理层是否积极鼓励和支持员工使用AI，是造成AI采用率上显著差距的动因。[^15]AI提高了企业的生产率，但谁真正获得了这些收益？管理者可能获得更高的利润和决策效率，员工却可能承担岗位调整、工作强度变化和技能贬值的成本；AI带来的生产率收益如何在企业、管理层和员工之间分配，也将成为AI时代组织变革的重要问题。

## 三、AI进入科研，我们还剩什么？

AI能够快速生成文本，**经济学论文中的AI占比明显上升**。Paul Goldsmith-Pinkham借助Pangram等工具按约300词窗口检测2022–2026年的NBER和arXiv论文发现，2022年几乎没有被判为AI的片段；最新统计约50%的arXiv论文和约25%的NBER论文至少包含一个AI窗口，且随着智能体的兴起而加速。[^16]被检测出AI特征的段落往往因为用词更长而显得**可读性更低**，引发的担忧主要集中在**核查成本增加**（需要花更多精力验证内容与细节）以及作者署名/贡献归属等问题。

<div align="center">
  <img src='https://substackcdn.com/image/fetch/$s_!h2sd!,w_1272,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd64b874e-1038-4d32-90b1-18392c9eef98_1757x1018.png' />
</div>

---

Paul还对比了2022–2024年与2024–2026年两个阶段的论文年均增长率，分析了多个主流学术平台与经济学期刊的数据，核心结论是：在生成式AI普及后，学术论文的产出增速确实略有上升，但远未达到所谓的“AI论文泛滥（deluge）”的程度。[^17]Kimball Martin制作了一个用于追踪AI在arXiv经济学论文中使用情况的在线数据统计网站，通过分析经济学论文中作者披露的AI使用声明，统计AI究竟参与了研究过程还是仅仅辅助论文写作，以及AI在经济学科研中的实际参与程度。[^18]

<div align="center">
  <img src='https://github.com/paulgp/ai-working-paper-deluge/blob/main/figures/growth_summary.png' />
</div>

---

### AI辅助编程（Coding）：AI能不能帮助经济学家更高效地完成计量分析？

NBER文章《AI Agents and Prompt Engineering in Econometric Coding》研究了大语言模型在经济学计量分析编程中的表现，比较了不同统计软件（Stata、R、Python）、提示词策略（零样本与少样本提示）以及AI自主程度（普通聊天机器人、自我修复和自主智能体）对代码生成准确率的影响。[^19]研究利用Claude Sonnet 4.6和GPT-5.4两个模型，在21项计量经济学与统计任务上进行了共9,072次实验，发现允许AI自主运行代码、检查结果并修改错误能够显著提高任务成功率：Claude的成功率从普通聊天模式下的83.1%提升至95.9%，GPT则从81.8%提升至97.3%；相比之下，少样本提示带来的提升较小，尤其是在AI能够自主执行和修正代码时，提示词示例的额外作用几乎消失。此外，AI智能体还缩小了在不同软件之间的编程表现差距，但仍可能出现代码能够正常运行、却使用了错误计量方法或错误理解研究要求的问题。因此，**AI智能体能够显著提升经济学计量编程的效率和准确率，但研究者仍需负责核查模型设定、计量方法和最终结果，不能将代码运行成功等同于研究结论正确。**

### AI辅助复现（Replication）：AI能不能检查已有研究、发现错误并验证结果？

PNAS论文《AI-assisted teams outperform AI-led teams but not human-only teams in assessing research reproducibility in quantitative social science》通过一项随机对照实验，比较了纯人工、人工借助AI以及AI自主主导三种模式在定量社会科学研究复现中的表现。[^20]研究将288名研究者分为103个团队，要求他们在七小时内复现已发表论文的实证结果、识别代码错误并提出稳健性检验。结果发现，纯人工团队和AI辅助团队的复现成功率分别为94%和91%，两者没有显著差异，但均明显高于AI主导团队的37%；在发现重大代码错误和提出高质量稳健性检验方面，纯人工团队也表现更好。研究表明，**尽管大语言模型能够参与科研并辅助研究者完成部分任务，但目前尚不能可靠地独立承担复杂的实证研究验证工作，专业研究者的判断和监督仍然不可或缺。**

### AI辅助写作（Writing）：AI能不能独立完成从研究问题到论文的全过程？

**APE Working Papers**是苏黎世大学的一个项目（Autonomous Policy Evaluation，自主政策评估），由AI智能体自动生成一批政策评估经济学工作论文，测试AI在选题、抓数据、写代码、撰写论文到审稿全流程中的表现。 [^21]论文主要由Claude系列模型及后续接入的Claude Code、Codex CLI等工具自动生成，四个月内共生成约**1,000 篇**政策评估工作论文，使用GPT-5.5作为验证器检查发现**每一篇论文都存在问题**（平均每篇约 4.3 条），涉及复现失败、正文与表格矛盾、论文与代码不符及数据问题等（未审查因果识别本身）。项目宣布已暂停无差别生成，转而启动第二批1,000个选题的对照实验，重点测试多智能体系统能否通过“生成—验证—修改”的闭环实现自我迭代改进。这对恶魔未来研究范式的启示是**人机协同的合理分工**：将“检查代码与正文一致性、排查低级数据错误”交给自动化AI验证器，既快又准；而“提出有价值的科学问题、设计严谨的因果识别策略”仍高度依赖人类经济学家的专业判断。

### 我们被AI替代了吗？

Scott Wallsten的研究报告《Is AI Replacing Human Research Assistants? Evidence from NBER Working Papers》考察了生成式人工智能是否正在替代经济学研究中的人类科研助理。[^22]研究利用大语言模型对2018年至2026年10月NBER发布的11,718篇工作论文进行分析，通过识别论文致谢中对人工科研助理的感谢以及作者对AI工具使用的披露，比较ChatGPT发布前后的变化。研究发现，ChatGPT发布后，致谢人工科研助理的论文比例从约40%下降至37%，呈现出一定程度的替代迹象，但这种下降主要体现在是否雇用或感谢科研助理，而非单篇论文所使用的助理人数减少；与此同时，AI使用声明逐渐增加，尤其是在计量经济学和研究方法类论文中，2026年有8篇论文披露使用AI，而仅有2篇感谢人工科研助理。除研究方法类论文外，人工助理致谢比例下降与AI使用增加并没有表现出明显的对应关系。因此，作者认为，目前尚无充分证据表明AI已经大规模替代经济学科研助理，AI对科研劳动的影响可能仍处于逐步渗透和组织调整阶段，其长期替代效应还有待进一步观察。

总的来看，AI正在降低经济学研究的执行成本，但尚未消除高质量经济学研究对专业判断的依赖。未来的竞争优势可能不再是研究者能否亲自完成每一步分析，而是能否提出好问题、设计可靠的识别策略，并有效组织和监督AI智能体。

---

下面是我为“实验室研究范式与技术创新研讨会”准备的报告材料，结合我自己的科研经历，主要探讨了经济学研究的方法更新与范式转变，以及在实际运用中面对不同trade-off时如何权衡选择。

[从 Text as Data 到 Agentic Research：大模型时代的经济学科研范式变革](http://xishanyu2.github.io/files/ai_report.pdf)

---

### References

[^1]: [麻省理工科技评论-“量化”大脑转速：人类信息处理速度只有10比特/秒？](https://www.mittrchina.com/news/detail/14235)
[^2]: [Latent Space as a New Medium - by Kevin Kelly - KK](https://kevinkelly.substack.com/p/latent-space-as-a-new-medium)
[^3]: [The Memory Paradox: Why Our Brains Need Knowledge in an Age of AI](https://arxiv.org/abs/2506.11015)
[^4]: [麻省理工科技评论-没错，AI会让我们变笨，但是还有救](https://www.mittrchina.com/news/detail/15374)
[^5]: [当大学生不抬头、不听课、不交流](https://mp.weixin.qq.com/s/7p1B7flD7cibUhH4k-oSHQ)
[^6]: [AI“魔法对轰”下，越来越难毕业的大学生-36氪](https://www.36kr.com/p/4094958979924487)
[^7]: [Learning more about Claude's mathematical capabilities](https://www.anthropic.com/research/riemann-zeta?trk=public_post_comment-text)
[^8]: [Alpöge/Claude proof of the Generalized Riemann Hypothesis](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
[^9]: [Labor market impacts of AI: A new measure \ Anthropic](https://www.anthropic.com/research/labor-market-impacts)
[^10]: [How cooked is your job? Find it on the AI chart](https://cookedchart.com/)
[^11]: [How Cooked Is Your Job? Chart, Pay & AI Exposure Test](https://howcookedisyourjob.com/?job=software-developers)
[^12]: [Working with AI \ Anthropic](https://www.anthropic.com/research/working-with-ai)
[^13]: [Now Hiring: Firm-Level Adoption of Generative AI in China](https://thedocs.worldbank.org/en/doc/cbdef4ef57efdbb3c29aa4c07edf860b-0050062026/now-hiring-firm-level-adoption-of-generative-ai-in-china)
[^14]: [Firm AI Use Dashboard](https://www.firm-data-ai.com/)
[^15]: [Mind the Gap: AI Adoption in Europe and the U.S.](https://www.nber.org/papers/w34995)
[^16]: [How do we know if writing is AI?](https://paulgp.substack.com/p/how-do-we-know-if-writing-is-ai)
[^17]: [paulgp/ai-working-paper-deluge: Are people writing more papers in the age of AI? Working-paper & journal-submission growth across arXiv, NBER, SSRN, and AEA journals.](https://github.com/paulgp/ai-working-paper-deluge/tree/main)
[^18]: [AI use in arXiv economics papers](https://kimballmartin.github.io/ai-use/economics/index.html)
[^19]: [AI Agents and Prompt Engineering in Econometric Coding](https://www.nber.org/papers/w35588)
[^20]: [AI-assisted teams outperform AI-led teams but not human-only teams in assessing research reproducibility in quantitative social science | PNAS](https://www.pnas.org/doi/10.1073/pnas.2524747123)
[^21]: [SocialCatalystLab/ape-papers: Can policy evaluation be automated? Or inevitably create hallucinated AI slop? We are trying to find out.](https://github.com/SocialCatalystLab/ape-papers?utm_source=chatgpt.com)
[^22]: [Is AI Replacing Human Research Assistants? Evidence from NBER Working Papers - Publications - The Technology Policy Institute](https://techpolicyinstitute.org/publications/antitrust-and-competition/is-ai-replacing-human-research-assistants-evidence-from-nber-working-papers/)
