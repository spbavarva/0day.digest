---
title: "IIS2Bleed Flaw Lets Attackers Steal ASP.NET Keys, Enables RCE"
date: 2026-12-09 15:52:58 +0000
categories: [Daily Signal]
tags: [cve, rce, vulnerability]
severity: high
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/
---

A new vulnerability dubbed IIS2Bleed, tracked as CVE-2026-145705, affects
Microsoft Windows IIS and allows unauthenticated remote attackers to read
server memory and steal ASP.NET cryptographic keys. Under certain
IIS/ASP.NET configurations, the stolen keys can potentially be leveraged
toward remote code execution. This is a distinct flaw from the separately
disclosed NemesIIS bug (CVE-2026-142748), though both affect the IIS/ASP.NET
stack. Administrators running IIS should check for patches covering
CVE-2026-145705 and rotate ASP.NET machine keys if compromise is suspected.
