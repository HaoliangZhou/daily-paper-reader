---
title: "FedNano: Toward Lightweight Federated Tuning for Pretrained Multimodal Large Language Models"
title_zh: FedNano：面向预训练多模态大语言模型的轻量化联邦微调
authors: "Yao Zhang, Hewei Gao, Haokun Chen, Weiguo Li, Volker Tresp"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=YsruHaTNYS"
tags: ["query:umr"]
score: 5.0
evidence: 面向预训练多模态大语言模型的轻量化联邦微调
tldr: 多模态大语言模型在跨模态检索与推理上表现优异，但分布式多模态数据与隐私约束使其难以集中部署训练。联邦学习虽可协同训练，却面临算力、通信与客户端异构等挑战，现有方法假设客户端部署完整模型而不适用于大模型。本文提出FedNano轻量化联邦微调方法，仅训练并传输少量参数以降低开销。实验表明其在多模态任务上兼顾性能与通信效率。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态大语言模型受限于分布式数据与隐私要求，联邦部署面临算力通信瓶颈。
method: 提出FedNano轻量化联邦微调框架，仅训练与传输少量参数以适应客户端能力。
result: 在保护隐私的分布式多模态任务上实现了性能与通信开销的良好平衡。
conclusion: 为大模型在联邦场景下的隐私保护协同训练提供了可行路径。
---

## Abstract
Multimodal Large Language Models (MLLMs) excel in tasks like multimodal reasoning and cross-modal retrieval but face deployment challenges in real-world scenarios due to distributed multimodal data and strict privacy requirements. Federated Learning (FL) offers a solution by enabling collaborative model training without centralizing data. However, realizing FL for MLLMs presents significant challenges, including high computational demands, limited client capacity, substantial communication costs, and heterogeneous client data. Existing FL methods assume client-side deployment of full models, an assumption that breaks down for large-scale MLLMs due to their massive size and communication demands. To address these limitations, we propose **FedNano**, the first FL framework that centralizes the LLM on the server while introducing NanoEdge, a lightweight module for client-specific adaptation. NanoEdge employs modality-specific encoders, connectors, and trainable NanoAdapters with low-rank adaptation. This design eliminates the need to access or modify the LLM on clients, reducing client-side storage by **95%** and communication overhead to just **0.01%** of model parameters. By transmitting only compact NanoAdapter updates, FedNano handles heterogeneous client data and resource constraints while preserving privacy. Experiments demonstrate that FedNano outperforms prior FL baselines, bridging the gap between MLLM scale and FL feasibility, and enabling scalable, decentralized multimodal AI systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向预训练多模态大语言模型的轻量化联邦微调。

### 2. 核心内容
多模态大语言模型在跨模态检索与推理上表现优异，但分布式多模态数据与隐私约束使其难以集中部署训练。联邦学习虽可协同训练，却面临算力、通信与客户端异构等挑战，现有方法假设客户端部署完整模型而不适用于大模型。本文提出FedNano轻量化联邦微调方法，仅训练并传输少量参数以降低开销。实验表明其在多模态任务上兼顾性能与通信效率。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=YsruHaTNYS](https://openreview.net/forum?id=YsruHaTNYS)
