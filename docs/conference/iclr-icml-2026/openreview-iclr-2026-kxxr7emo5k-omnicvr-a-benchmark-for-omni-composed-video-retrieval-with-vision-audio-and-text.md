---
title: "OmniCVR: A Benchmark for Omni-Composed Video Retrieval with Vision, Audio, and Text"
title_zh: OmniCVR：面向视觉、音频与文本的全模态组合视频检索基准
authors: "Junyang Ji, Shengjun Zhang, Da Li, Yuxiao Luo, Yan Wang, Di Xu, Biao Yang, Wei Yuan, Fan Yang, Zhihai He, Wenming Yang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=KxxR7emO5K"
tags: ["query:umr"]
score: 8.0
evidence: 融合视觉音频文本的全模态组合视频检索基准
tldr: 组合视频检索需依据源视频与文本修改指令检索目标视频，但现有基准主要关注视觉-文本对齐，忽略了音频中语音、音乐与环境声等重要语义。本文构建OmniCVR大规模基准，将视觉、音频与文本作为一等模态，通过内容感知分割与全模态自动流水线生成数据。该基准为细粒度多模态变换推理提供了更全面的评测平台。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有组合视频检索基准偏重视觉-文本对齐，忽视了音频中语音、音乐与环境声等决定性语义信号。
method: 构建OmniCVR基准，通过内容感知分割与全模态自动流水线生成同时包含视觉、音频与文本的组合视频检索数据。
result: 该基准提供了大规模、多模态变换推理的评测集，弥补了音频缺失的评估盲区。
conclusion: 该工作将音频确立为一等模态，推动组合视频检索向更真实的全模态设定发展。
---

## Abstract
Composed video retrieval presents a complex challenge: retrieving a target video based on a source video and a textual modification instruction. This task demands fine-grained reasoning over multimodal transformations. However, existing benchmarks predominantly focus on vision–text alignment, largely overlooking the rich semantic signals embedded in audio—such as speech, music, and environmental sounds—which are often decisive for comprehensive video understanding. To bridge this gap, we introduce **OmniCVR**, a large-scale benchmark for omni-composed video retrieval that establishes vision, audio, and text as first-class modalities. OmniCVR is constructed via a scalable, automated pipeline integrating content-aware segmentation, omni-modal annotation, and a rigorous dual-validation protocol involving both large language models and human experts. The benchmark comprises vision-centric, audio-centric, and integrated queries, with the latter forming the majority to accurately reflect real-world multimodal complexity. Furthermore, we propose **AudioVLM2Vec**, an audio-aware extension of VLM2Vec. By incorporating explicit audio semantics, AudioVLM2Vec achieves state-of-the-art performance, highlighting fundamental limitations in the audio reasoning capabilities of current multimodal retrieval systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
融合视觉音频文本的全模态组合视频检索基准。

### 2. 核心内容
组合视频检索需依据源视频与文本修改指令检索目标视频，但现有基准主要关注视觉-文本对齐，忽略了音频中语音、音乐与环境声等重要语义。本文构建OmniCVR大规模基准，将视觉、音频与文本作为一等模态，通过内容感知分割与全模态自动流水线生成数据。该基准为细粒度多模态变换推理提供了更全面的评测平台。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=KxxR7emO5K](https://openreview.net/forum?id=KxxR7emO5K)
