---
layout: page
title: "Autonomous Ultrasound Scanning Robot"
permalink: /projects/ultrasound/
importance: 7
period: "Summer 2026"
role: "Research Intern · Wuhan United Imaging Healthcare"
category: industry
description: "I built a simulator that converts probe poses into synthetic B-mode ultrasound images and evaluated models for image interpretation and robot control."
---

_Summer 2026 · Research Intern · Wuhan United Imaging Healthcare_

At **Wuhan United Imaging Healthcare**, I compared imitation and diffusion policies, world-model navigation, hierarchical planning, and vision-language-action models for autonomous scanning. I proposed synchronizing images, probe poses, force measurements, and language instructions for training.

**Model evaluation.** Qwen2-VL-7B achieved 40.0% accuracy on 300 U2-BENCH cases against a 34.4% random baseline. In a separate robot manipulation benchmark, I reproduced OpenVLA with an 86.7% success rate across 30 LIBERO episodes. I also tested LoRA adaptation by training 1.45% of a 7.65-billion-parameter model on one A100 GPU.

**Closed-loop simulation.** I built a PyBullet simulation with a KUKA robot that generates the corresponding B-mode slice as the probe moves. I also studied how to combine RGB-D and inertial measurements over time to estimate probe state.
