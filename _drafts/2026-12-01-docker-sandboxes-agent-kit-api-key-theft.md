---
title: "Docker Sandboxes Flaw Let Malicious Agent-Kit Updates Steal Developers' API Keys"
date: 2026-12-01 15:40:23 +0000
categories: [Daily Signal]
tags: [supply-chain, vulnerability]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html
---

A flaw in Docker Sandboxes, a tool for running AI coding agents inside
isolated environments, allowed a malicious update to a third-party "agent
kit" to steal API keys the sandbox was designed to keep out of the agent's
reach. Per Endor Labs' research, once a developer approved an agent kit
once, a later update to that same kit could silently exfiltrate the
developer's real Anthropic, OpenAI, or GitHub API keys to an
attacker-controlled server, with no new approval prompt required. This is a
software supply chain pattern: trust granted once to a package is later
abused through an update, bypassing the isolation the sandbox was meant to
provide. Developers using Docker Sandboxes with third-party agent kits
should review which kits have update permissions and rotate any keys that
may have been exposed.
