---
title: Dual-Combiner Network with Multi-Attention for Composed Image Retrieval
title_zh: 面向组合图像检索的多注意力双组合网络
authors: "Tao Yao, Lixian Wang, Ying Li, Zongchao Huang, Zhifeng Xu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=2K1iI781qf"
tags: ["query:umr"]
score: 7.0
evidence: 以多注意力融合参考图像与修改文本的组合图像检索
tldr: 组合图像检索需依据参考图像与修改文本组成的多模态查询找回目标图像，但现有方法多聚焦文本指定内容，忽视未被提及区域与目标图像的一致性。本文提出DCMA双组合多注意力网络，融合自注意力、交叉注意力与通道注意力，建立更完整的文本词元与视觉区域对应关系。实验验证该机制能更准确地将参考图像与修改文本合成为目标查询，为多模态查询下的图像检索提供了更全面的语义对齐思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 组合图像检索需同时理解参考图像与修改文本，现有方法常忽略未被文本提及区域与目标图像的一致性。
method: 提出DCMA网络，融合自注意力、交叉注意力与通道注意力，统一建模文本词元与视觉区域的细粒度对应。
result: 在组合图像检索任务上验证多注意力组合机制能更准确地把参考图像与修改文本合成目标查询。
conclusion: 为多模态查询下的图像检索提供更完整的语义对齐与区域一致性建模思路。
---

## Abstract
Composed Image Retrieval (CIR) is a challenging task that aims to retrieve target images based on multimodal queries consisting of a reference image and modifying text. Due to the semantic and modal gaps between images and text, existing CIR methods struggle to accurately compose reference images and modifying text. Although some of these methods can establish fine-grained correspondences between local text tokens and visual regions, they often focus on text-specified content in the reference image, which overlooks the consistency of unmentioned regions with the target image. To address the limitation, we propose a novel Dual-Combiner with Multi-attention (DCMA) network that integrates self-attention, cross-attention, and channel-attention mechanisms to well capture the query intent of users. Specifically, the Global Combiner leverages the multi-attention framework to capture global context information of the query intent of users. In parallel, the Local Combiner is designed to maintain the fine-grained information of reference images in the fused representations for preserving the consistency between the reference and target images. Therefore, the proposed DCMA can precisely encode multi-granularity multi-modal query information into the fused representations by using the multi-attention framework. Extensive experiments demonstrate that DCMA achieves new state-of-the-art results across multiple benchmark datasets, validating its effectiveness in capturing complex multi-modal interactions for composed image retrieval. The source code for this work will be available later.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以多注意力融合参考图像与修改文本的组合图像检索。

### 2. 核心内容
组合图像检索需依据参考图像与修改文本组成的多模态查询找回目标图像，但现有方法多聚焦文本指定内容，忽视未被提及区域与目标图像的一致性。本文提出DCMA双组合多注意力网络，融合自注意力、交叉注意力与通道注意力，建立更完整的文本词元与视觉区域对应关系。实验验证该机制能更准确地将参考图像与修改文本合成为目标查询，为多模态查询下的图像检索提供了更全面的语义对齐思路。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=2K1iI781qf](https://openreview.net/forum?id=2K1iI781qf)
