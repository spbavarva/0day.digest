---
title: "New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware"
date: 2026-11-30 17:53:41 +0000
categories: [Daily Signal]
tags: [ai-safety, llm, supply-chain]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html
---

Web3 security firm CertiK disclosed a technique called Weight2Shell that
causes two machines loading identical AI model weights to behave
differently depending on the underlying hardware. The technique undermines
the common assumption that identical weights guarantee identical model
behavior across systems.

This opens a path for hardware-targeted backdoors to hide inside model
weights that appear clean under inspection elsewhere. The disclosure is a
proof-of-concept demonstration, not a report of in-the-wild exploitation.
