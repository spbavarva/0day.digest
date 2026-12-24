---
title: "Microsoft Warns of Unpatched SMB Signing Flaw in Windows"
date: 2026-12-24 06:32:03 +0000
categories: [Daily Signal]
tags: [vulnerability, microsoft]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/
---

Microsoft warned of an unpatched flaw in SMB signing, which is meant to stop
file-sharing traffic from being tampered with in transit. It affects Windows 11
and Windows Server.

An attacker who can intercept a session signed with AES-GMAC could forge
session traffic and read, change, or delete files the signed-in user can
access, without an account on the server.

Review Microsoft's published mitigations while a patch is unavailable.
