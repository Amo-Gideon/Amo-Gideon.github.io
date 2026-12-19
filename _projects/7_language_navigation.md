---
layout: page
title: "Language-Guided Navigation Agent"
description: "Qwen2.5-0.5B navigation agent trained with LoRA SFT on BFS demonstrations followed by REINFORCE with a KL penalty against a frozen reference."
importance: 3
category: research
github: Amo-Gideon/rl-portfolio
---

An end-to-end language-agent project ([code](https://github.com/Amo-Gideon/rl-portfolio/tree/main/language-guided-navigation)): a Qwen2.5-0.5B-Instruct model learns to act in a custom text-based grid world, following instructions such as *"Go to the red house and report its color"* and emitting structured JSON actions (`move_forward`, `turn_left`, `turn_right`, `look`, `answer`).

- **Environment:** deterministic grid world with landmarks and decomposed verifiable rewards (answer accuracy, format validity, action validity).
- **SFT stage:** LoRA fine-tuning on shortest-path BFS expert trajectories.
- **RL stage:** REINFORCE with mean baseline and a KL penalty against a frozen reference model—reproducing the SFT-then-RL recipe in miniature.
- **Results:** success rate improves from 9/20 (45%) after SFT to 11/20 (55%) after RL fine-tuning, with seeded evaluation.
