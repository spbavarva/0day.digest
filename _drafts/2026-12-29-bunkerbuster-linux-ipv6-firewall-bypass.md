---
title: "BunkerBuster Linux Kernel Flaw Bypasses IPv6 Firewall Rules"
date: 2026-12-29 12:46:39 +0000
categories: [Daily Signal]
tags: [vulnerability, cve]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
---

A Linux kernel flaw can let traffic from the public IPv6 internet reach an SSH
service that the server's own firewall blocks, researchers at Ikotas Labs
demonstrated.

Tracked as CVE-2026-157642, it needs its own fix, separate from an earlier IPv6
firewall bypass patched this month.

Apply kernel updates that address this CVE, and do not rely only on the host
firewall to protect management services over IPv6.
