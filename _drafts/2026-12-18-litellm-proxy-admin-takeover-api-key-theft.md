---
title: "Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider Key Theft"
date: 2026-12-18 12:02:23 +0000
categories: [Daily Signal]
tags: [llm, vulnerability, appsec, cve]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
---

LiteLLM maintainers disclosed five security advisories affecting the open-source AI gateway proxy.
A caller holding any valid key could take full administrative control of the gateway.
The gateway stores AI provider API keys and its master key, which an attacker could then read.
Operators should apply the patched release from the advisories and rotate provider keys and the master key if exposure is possible.
