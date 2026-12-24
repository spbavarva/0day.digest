---
title: "40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure"
date: 2026-12-24 09:24:19 +0000
categories: [Daily Signal]
tags: [supply-chain, malware, llm, ai-safety]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html
---

JFrog has detailed a coordinated campaign abusing Hugging Face repositories to
devise ways of targeting AI model infrastructure.

It involves more than 40 systematically named repositories with malicious pickle
payloads, crafted model files, malformed SafeTensors objects, and probes.

Treat third-party models as untrusted input: avoid loading pickle files from
unknown publishers and isolate model loading and conversion pipelines.
