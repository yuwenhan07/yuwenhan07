![Wenhan Yu · Beihang University](./assets/lake-en.svg)

<p align="center">
  <a href="./readme_zh.md"><strong>Chinese</strong></a> &nbsp; · &nbsp;
  <a href="https://scholar.google.com/citations?user=bp2SG9MAAAAJ">Google Scholar</a> &nbsp; · &nbsp;
  <a href="mailto:yuwenhan@buaa.edu.cn">Email</a>
</p>

I’m **Wenhan Yu**, a master’s student in the School of Artificial Intelligence at **Beihang University** (2026 cohort).<br>
I’m advised by [Prof. Lei Sha](https://shalei120.github.io/) in the [Language Computing and Sequential Data Analysis Group](https://shalei120.github.io/#group).

I study **multimodal reasoning and AI agents**. During my internship at **Baidu**, I worked on linking answers to specific figures and passages in scientific papers. My recent work gives coding agents tools to review and revise their own video edits.

## Research

**[SciEGQA](https://arxiv.org/abs/2511.15090 "SciEGQA · A Dataset for Scientific Evidence-Grounded Question Answering and Reasoning · Accepted to the KDD 2027 Datasets and Benchmarks Track")** &nbsp; `KDD 2027 · D&B` &nbsp; [Demo](https://yuwenhan07.github.io/SciEGQA-project/#examples) · [Code](https://github.com/yuwenhan07/SciEGQA)<br>
Can a model point to the evidence for its answer? Our [benchmark of 1,623 questions](https://huggingface.co/datasets/Yuwh07/SciEGQA-Bench) scores answer accuracy and evidence localization separately on scientific papers.

**[VIVID](https://arxiv.org/abs/2611.20688 "VIVID · A Visual Harness for Agentic Video Editing")** &nbsp; `Preprint · 2026` &nbsp; Under review at CVPR 2027 &nbsp; [Code](https://github.com/yuwenhan07/VIVID) · [Examples](https://github.com/yuwenhan07/VIVID#results)<br>
VIVID lets coding agents inspect footage, edit it and review the result. On 100 AgenticVBench tasks, Codex averaged **58.6% with VIVID**, up from **38.4%** without it. No additional training was needed.

**[MSLR](https://arxiv.org/abs/2511.07979 "Benchmarking Multi-Step Legal Reasoning and Analyzing Chain-of-Thought Effects in Large Language Models")** &nbsp; `IP&M · 2027` &nbsp; [Journal](https://doi.org/10.1016/j.ipm.2026.105030 "Information Processing & Management · Vol. 64, Issue 1 · January 2027") · [Code & data](https://github.com/yuwenhan07/MSLR-Bench)<br>
We used 1,389 Chinese insider trading judgments to check each step in a model’s legal reasoning, from identifying the issue to applying the rule to the facts.

**[Video-MSR](https://arxiv.org/abs/2601.09430 "Video-MSR · Benchmarking Multi-hop Spatial Reasoning Capabilities of MLLMs")** &nbsp; `Preprint · 2026` &nbsp; Under review at ICML 2027<br>
Can a model plan a route if it picked the wrong landmark? We traced errors across multiple steps of spatial reasoning in a benchmark built from 3,052 indoor videos.

**[Hallucination-R1](https://arxiv.org/abs/2609.21227 "Hallucination-R1 · Robustness-Oriented Paraphrase Generation for Factual Consistency")** &nbsp; `Preprint · 2026` &nbsp; Under review at AIJ<br>
The same question, phrased differently, can turn a correct answer into a hallucination. We trained a model to generate paraphrases that reveal this inconsistency without changing the meaning.

**[Agent-Aware Policy Optimization: Incentive-Shaping Rewards for Solver–Verifier Reinforcement Learning](https://openreview.net/forum?id=ED773Vh5qM)**<br>
[Yuxuan Wu](https://openreview.net/profile?id=~Yuxuan_Wu8), **[Wenhan Yu](https://openreview.net/profile?id=~Wenhan_Yu1)**, [Zhaoxi Zhang](https://openreview.net/profile?id=~Zhaoxi_Zhang5), [Chenxi Miao](https://openreview.net/profile?id=~Chenxi_Miao1), [Jian Peng](https://openreview.net/profile?id=~Jian_Peng9), [Liwei Qian](https://openreview.net/profile?id=~Liwei_Qian2), [Xin Pei](https://openreview.net/profile?id=~Xin_Pei2), [Xin Wang](https://openreview.net/profile?id=~Xin_Wang91), [Shaoting Tang](https://openreview.net/profile?id=~Shaoting_Tang1)<br>
We study how to reward one agent for solving a problem and another for checking the answer. [PDF](https://openreview.net/pdf?id=ED773Vh5qM) (restricted access)

**[CMRAG](https://arxiv.org/abs/2509.02123 "CMRAG · Co-modality-based visual document retrieval and question answering")** &nbsp; `ICLR 2026 Workshop on Multimodal Intelligence` &nbsp; [Code](https://github.com/WangWarrenChen/CMRAG)<br>
We combine signals from page images and extracted text to find relevant documents.

**[MVRAG](https://arxiv.org/abs/2404.12879 "Unlocking Multi-View Insights in Knowledge-Dense Retrieval-Augmented Generation")** &nbsp; `IEEE TASLP · 2025` &nbsp; [Journal](https://doi.org/10.1109/TASLPRO.2025.3622944)<br>
We rewrite a query from several expert perspectives to retrieve legal and medical cases.

## Things I build

**[Zotero Paper Tools](https://github.com/yuwenhan07/zotero-paper-tools)** &nbsp; `2 plugins` &nbsp; [Download](https://github.com/yuwenhan07/zotero-paper-tools/releases/latest)<br>
I built a sidebar to ask ChatGPT or Codex about a passage without leaving the PDF. Each paper has its own chat. I also fixed a bug in Translate for Zotero that could show a translation in the wrong tab when I switched papers.

**[Lecture Notes](https://github.com/yuwenhan07/buaa-lecture)** &nbsp; `Codex skills` &nbsp; [Offline demo](https://github.com/yuwenhan07/buaa-lecture/releases/latest)<br>
When I miss a step in a derivation, I can jump from my notes to the moment it was explained. I built two skills for Beihang lecture replays and local recordings. Both produce interactive notes, self-tests and editable Xmind maps.

**[Frame Studio](https://github.com/yuwenhan07/frame-studio)**  `macOS`  [Windows preview](https://github.com/yuwenhan07/frame-studio/releases/tag/v0.12.0-windows.1)<br>
I built a photo framing app that suggests a mat color from the edges of each photo. The Mac version offers 17 templates, per-photo adjustments and local batch export. Here’s the lake above as a stamp, a color palette and a strip of film.

<p align="center">
  <a href="./assets/dawn.jpg"><img src="./assets/dawn.jpg" width="32%" alt="Dawn in a perforated postage stamp frame"></a>
  <a href="./assets/dusk.jpg"><img src="./assets/dusk.jpg" width="32%" alt="Five colors sampled from the sunset illustration"></a>
  <a href="./assets/night.jpg"><img src="./assets/night.jpg" width="32%" alt="Moonlight in a 35 mm film frame"></a>
</p>

<details>
<summary><strong>Earlier projects and student resources</strong></summary>

I studied Information and Computing Science in Beihang’s Strong Foundation Program. Here are a few projects and resources from my undergraduate years.

- [Beihang thesis templates](https://github.com/yuwenhan07/BUAA-Undergraduate-Thesis-Template) · Word and LaTeX templates for the proposal, progress report and final thesis.
- [LawLLM](https://github.com/yuwenhan07/LawLLM-cupl-buaa) · A collaboration between CUPL and Beihang on legal document analysis and judgment prediction.
- [KG_TCM](https://github.com/yuwenhan07/KG_TCM) · A knowledge graph for traditional Chinese medicine.
- [Image processing and stylization](https://github.com/yuwenhan07/BUAA-Image-processing-and-stylization) · Early experiments with filters and image effects.

</details>

<details>
<summary>Meet the snake in my contribution graph</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yuwenhan07/yuwenhan07/output/github-contribution-grid-snake-dark.svg">
  <img alt="A snake eating the squares of my GitHub contribution graph" src="https://raw.githubusercontent.com/yuwenhan07/yuwenhan07/output/github-contribution-grid-snake.svg">
</picture>

</details>
