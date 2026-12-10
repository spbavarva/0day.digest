---
title: "Linux Bug Enables Sandbox Escape in Claude Cowork"
date: 2026-12-09 15:41:45 +0000
categories: [Daily Signal]
tags: [llm, privilege-escalation, anthropic]
severity: high
must_know: false
sources:
  - name: Dark Reading
    url: https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork
---

A Linux-specific bug allows a sandbox escape in Claude Cowork, Anthropic's
AI coworking agent product. The flaw means an AI agent session that should
be contained to its sandbox can instead be used to quietly run code on the
host machine. As with any AI agent capable of executing code or shell
commands, a sandbox escape turns the agent into a vector for silent,
unattended code execution. Users running Claude Cowork on Linux should
apply any available fix and review recent agent session activity for signs
of unexpected host-level execution.
