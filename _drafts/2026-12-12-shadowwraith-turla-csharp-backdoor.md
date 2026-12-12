---
title: "Microsoft Details ShadowWraith Backdoor That Compiles C# in Memory"
date: 2026-12-12 09:44:28 +0000
categories: [Daily Signal]
tags: [malware, microsoft]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
---

Microsoft detailed ShadowWraith, a Windows backdoor used by attackers suspected to belong to Russia's Turla espionage group.
It compiles and runs C# source code sent by its operators in memory on the infected machine.
Because the code arrives from the operators, behavior is set after infection rather than fixed in the file, which complicates static detection.
