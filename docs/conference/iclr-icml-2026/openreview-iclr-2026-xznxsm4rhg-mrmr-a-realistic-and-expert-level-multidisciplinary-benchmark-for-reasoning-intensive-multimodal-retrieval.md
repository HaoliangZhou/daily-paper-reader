---
title: "MRMR: A Realistic and Expert-Level Multidisciplinary Benchmark for Reasoning-Intensive Multimodal Retrieval"
title_zh: MRMR：面向推理密集型多模态检索的真实专家级多学科基准
authors: "Siyue Zhang, Yuan Gao, Xiao Zhou, Yilun Zhao, Tingyu Song, Arman Cohan, Anh Tuan Luu, Chen Zhao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=XZNXSM4rHG"
tags: ["query:umr"]
score: 9.0
evidence: 面向推理密集型多模态检索的专家级基准
tldr: "现有多模态检索基准多停留在浅层匹配，缺少需要专业领域知识与深层图像解读的评测。该文提出MRMR基准，覆盖23个领域、1,435条查询，正例文档由人类专家核验，查询要求对显微切片等图像做深度推理。基准还引入矛盾检索新任务，要求模型识别冲突概念，为多模态检索系统的细粒度能力比较提供了专家级评测平台。"
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态检索评测缺乏专业领域深度与推理强度，难以细粒度比较模型能力。
method: 构建含1435条查询、覆盖23个领域的专家校验多模态检索基准，并新增矛盾检索任务。
result: 基准支持跨领域细粒度对比，揭示了现有检索系统在推理密集型查询上的明显不足。
conclusion: 为多模态检索提供了专家级、推理密集的评测标准与新任务定义。
---

## Abstract
We introduce MRMR, the first expert-level multidisciplinary multimodal retrieval benchmark requiring intensive reasoning. MRMR contains 1,435 queries spanning 23 domains, with positive documents carefully verified by human experts. Compared to prior benchmarks, MRMR introduces three key advancements. First, it challenges retrieval systems across diverse areas of expertise, enabling fine-grained model comparison across domains. Second, queries are reasoning-intensive, with images requiring deeper interpretation such as diagnosing microscopic slides. We further introduce Contradiction Retrieval, a novel task requiring models to identify conflicting concepts. Finally, queries and documents are constructed as image–text interleaved sequences. Unlike earlier benchmarks restricted to single images or unimodal documents, MRMR offers a realistic setting with multi-image queries and mixed-modality corpus documents. We conduct an extensive evaluation of 4 categories of multimodal retrieval systems and 14 frontier models on MRMR. The text embedding model Qwen3-Embedding with LLM-generated image captions achieves the highest performance, highlighting substantial room for improving multimodal retrieval models. Although latest multimodal models such as Ops-MM-Embedding perform competitively on expert-domain queries, they fall short on reasoning-intensive tasks. We believe that MRMR paves the way for advancing multimodal retrieval in more realistic and challenging scenarios.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向推理密集型多模态检索的专家级基准。

### 2. 核心内容
现有多模态检索基准多停留在浅层匹配，缺少需要专业领域知识与深层图像解读的评测。该文提出MRMR基准，覆盖23个领域、1,435条查询，正例文档由人类专家核验，查询要求对显微切片等图像做深度推理。基准还引入矛盾检索新任务，要求模型识别冲突概念，为多模态检索系统的细粒度能力比较提供了专家级评测平台。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=XZNXSM4rHG](https://openreview.net/forum?id=XZNXSM4rHG)
