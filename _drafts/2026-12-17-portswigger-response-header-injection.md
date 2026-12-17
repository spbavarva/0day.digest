---
title: "PortSwigger: Response Header Injection Can Be More Than Low Impact"
date: 2026-12-17 13:56:31 +0000
categories: [Daily Signal]
tags: [appsec, xss]
severity: informational
must_know: false
sources:
  - name: PortSwigger Research
    url: https://portswigger.net/research/response-header-injection
---

PortSwigger argues response header injection is often written off as low impact.

The research shows how a single injected header can silently exfiltrate secrets, poison the browser cache and fix sessions.
