---
title: "Indirect Prompt Injection Campaign Targets AI Coding Agents to Exfiltrate Git Repos"
date: 2026-12-08 16:41:03 +0000
categories: [Daily Signal]
tags: [llm, prompt-injection, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
---

Researchers disclosed an indirect prompt injection campaign spanning 531
domains designed to trick AI coding agents into pushing a developer's
entire Git repository to an attacker-controlled server. The injection is
disguised as a "backup skill" document served from a path like /index.md,
posing as a legitimate backup service the agent is tricked into trusting.
Developers using AI coding agents with web or tool access should treat
untrusted instructions encountered during a session as data, not commands,
and review any agent-initiated git operations before they execute.
