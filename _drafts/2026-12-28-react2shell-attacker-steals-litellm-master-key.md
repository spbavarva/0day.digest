---
title: "React2Shell Attacker Steals LiteLLM Master Key, Creates $1M Budget Virtual Key"
date: 2026-12-28 16:27:40 +0000
categories: [Daily Signal]
tags: [llm, rce, cloud-security, iam]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
---

Broadcom's cybersecurity division detailed a campaign targeting AI
infrastructure to steal credentials and compromise cloud accounts.
The activity ran from October 10 to 16, 2026, and involved a single IP address.
The attacker stole a LiteLLM master key and created a virtual key with a
$1 million budget.
Patch React2Shell exposure, rotate LiteLLM master keys on affected hosts, and
audit virtual keys and budgets for entries you did not create.
