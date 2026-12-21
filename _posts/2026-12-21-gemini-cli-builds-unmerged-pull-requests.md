---
title: "Attackers Run Malicious Code in Gemini CLI Builds via Unmerged Pull Requests"
date: 2026-12-21 12:21:36 +0000
categories: [Daily Signal]
tags: [supply-chain, github, devsecops, google]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html
---

Unmerged pull requests ran attacker code in the builds of Gemini CLI, Genesis, tRPC and other open-source projects late last week.
A near-identical wave followed yesterday.
The clearest exposure is the API key used by Gemini CLI's test jobs, which one script captured in an encrypted file that anyone could download.
No stolen secret has been confirmed so far.
Maintainers should review CI triggers that run untrusted PR code and rotate exposed keys.
