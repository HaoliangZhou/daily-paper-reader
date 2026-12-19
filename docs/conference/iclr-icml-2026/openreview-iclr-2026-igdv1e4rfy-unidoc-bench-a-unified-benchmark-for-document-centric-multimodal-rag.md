---
title: "UniDoc-Bench: A Unified Benchmark for Document-Centric Multimodal RAG"
title_zh: UniDoc-Bench：面向文档中心多模态RAG的统一基准
authors: "XIANGYU PENG, Can Qin, Zeyuan Chen, Ran Xu, Caiming Xiong, Chien-Sheng Wu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=iGDv1e4rFY"
tags: ["query:umr"]
score: 8.0
evidence: 面向文档中心多模态检索增强生成的统一基准
tldr: 现有文档多模态检索增强生成评测较为割裂，常只针对文本或图像，或采用简化多模态设置，难以反映真实文档场景。作者构建UNIDOC-BENCH，从8个领域的7万份真实PDF页面中抽取并链接文本、表格与图形证据，生成1600条涵盖事实检索、比较、摘要与逻辑推理的多模态问答。部分数据经多标注者校验，为文档中心的多模态检索增强生成提供了首个大规模真实基准。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有多模态RAG评测割裂，或只关注纯文本或纯图像，难以刻画真实文档中的图文表混合场景。
method: 构建基于7万份真实PDF页面的UNIDOC-BENCH，抽取并链接文本、表格与图形证据，生成1600条多模态问答。
result: 覆盖事实检索、比较、摘要与逻辑推理等查询类型，并经多标注者验证，可稳定评测MM-RAG系统。
conclusion: 提供了首个大规模真实文档中心多模态RAG基准，推动该领域的系统化评估。
---

## Abstract
Multimodal retrieval-augmented Generation (MM-RAG) is a key approach for applying large language models (LLMs) and agents to real-world knowledge bases, yet current evaluations are fragmented—focusing on either text or images in isolation, or simplified multimodal setup, failing to capture document-centric multimodal use cases.
In this paper, we introduce UNIDOC-BENCH, the first large-scale, realistic benchmark for MM-RAG built from 70k real-world PDF pages across 8 domains.
Our pipeline extracts and links evidence from text, tables, and figures, then generates 1,600 multimodal QA pairs spanning factual retrieval, comparison, summarization, and logical reasoning queries. 
To ensure reliability, 20% of QA pairs are validated by multiple annotators and expert adjudication.
UNIDOC-BENCH supports apples-to-apples comparison across four paradigms --- 1) text-only, 2) image-only, 3) multimodal text–image fusion and 4) multimodal joint retrieval --- under a unified protocol with standardized candidate pools, prompts, and evaluation metrics. 
Our experiments show that multimodal text–image fusion RAG systems consistently outperform both unimodal and jointly multimodal embedding–based retrieval, indicating that neither text nor images alone are sufficient and that current multimodal embeddings remain inadequate. 
Beyond benchmarking, our analysis reveals when and how visual context complements textual evidence, uncovers systematic failure modes, and offers actionable guidance for developing more robust MM-RAG pipelines.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向文档中心多模态检索增强生成的统一基准。

### 2. 核心内容
现有文档多模态检索增强生成评测较为割裂，常只针对文本或图像，或采用简化多模态设置，难以反映真实文档场景。作者构建UNIDOC-BENCH，从8个领域的7万份真实PDF页面中抽取并链接文本、表格与图形证据，生成1600条涵盖事实检索、比较、摘要与逻辑推理的多模态问答。部分数据经多标注者校验，为文档中心的多模态检索增强生成提供了首个大规模真实基准。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=iGDv1e4rFY](https://openreview.net/forum?id=iGDv1e4rFY)
