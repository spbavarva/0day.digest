---
title: "Linux Kernel Issues 548 CVEs in One Day, Including 14-Year-Old TUN Memory Read"
date: 2026-12-23 12:16:48 +0000
categories: [Daily Signal]
tags: [cve, vulnerability]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html
---

The Linux kernel project announced 548 CVEs on Tuesday, 71% more than in the previous two weeks combined.
They include a 14-year-old flaw in the TUN network driver that lets an unprivileged local user read kernel memory.
Exploitation requires the user to be able to create the needed namespaces and virtual network devices.
The fix is in released stable kernels. Update, and consider restricting unprivileged namespaces.
