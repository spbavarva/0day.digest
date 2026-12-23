---
title: "Linux Kernel Publishes 548 CVEs in a Day, Including 14-Year-Old TUN Memory Read"
date: 2026-12-23 12:16:48 +0000
categories: [Daily Signal]
tags: [cve, vulnerability, linux]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html
---

The Linux kernel project announced 548 CVEs on December 22, 71% more than in the previous two weeks combined.
Among them is a 14-year-old flaw in the TUN network driver that lets an unprivileged local user read kernel memory.
Exploitation requires a system that allows that user to create the needed namespaces and virtual network devices.
The fix is in released stable kernels. Update, and consider restricting unprivileged user namespaces.
