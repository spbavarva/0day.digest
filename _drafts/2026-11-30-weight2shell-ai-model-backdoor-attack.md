---
title: "New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware"
date: 2026-11-30 17:53:41 +0000
categories: [Daily Signal]
tags: [llm, malware, supply-chain]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html
---

Researchers at CertiK disclosed Weight2Shell, a technique that causes two
machines running the same AI model with identical weights to produce
different behavior depending on the underlying hardware. The technique
undermines the assumption that identical model weights guarantee identical,
verifiable behavior across deployments. The finding has implications for AI
supply chain trust: verifying model weights by hash alone may not catch
hardware-triggered backdoors.
