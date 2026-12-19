---
title: Diagnosing and Mitigating Modality Interference in Multimodal Large Language Models
title_zh: 诊断并缓解多模态大语言模型中的模态干扰
authors: "Rui Cai, Bangzheng Li, Xiaofei Wen, Muhao Chen, Zhe Zhao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=0Cv0whP7l8"
tags: ["query:umr"]
score: 4.0
evidence: 诊断多模态大模型中的跨模态能力失衡问题
tldr: 多模态大语言模型在视觉问答等任务中常难以区分任务相关与无关信号，易受虚假跨模态输入误导。该文将这一现象定义为跨模态能力问题，即模型无法公平评估各模态信息，并在图像分类、纯文本问答等单模态任务中观察到显著性能退化。作者据此提出诊断与缓解方法，减少无关模态的干扰，为提升MLLM的模态鲁棒性与可靠性提供了分析视角。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: MLLM难以区分任务相关与无关信号，无关模态的虚假信息会导致性能显著下降。
method: 刻画跨模态能力问题，分析模态干扰成因，并提出缓解无关模态干扰的方法。
result: 在单模态与跨模态任务上验证了干扰的存在，缓解后模型对虚假输入的鲁棒性提升。
conclusion: 揭示并缓解了MLLM的跨模态能力失衡，为可靠多模态模型设计提供参考。
---

## Abstract
Multimodal Large Language Models have demonstrated impressive capabilities across tasks, yet they often exhibit difficulty in distinguishing task-relevant from irrelevant signals—particularly in tasks like Visual Question Answering—which can lead to susceptibility to misleading or spurious inputs. We refer to this broader limitation as the Cross-Modality Competency Problem—the model’s inability to fairly evaluate all modalities. This vulnerability becomes more evident in modality-specific tasks—such as image classification or pure text question answering—where models are expected to rely solely on one modality. In such tasks, spurious information from irrelevant modalities often leads to significant performance degradation. We refer to this failure as Modality Interference, which serves as a concrete and measurable instance of the cross-modality competency problem, and we further design a perturbation-based causal diagnostic experiment to verify and quantify this problem. To mitigate modality interference, we propose a novel framework to finetune MLLMs, including perturbation-based data augmentations with both heuristic perturbations and adversarial perturbations, and a consistency regularization strategy applying on model outputs with original and perturbed inputs. Experiments on multiple benchmark datasets (image-heavy, text-heavy and multimodal tasks) and multiple model families with different scales demonstrate significant improvements in robustness and cross-modality competency, indicating our method's effectiveness in boosting unimodal reasoning ability while enhancing performance on multimodal tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
诊断多模态大模型中的跨模态能力失衡问题。

### 2. 核心内容
多模态大语言模型在视觉问答等任务中常难以区分任务相关与无关信号，易受虚假跨模态输入误导。该文将这一现象定义为跨模态能力问题，即模型无法公平评估各模态信息，并在图像分类、纯文本问答等单模态任务中观察到显著性能退化。作者据此提出诊断与缓解方法，减少无关模态的干扰，为提升MLLM的模态鲁棒性与可靠性提供了分析视角。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=0Cv0whP7l8](https://openreview.net/forum?id=0Cv0whP7l8)
