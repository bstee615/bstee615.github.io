---
title: "Building a Unified Inline Code Editing Model for GitHub Copilot"
summary: >-
  We unify code completion, nearby edits, and long-distance edits in a single model that predicts anchored diff
  patches, enabling multiple edits per response.
date: 2026-11-24
venue: arXiv
venueType: preprint
authors:
  - Julia Gong
  - Benjamin Liggett
  - Shengjie Ma
  - Ulugbek Abdullaev
  - Zhehui Liao
  - Benjamin Steenhoek
  - Gaurav Mittal
  - Fuhui Fang
  - Satarupa Guha
  - Hang Zhao
  - Anand Mooga
  - Cheng Long
  - Benjamin Simmonds
  - Soojin Choi
  - Luciana Abud
  - Nathan Halstead
  - Alexandru Dima
  - Yu Hu
  - Elsie Nallipogu
citation: >-
  Julia Gong, Benjamin Liggett, Shengjie Ma, Ulugbek Abdullaev, Zhehui Liao, Benjamin Steenhoek, Gaurav Mittal,
  Fuhui Fang, Satarupa Guha, Hang Zhao, Anand Mooga, Cheng Long, Benjamin Simmonds, Soojin Choi, Luciana Abud,
  Nathan Halstead, Alexandru Dima, Yu Hu, and Elsie Nallipogu. 2026. Building a Unified Inline Code Editing Model
  for GitHub Copilot. arXiv:2611.33314.
links:
  - label: Visual Studio Code Blog '26
    url: https://code.visualstudio.com/blogs/2026/12/01/technical-report-building-unified-inline-code-editing-model
  - label: Paper
    url: https://arxiv.org/abs/2611.33314
selected: true
---

We present a unified model for code completion, nearby edits, and long-distance edits using a sequence of anchored diff patches. The model can produce multiple edits in one response, allowing the client to cache later suggestions.

The paper describes the training, evaluation, and client design behind the model, including synthetic multi-edit supervision and reinforcement learning. Online experiments measure improvements in suggestion latency, output tokens, and dismissed suggestions.
