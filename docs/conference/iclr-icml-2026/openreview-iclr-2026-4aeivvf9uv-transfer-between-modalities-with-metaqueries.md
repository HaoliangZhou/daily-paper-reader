---
title: Transfer between Modalities with MetaQueries
title_zh: 借助元查询实现模态间迁移
authors: "Xichen Pan, Satya Narayan Shukla, Aashu Singh, Zhuokai Zhao, Shlok Kumar Mishra, Jialiang Wang, Zhiyang Xu, Jiuhai Chen, Kunpeng Li, Felix Juefei-Xu, Ji Hou, Saining Xie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4AEivvf9uv"
tags: ["query:umr"]
score: 4.0
evidence: 以可学习元查询作为多模态大模型与扩散模型之间的接口
tldr: 统一多模态模型需同时支持文本理解与像素生成，但跨模态对齐常依赖复杂训练配方与精细数据平衡。本文提出MetaQueries，一组可学习查询，充当自回归多模态大模型与扩散模型之间的高效接口，将MLLM潜表示连接到扩散解码器。方法仅需配对图文数据与标准扩散目标即可训练，即使冻结MLLM主干也能实现知识增强的图像生成，简化了统一建模流程并保留了原有理解能力。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 统一多模态模型需兼顾理解与生成，但不同模态对齐往往依赖复杂训练配方与数据平衡。
method: 提出可学习MetaQueries作为MLLM与扩散模型的接口，把MLLM潜表示接入扩散解码器。
result: 仅用配对图文与标准扩散目标即可训练，冻结MLLM主干时也能实现知识增强图像生成。
conclusion: 简化了多模态理解与生成的统一训练流程，并保留了MLLM原有能力。
---

## Abstract
Unified multimodal models aim to integrate understanding (text output) and generation (pixel output), but aligning these different modalities within a single architecture often demands complex training recipes and careful data balancing. We introduce MetaQueries, a set of learnable queries that act as an efficient interface between autoregressive multimodal LLMs (MLLMs) and diffusion models. MetaQueries connects the MLLM's latents to the diffusion decoder, enabling knowledge-augmented image generation by leveraging the MLLM's deep understanding and reasoning capabilities. Our method simplifies training, requiring only paired image-caption data and standard diffusion objectives. Notably, this transfer is effective even when the MLLM backbone remains frozen, thereby preserving its state-of-the-art multimodal understanding capabilities while achieving strong generative performance. Additionally, our method is flexible and can be easily instruction-tuned for advanced applications such as image editing and subject-driven generation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以可学习元查询作为多模态大模型与扩散模型之间的接口。

### 2. 核心内容
统一多模态模型需同时支持文本理解与像素生成，但跨模态对齐常依赖复杂训练配方与精细数据平衡。本文提出MetaQueries，一组可学习查询，充当自回归多模态大模型与扩散模型之间的高效接口，将MLLM潜表示连接到扩散解码器。方法仅需配对图文数据与标准扩散目标即可训练，即使冻结MLLM主干也能实现知识增强的图像生成，简化了统一建模流程并保留了原有理解能力。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=4AEivvf9uv](https://openreview.net/forum?id=4AEivvf9uv)
