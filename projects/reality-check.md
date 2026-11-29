---
title: "Reality Check Brain (Team Astro)"
description: "A fully offline policy for a UR12e arm that sorts and seats bolts, nuts and washers from RGB cameras and one plain-English instruction. I led evals: 46 of 48 practice reps finish in simulation."
tags: ["Hackathon", "Robotics", "Evals", "Vision", "VLM", "Python"]
images: ["/events/reality-check-scene.jpg"]
layout: "imageRight"
date: "2026-11-29"
brandIcon:
category: "hackathon"
hackathonName: "Reality Check Hackathon"
displayDate: "November 2026"
priority: 2
githubUrl: "https://github.com/FHL-08/reality_check_brain"
---

# Reality Check Brain

Reality Check hackathon, 28–29 November 2026, as Team Astro. Result pending.

A fully offline policy for a UR12e arm that sorts and seats fasteners (bolts, nuts, washers) from RGB cameras and one plain-English instruction.

- **See:** our ConvNeXt-T keypoint CNN, retrained from ImageNet on our own simulator renders
- **Understand:** Qwen3-VL-8B with our LoRA; exact plan on held-out instructions went from 58.8% to 98.4%
- **Plan:** SymSkill A* search over typed skills
- **Move:** LPV-DS skills, Lyapunov-stable
- **Guard:** joint, speed and box limits, plus learned collision checks

46 of 48 practice reps finish in simulation.

## My role

Evals lead: an A/B switch system, same-seed regression checks and failure reviews, across 95 commits.

Team: Faisal (robotics and control), Jack (evals and training), Mahgoub (planning VLM).

## Stack

Python, ConvNeXt-T, Qwen3-VL-8B with LoRA, A* planning, LPV-DS.
