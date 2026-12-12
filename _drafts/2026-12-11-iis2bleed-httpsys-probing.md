---
title: "Hackers Begin Probing Microsoft HTTP.sys IIS2Bleed Flaw"
date: 2026-12-11 13:37:18 +0000
categories: [Daily Signal]
tags: [vulnerability, cve, microsoft]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
---

Threat intelligence firm Previdian detected probing against its decoy honeypots for CVE-2026-145705, a newly patched Windows HTTP.sys flaw called IIS2Bleed.
The bug is a high-severity (CVSS 7.5) out-of-bounds read in the HTTP.sys driver that can leak memory contents.
Only probing has been observed so far; apply the Microsoft patch.
