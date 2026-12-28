---
title: "React2Shell Attacker Steals LiteLLM Master Key, Mints $1 Million Virtual Key"
date: 2026-12-28 16:27:40 +0000
categories: [Daily Signal]
tags: [llm, rce, iam, cloud-security]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
---

Broadcom researchers detailed a campaign targeting AI infrastructure to steal
credentials and compromise cloud accounts, observed October 10 to 16, 2026.

The attacker used React2Shell, stole a LiteLLM master key and created a virtual
key with a $1 million budget.

Patch React2Shell exposure, rotate LiteLLM master keys on any affected host, and
audit virtual keys for unexpected entries or large budgets.
