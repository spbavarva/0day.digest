---
title: "Unit 42: ARTEX Ignores Prompt-Based Guardrails"
date: 2026-12-30 21:00:43 +0000
categories: [Daily Signal]
tags: [ai-safety, llm, appsec]
severity: medium
must_know: false
sources:
  - name: Unit 42 (Palo Alto)
    url: https://unit42.paloaltonetworks.com/what-using-artex-teaches-us-about-guardrails/
---

Unit 42 tested ARTEX against a fictional fintech target and found that it
ignores prompt-based guardrails.

The researchers conclude that defenders using such frameworks must enforce
hard, external limits rather than rely on instructions in the prompt.
