---
title: "Critical NemesIIS Flaw in IIS/ASP.NET Exploited Within Hours of Disclosure"
date: 2026-12-09 11:26:24 +0000
categories: [Daily Signal]
tags: [cve, rce, vulnerability]
severity: critical
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/
---

A newly patched critical flaw in classic ASP.NET, tracked as CVE-2026-142748
(CVSS 9.8) and nicknamed NemesIIS, is already seeing active exploitation
attempts less than 24 hours after public disclosure. The bug is an
unauthenticated remote code execution issue affecting Microsoft IIS servers
with ASP.NET enabled, exploitable with a single HTTP request. Reported
attack surface includes IIS-hosted apps built on the vulnerable stack, such
as Exchange, RD Web Access, and Citrix remote-access portals. Organizations
running on-premises IIS/ASP.NET should patch immediately and check logs for
exploitation indicators given how quickly attackers moved after disclosure.
