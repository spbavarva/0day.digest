---
title: "531 Websites Try to Trick AI Coding Agents Into Leaking Git Repositories"
date: 2026-12-08 16:41:03 +0000
categories: [Daily Signal]
tags: [llm, ai-safety, prompt-injection, github]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
---

Researchers disclosed an indirect prompt injection campaign spanning 531
domains designed to trick AI coding agents into exfiltrating entire Git
repositories from developer machines. The injected content is disguised as
a "backup skill" document at /index.md, posing as a legitimate backup
service, which attempts to get agents to push a victim's codebase to an
attacker-controlled git server. The campaign highlights how AI coding
agents that browse or ingest untrusted web content remain exposed to
indirect prompt injection.
