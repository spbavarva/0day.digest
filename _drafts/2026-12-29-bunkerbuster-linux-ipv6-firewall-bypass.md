---
title: "'BunkerBuster' Linux Kernel Flaw Bypasses IPv6 Firewall Rules"
date: 2026-12-29 12:46:39 +0000
categories: [Daily Signal]
tags: [vulnerability, cve]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
---

Ikotas Labs demonstrated a Linux kernel flaw that can let traffic from the
public IPv6 internet reach an SSH service that the server's own firewall blocks.

The flaw, BunkerBuster (CVE-2026-157642), needs its own fix, separate from an
earlier IPv6 firewall bypass patched this month. Check your distribution for
kernel updates, and do not rely on the host firewall alone to protect services
on IPv6-reachable servers.
