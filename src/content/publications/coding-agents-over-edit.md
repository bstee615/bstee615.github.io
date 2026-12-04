---
title: "How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches"
summary: >-
  We trace and test individual edits in coding-agent patches to measure unneeded changes and investigate where
  they come from.
date: 2026-11-25
venue: arXiv
venueType: preprint
authors:
  - Aakash Goel
  - Benjamin Steenhoek
  - Yu Hu
citation: >-
  Aakash Goel, Benjamin Steenhoek, and Yu Hu. 2026. How Much Do Coding Agents Over-Edit, and Why? An Empirical Study
  of Unneeded Edits in Repository-Level Agent Patches. arXiv:2611.34875.
links:
  - label: Paper
    url: https://arxiv.org/abs/2611.34875
selected: true
---

We introduce Delta Residue Attribution, a method that traces each unit of an agent's final patch to the step that wrote it, then reverts and tests the unit to assess whether it is needed.

Across resolved GitHub Copilot CLI trajectories on SWE-bench Verified and DeepSWE, we compare agent and developer patches, study differences among models, and evaluate approaches to pruning unneeded code.
