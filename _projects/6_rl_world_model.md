---
layout: page
title: "RL Research: World-Model Control of a Robot Arm"
description: "Self-directed RL portfolio: model-free PPO vs. MLP-ensemble world model with CEM planning on a PyBullet 2-link arm, plus DQN and RLHF reproductions."
importance: 2
category: research
github: Amo-Gideon/rl-portfolio
---

A [self-directed research portfolio](https://github.com/Amo-Gideon/rl-portfolio) exploring decision-making from model-free control to world-model planning.

### Task
A planar 2-link robot arm reaches random target points in two matching environments: a kinematic environment and a PyBullet URDF dynamics environment (real masses, gravity, and a torque-saturated PD servo at 60/240 Hz).

### Methods
- **Model-free:** PPO via Stable-Baselines3 (250k–500k timesteps, CPU) and a from-scratch PPO (Gaussian actor-critic, GAE, clipped surrogate) in plain PyTorch.
- **Model-based:** ensemble of 5 MLP dynamics models trained on 60k transitions; cross-entropy method (CEM) planner (400 candidates × 3 iterations, MPC-style replanning every step).

### Results (held-out episodes)
- **Single-target reaching (100 episodes):** CEM **100.0%** vs. PPO **83.0%** success, at ~160× wall time per step.
- **OOD physics shifts (20 episodes/condition, no retraining):** CEM holds **100%** under doubled link mass, 1.5× gravity, halved torque limit, and halved servo gains; PPO drops to 70–80%.
- **Planning-horizon ablation (30 episodes):** horizon 10 matches H=20 accuracy at 2.5× lower compute.
- **Obstacle avoidance (30 episodes):** a clearance cost inside the planner cuts contact rate from 57% to 23% and attains 57% success, where five PPO configurations (0–13%) failed.

Code, training logs, and evaluation configs: [github.com/Amo-Gideon/rl-portfolio](https://github.com/Amo-Gideon/rl-portfolio) (MIT license).
