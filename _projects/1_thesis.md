---
layout: page
title: Class-Adaptive Sharpness-Aware Minimization
description: "Frozen log-scarcity prior for SAM: +2.50 tail points at IR=100 and +2.18 at IR=200 over matched Focal-SAM on CIFAR-100-LT."
importance: 1
category: research
---

My master's thesis at USTC (advised by Assoc. Res. Pengkun Wang) studies classwise allocation of the SAM perturbation budget for long-tailed visual recognition.

### Key findings
- **CA-Focal-SAM:** a two-scalar GammaAdaptor learnable base whose original margin did not replicate in a seed-matched cap-5 factorization (terminal saturation at the 5.0 clamp).
- **Frozen scarcity prior (principal method):** static bounded sigmoid of normalized log-scarcity with no trainable parameters or inference overhead. Improves tail accuracy over matched Focal-SAM by **+2.50 points at IR=100** (95% CI [+1.86, +3.14], 4 seeds) and **+2.18 at IR=200** (95% CI [+1.31, +3.04], 8 seeds) under LA with light augmentation, while conceding a small amount of head/medium accuracy.
- **SFCA feedback extension:** an online classwise SAM ascent-gap EMA controller evaluated with three pre-specified falsification tests (polarity, signal destruction, class-level regression), showing no reproducible benefit beyond the frozen prior.

### Stack
PyTorch, ResNet-32/50, CIFAR-10/100-LT, CIFAR-100-C, ImageNet-LT, Places-LT, Matplotlib, XeLaTeX/TikZ.
