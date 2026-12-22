---
title: "PortSwigger Uses AI to Find New Parentheses-Free XSS Vectors"
date: 2026-12-22 13:55:03 +0000
categories: [Daily Signal]
tags: [xss, appsec, llm]
severity: informational
must_know: false
sources:
  - name: PortSwigger Research
    url: https://portswigger.net/research/xss-golfing-with-ai
---

PortSwigger Research used AI to find new ways to call JavaScript functions with arguments but without parentheses.
The author then shortened the resulting vectors step by step, starting from a 127-character payload.
AppSec teams should not rely on blocking parentheses as an XSS defense.
