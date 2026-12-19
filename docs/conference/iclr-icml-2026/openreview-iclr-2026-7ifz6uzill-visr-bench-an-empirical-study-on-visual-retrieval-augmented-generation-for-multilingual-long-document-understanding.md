---
title: "VisR-Bench: An Empirical Study on Visual Retrieval-Augmented Generation for Multilingual Long Document Understanding"
title_zh: VisR-Bench：面向多语言长文档理解的视觉检索增强生成实证研究
authors: "Jian Chen, Ming Li, Chenguang Wang, Jihyung Kil, Tong Yu, Tianyi Zhou, Changyou Chen, Ruiyi Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=7iFZ6uzILL"
tags: ["query:umr"]
score: 8.0
evidence: 面向长文档问题驱动多模态检索的多语言基准
tldr: 现有文档检索基准多局限于英文，或仅在单页图像上做多语言问答，难以评估长文档中的视觉检索能力。本文提出VisR-Bench，覆盖1.2K文档与35K高质量问答对，横跨16种语言及图表、文本、表格三类问题，支持问题驱动的多模态检索细粒度评测。该基准为多语言长文档理解与多模态检索增强生成提供了系统化的评估平台，揭示了跨语言视觉检索的关键难点。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有基准局限于英文文档检索或单页图像的多语言问答，缺少长文档多模态检索评测。
method: 构建VisR-Bench基准，含35K问答对、1.2K文档、16种语言及图文本表格三类问题。
result: 基准支持问题驱动的细粒度多模态检索评测，并暴露跨语言长文档检索的主要难点。
conclusion: 该工作填补了多语言长文档多模态检索评测空白，推动检索增强文档理解研究。
---

## Abstract
Most organizational data in this world are stored as documents, and visual retrieval plays a crucial role in unlocking the collective intelligence from all these documents. However, existing benchmarks focus on English-only document retrieval or only consider multilingual question-answering on a single-page image. To bridge this gap, we introduce VisR-Bench, a multilingual benchmark designed for question-driven multimodal retrieval in long documents. Our benchmark comprises over 35K high-quality QA pairs across 1.2K documents, enabling fine-grained evaluation of multimodal retrieval. VisR-Bench spans sixteen languages with three question types (figures, text, and tables), offering diverse linguistic and question coverage. Unlike prior datasets, we include queries without explicit answers, preventing models from relying on superficial keyword matching. We evaluate various retrieval models, including text-based methods, multimodal encoders, and MLLMs, providing insights into their strengths and limitations. Our results show that while MLLMs significantly outperform text-based and multimodal encoder models, they still struggle with structured tables and low-resource languages, highlighting key challenges in multilingual visual retrieval.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向长文档问题驱动多模态检索的多语言基准。

### 2. 核心内容
现有文档检索基准多局限于英文，或仅在单页图像上做多语言问答，难以评估长文档中的视觉检索能力。本文提出VisR-Bench，覆盖1.2K文档与35K高质量问答对，横跨16种语言及图表、文本、表格三类问题，支持问题驱动的多模态检索细粒度评测。该基准为多语言长文档理解与多模态检索增强生成提供了系统化的评估平台，揭示了跨语言视觉检索的关键难点。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=7iFZ6uzILL](https://openreview.net/forum?id=7iFZ6uzILL)
