---
title: "Critical Apache ActiveMQ Classic Flaw Allows Unauthenticated RCE via WebSockets"
date: 2026-12-28 04:16:20 +0000
categories: [Daily Signal]
tags: [rce, vulnerability, cve]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html
---

A critical flaw in the Apache ActiveMQ Classic message broker can let an
attacker run code without logging in.

Installations with a WebSocket connector enabled and reachable are exposed.

Upgrade to 5.19.13 or 6.4.1. Until then, disable the WebSocket connector or
restrict network access to it.
