---
title: "BunkerBuster Linux Kernel Flaw Bypasses IPv6 Host Firewall Rules"
date: 2026-12-30 08:14:11 +0000
categories: [Daily Signal]
tags: [vulnerability]
severity: medium
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/
---

A 12-year-old Linux kernel flaw dubbed BunkerBuster can let remote attackers
bypass host-based IPv6 firewall rules.

This can expose internal or restricted services such as SSH, even when the
firewall explicitly blocks external access.

Apply kernel updates from your distribution and do not rely on host firewall
rules alone to protect IPv6-reachable services.
