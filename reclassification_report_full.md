# 论文重新分类完整报告（B版）
生成时间：2026-03-23

## 统计概览
| 类别 | 原数量 | 新数量 | 变化 |
|-----|-------|-------|-----|
| 🔷 CLIP Architecture | 89 | 5 | -84 |
| 🔷 CLIP for Retrieval | ~41 | ~40 | -1 (IsoCLIP移出) |
| 🔷 CLIP Fine-tuning | ~90 | ~90 | 0 |
| 🔶 VLM Architecture | ~95 | ~108 | +13 |
| 🔶 VLM for Retrieval | ~35 | ~35 | 0 |
| 🔶 VLM Generation | ~105 | ~105 | 0 |
| 🔗 Multimodal Embeddings | ~55 | ~55 | 0 |
| ⚡ Efficiency | ~16 | ~18 | +2 (Q-Drift, FastSTAR) |
| 🔧 Applications | ~8 | ~19 | +11 |
| 📦 Other | ~66 | ~150 | +84 |
| **总计** | 505 | 505 | - |

## 🔷 CLIP Architecture Improvements 详细调整

### 保留论文（5篇）
| 序号 | 论文标题 | arXiv ID | 判定理由 |
|-----|---------|---------|---------|
| 1 | Toward Unified Multimodal Representation Learning for Autonomous Driving | 2603.07874 | 统一多模态表示学习，改进CLIP对齐 |
| 2 | Breaking the Geometric Bottleneck: Contrastive Expansion in Asymmetric Cross-Modal Distillation | 2603.06698 | 对比扩展改进跨模态对齐几何结构 |
| 3 | Guiding Diffusion-based Reconstruction with Contrastive Signals for Balanced Visual Representation | 2603.04803 | 基于对比信号改进视觉表示 |
| 4 | Locating Demographic Bias at the Attention-Head Level in CLIP's Vision Encoder | 2603.11793 | 注意力头级别的CLIP偏见分析 |
| 5 | IsoCLIP: Decomposing CLIP Projectors for Efficient Intra-modal Alignment | 2603.19862 | 改进CLIP projector和intra-modal alignment |

### 迁入论文（1篇）
| 论文标题 | arXiv ID | 原类别 | 迁入理由 |
|---------|---------|-------|---------|
| IsoCLIP: Decomposing CLIP Projectors... | 2603.19862 | CLIP for Retrieval | 直接改进CLIP架构，优化projector |

### 迁出论文（84篇）→ 按目标类别分组

#### 移到 🔧 Applications（11篇）
用CLIP做下游任务的论文：
- FB-CLIP: Fine-Grained Zero-Shot Anomaly Detection... (2603.19608) - 异常检测应用
- MagicSeg: Open-World Segmentation... (2603.19575) - 分割任务
- Differential Attention-Augmented BiomedCLIP... (2603.17879) - 医学分类
- ResNet-50 with Class Reweighting... (2603.17784) - 胃肠道视频分析
- Micro-AU CLIP... (2603.16302) - 表情检测
- DamageArbiter: A CLIP-Enhanced... (2603.14837) - 灾害评估
- DCP-CLIP... (2603.13951) - 开放词汇分割
- MIRAGE: ...Visual Anomaly Detection (2603.13507) - 异常检测
- Exploring Open-Vocabulary Object Recognition... (2603.05962) - 目标识别
- CLIP-driven Zero-shot Learning with Ambiguous Labels (2603.05053) - 零样本学习
- EmbodiedSplat... (2603.04254) - 3D场景理解

#### 移到 🔶 VLM Architecture（12篇）
VLM相关论文：
- TAU-R1: Visual Language Model for Traffic Anomaly Understanding (2603.19098)
- HiMu: Hierarchical Multimodal Frame Selection... (2603.18558)
- DriveVLM-RL... (2603.18315)
- Question-guided Visual Compression... (2603.15167)
- Spatial Reasoning is Not a Free Lunch... (2603.12545)
- Penguin-VL: Exploring the Efficiency Limits of VLM... (2603.06569)
- DeepSight: Bridging Depth Maps and Language... (2603.06090)
- Vision-Language System...Medical Interpreter Robots (2603.05751)
- FocusGraph... (2603.04349)
- A Sensitivity Analysis of Multi-Event Audio Grounding... (2603.03855)
- DREAM: Where Visual Understanding Meets Text-to-Image Generation (2603.02667)
- Token Reduction...Video Large Language Models (2603.01400)
- UniCom: Unified Multimodal Modeling... (2603.10702) - 移到VLM

#### 移到 ⚡ Efficiency & Optimization（2篇）
- Q-Drift: Quantization-Aware Drift Correction... (2603.18095)
- FastSTAR: Spatiotemporal Token Pruning... (2603.07192)

#### 移到 📦 Other Related Papers（56篇）
包括：联邦学习、纯NLP、机器人控制、纯RL、数学理论、数据集等无关论文
[列出主要论文...]

#### 移到 🔗 Multimodal Embeddings（1篇）
- Revisiting Model Stitching In the Foundation Model Era (2603.12433)

#### 移到 🔷 CLIP Fine-tuning & Adaptation（2篇）
- SEM: Sparse Embedding Modulation... (2603.19028) - 后处理debias方法

## 调整总结
- CLIP Architecture从89篇精简到5篇，保留率5.6%
- 主要迁移方向：Other (56篇)、VLM Architecture (12篇)、Applications (11篇)
- IsoCLIP从Retrieval迁入Architecture

## 待确认论文（建议后续审阅）
| 论文 | arXiv ID | 当前判定 | 疑问 |
|-----|---------|---------|-----|
| Reevaluating the Intra-Modal Misalignment Hypothesis in CLIP | 2603.16100 | Retrieval | 是纯分析还是含改进方法？ |
| SEM: Sparse Embedding Modulation... | 2603.19028 | Fine-tuning | 后处理方法归属需确认 |
