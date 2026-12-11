---
title: "Two Linux TCP/IP Bugs Give Local Users Root Without a User Namespace"
date: 2026-12-10 16:23:21 +0000
categories: [Daily Signal]
tags: [vulnerability, privilege-escalation]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html
---

Researcher Hyunwoo Kim reported two flaws in the Linux kernel's TCP/IP code that let an ordinary local user gain root on an unpatched machine.
The exploits do not need a user namespace, which defenders often restrict to mitigate this kind of attack.
Fixes are already in the main Linux branches. Update kernels.
