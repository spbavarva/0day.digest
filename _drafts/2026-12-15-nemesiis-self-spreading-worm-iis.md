---
title: "Self-Spreading Worm Exploits Critical ASP.NET Flaw CVE-2026-142748 to Infect IIS Servers"
date: 2026-12-15 09:27:30 +0000
categories: [Daily Signal]
tags: [rce, cve, malware, microsoft, vulnerability]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/
---

ESET disclosed a self-spreading worm, "NemesIIS Autohunt", that exploits the newly patched critical ASP.NET flaw CVE-2026-142748 (CVSS 9.8, aka NemesIIS).

The flaw allows unauthenticated remote code execution on Microsoft IIS and ASP.NET systems.

The worm scans for and breaches vulnerable servers automatically. Patch affected servers.
