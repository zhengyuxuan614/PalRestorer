# PalRestorer:Crafting Degradation-Aware Task Affinity Graph for All-in-One Image Restoration

This repository is the official implementation of the paper:  **"Crafting Degradation-Aware Task Affinity Graph for All-in-One Image Restoration"**  
*Yuxuan Zheng, Man Liu, Feng Li, Yanyan Wei, Runmin Cong, Yao Zhao and Huihui Bai*  
*(Accepted by IEEE TCSVT)*

---
 

## 📢 News
- **[2026-08-25]** Code and pre-trained checkpoints are released!
- **[2026-07-31]** Paper accepted by IEEE TCSVT.

---

## 🔍 Overview
> **Abstract:** All-in-one image restoration (AiOIR) has shown great potential in addressing diverse degradations within a unified framework. However, degradation types often vary in semantic compatibility, where some share similar restoration patterns, others stem from fundamentally distinct physical processes, posing inconsistent optimization dynamics, which are frequently overlooked in existing methods. The intrinsic discrepancies between different tasks can result in suboptimal synergy or even interference, ultimately limiting performance on individual degradations. In this work, we propose PalRestorer, which explicitly explores task affinities to harmonize task-shared knowledge and reconcile optimization inconsistencies for AiOIR. Our approach first learns the statistical dependencies between low-quality observations and different degradation knowledge, deriving accurate and deterministic task-specific prompts. It then quantifies inter-task relationships and constructs a degradation-aware affinity graph. This allows aggregating semantically compatible shared knowledge from related tasks while eliminating negative transfer between dissimilar ones, yielding task-sharing pal prompts. Finally, we devise a dynamic modulation module that integrates optimally relevant task knowledge with such pal prompts, establishing a pal-task-informed restoration process. Experiments on diverse specific and composite degradations validate the superiority of our method.

<p align="center">
  <img src="assets/framework.jpg" width="95%" alt="Network Framework">
</p>

---

## 🛠️ Environment Setup

1. **Install PyTorch and Dependencies**
The project is built with PyTorch 3.8, PyTorch 1.8.1. CUDA 10.2, cuDNN 7.6.5 For installing, follow these instructions:

   ```bash
   conda install pytorch=1.8.1 torchvision=0.9.1 -c pytorch
   pip install tensorboard einops scikit-image pytorch_msssim opencv-python

---

## 📥 Pretrained Models

Download pre-trained models from the links below

| Task | Download Link |
| :--- | :---: |
| 5-Degradation | [Google Drive]https://drive.google.com/file/d/1lKDeRKZ6wER6shrol8Oi0tSVf3DDYaqx/view?usp=sharing |
| 10-Degradation | [Google Drive]https://drive.google.com/file/d/1qqeMo6Fdp5VoEOqdm--xLS38-0MTCjSU/view?usp=sharing |
| Composite Degradation | [Google Drive]https://drive.google.com/file/d/1V8lVaJVIeXPKDJasO8Z1nV2Mg0i_EppS/view?usp=sharing |

---
