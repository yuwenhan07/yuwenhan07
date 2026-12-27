![俞文瀚 · Wenhan Yu · 北京航空航天大学](./assets/lake.svg)

<p align="center">
  <a href="./readme.md"><strong>English</strong></a> &nbsp; · &nbsp;
  <a href="https://scholar.google.com/citations?user=bp2SG9MAAAAJ">Google Scholar</a> &nbsp; · &nbsp;
  <a href="mailto:yuwenhan@buaa.edu.cn">邮箱</a>
</p>

我是**俞文瀚**，北京航空航天大学人工智能学院 **2026 级硕士研究生**。<br>
我在[语言计算与序列分析组](https://shalei120.github.io/#group)做研究，导师是[沙磊教授](https://shalei120.github.io/)。

我关注**多模态推理与智能体**。在**百度**实习时，我研究如何让模型指出论文中支持答案的图表和段落。最近，我在做视频剪辑智能体，让它回看自己剪出的片子，找出问题再动手修改。

## 科研与论文

**[SciEGQA](https://arxiv.org/abs/2511.15090 "SciEGQA · A Dataset for Scientific Evidence-Grounded Question Answering and Reasoning · Accepted to the KDD 2027 Datasets and Benchmarks Track")** &nbsp; `KDD 2027 · D&B` &nbsp; [示例](https://yuwenhan07.github.io/SciEGQA-project/#examples) · [代码](https://github.com/yuwenhan07/SciEGQA)<br>
模型答对了，依据也找对了吗？我们在论文原页上框出支持答案的区域，用 [1,623 组问答](https://huggingface.co/datasets/Yuwh07/SciEGQA-Bench)分别评估模型能否答对问题、找准证据。

**[VIVID](https://arxiv.org/abs/2611.20688 "VIVID · A Visual Harness for Agentic Video Editing")** &nbsp; `预印本 · 2026` &nbsp; CVPR 2027 在审 &nbsp; [代码](https://github.com/yuwenhan07/VIVID) · [剪辑案例](https://github.com/yuwenhan07/VIVID#results)<br>
VIVID 让编程智能体查看素材、剪辑并回看成片。接入 VIVID 后，无需额外训练，Codex 在 AgenticVBench 的 100 项任务上平均得分从 **38.4% 提升到 58.6%**。

**[MSLR](https://arxiv.org/abs/2511.07979 "Benchmarking Multi-Step Legal Reasoning and Analyzing Chain-of-Thought Effects in Large Language Models")** &nbsp; `IP&M · 2027` &nbsp; [期刊](https://doi.org/10.1016/j.ipm.2026.105030 "Information Processing & Management · Vol. 64, Issue 1 · January 2027") · [代码与数据](https://github.com/yuwenhan07/MSLR-Bench)<br>
判决结果相同，推理过程也可能完全不同。我们用 1,389 份中文内幕交易裁判文书，逐步检查模型如何识别争点、选择规则并分析案情。

**[Video-MSR](https://arxiv.org/abs/2601.09430 "Video-MSR · Benchmarking Multi-hop Spatial Reasoning Capabilities of MLLMs")** &nbsp; `预印本 · 2026` &nbsp; ICML 2027 在审<br>
在 3,052 段室内视频中，我们追踪多步空间推理的错误。比如第一步就认错了参照物，后面的定位和路线判断会怎样受影响？

**[Hallucination-R1](https://arxiv.org/abs/2609.21227 "Hallucination-R1 · Robustness-Oriented Paraphrase Generation for Factual Consistency")** &nbsp; `预印本 · 2026` &nbsp; AIJ 在审<br>
同一个问题，为什么换个说法就答错了？我们训练模型在保留原意的前提下改写问题，找出容易引发事实性幻觉的问法。

**[Agent-Aware Policy Optimization: Incentive-Shaping Rewards for Solver–Verifier Reinforcement Learning](https://openreview.net/forum?id=ED773Vh5qM)**<br>
[Yuxuan Wu](https://openreview.net/profile?id=~Yuxuan_Wu8)、**[Wenhan Yu](https://openreview.net/profile?id=~Wenhan_Yu1)**、[Zhaoxi Zhang](https://openreview.net/profile?id=~Zhaoxi_Zhang5)、[Chenxi Miao](https://openreview.net/profile?id=~Chenxi_Miao1)、[Jian Peng](https://openreview.net/profile?id=~Jian_Peng9)、[Liwei Qian](https://openreview.net/profile?id=~Liwei_Qian2)、[Xin Pei](https://openreview.net/profile?id=~Xin_Pei2)、[Xin Wang](https://openreview.net/profile?id=~Xin_Wang91)、[Shaoting Tang](https://openreview.net/profile?id=~Shaoting_Tang1)<br>
一个智能体负责解题，另一个负责验证。我们研究奖励设计如何影响它们各自的行为。 [PDF](https://openreview.net/pdf?id=ED773Vh5qM)（需访问权限）

**[CMRAG](https://arxiv.org/abs/2509.02123 "CMRAG · Co-modality-based visual document retrieval and question answering")** &nbsp; `ICLR 2026 Workshop on Multimodal Intelligence` &nbsp; [代码](https://github.com/WangWarrenChen/CMRAG)<br>
同时利用页面图像和解析出的文本，检索能回答问题的文档。

**[MVRAG](https://arxiv.org/abs/2404.12879 "Unlocking Multi-View Insights in Knowledge-Dense Retrieval-Augmented Generation")** &nbsp; `IEEE TASLP · 2025` &nbsp; [期刊](https://doi.org/10.1109/TASLPRO.2025.3622944)<br>
从不同的专业视角改写同一个检索问题，用于查找相关的法律案例和医学病例。

## 个人开发

**[Zotero 论文阅读工具](https://github.com/yuwenhan07/zotero-paper-tools)** &nbsp; `两款插件` &nbsp; [下载安装包](https://github.com/yuwenhan07/zotero-paper-tools/releases/latest)<br>
读论文时，我习惯选中一段原文，在右侧栏里直接问 ChatGPT 或 Codex。每篇论文都保留自己的对话。我还修复了 Translate for Zotero 的划词翻译问题，切换论文时，迟到的译文也会留在原来的选区。

**[听课助手](https://github.com/yuwenhan07/buaa-lecture)** &nbsp; `Codex 技能` &nbsp; [免登录演示](https://github.com/yuwenhan07/buaa-lecture/releases/latest)<br>
复习时，推导中间有一步没看懂，我就点一下笔记里的时间，回到老师讲这一步的地方。两套技能分别处理智学北航回放和本地录像，能把一节课整理成交互式导图、分步讲解和自测题，还能导出可编辑的 Xmind 文件。

**[映框 · Frame Studio](https://github.com/yuwenhan07/frame-studio)**  `macOS`  [Windows 预览](https://github.com/yuwenhan07/frame-studio/releases/tag/v0.12.0-windows.1)<br>
我做了一个能为照片选纸色的装裱工具。映框根据照片边缘的颜色和明暗推荐卡纸，支持逐张微调和本地批量导出。我从 Mac 版的 17 款模板里选了三款，把页首那片湖做成了邮票、色卡和胶片。

<p align="center">
  <a href="./assets/dawn.jpg"><img src="./assets/dawn.jpg" width="32%" alt="晨光，邮票画框"></a>
  <a href="./assets/dusk.jpg"><img src="./assets/dusk.jpg" width="32%" alt="暮色，从画面提取五种颜色的圆形色卡"></a>
  <a href="./assets/night.jpg"><img src="./assets/night.jpg" width="32%" alt="月夜，35 毫米胶片画框"></a>
</p>

<details>
<summary><strong>早期项目与北航学习资源</strong></summary>

本科时我在北航读信息与计算科学（强基计划），这里收录了那时做的几个项目和整理的资料。

- [北航本科毕业设计模板](https://github.com/yuwenhan07/BUAA-Undergraduate-Thesis-Template) · 开题、中期和毕业论文的 Word 与 LaTeX 模板。
- [LawLLM](https://github.com/yuwenhan07/LawLLM-cupl-buaa) · 与中国政法大学合作，探索法律文书处理和判决预测。
- [KG_TCM](https://github.com/yuwenhan07/KG_TCM) · 用信息抽取方法构建中医药知识图谱。
- [图像处理与风格化](https://github.com/yuwenhan07/BUAA-Image-processing-and-stylization) · 早期尝试的滤镜与图像风格化工具。

</details>

<details>
<summary>贡献图里还住着一条贪吃蛇</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yuwenhan07/yuwenhan07/output/github-contribution-grid-snake-dark.svg">
  <img alt="贪吃蛇游过我的 GitHub 贡献图" src="https://raw.githubusercontent.com/yuwenhan07/yuwenhan07/output/github-contribution-grid-snake.svg">
</picture>

</details>
