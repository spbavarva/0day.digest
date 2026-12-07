---
title: "Microsoft Exchange Server Zero-Day Exploited to Hijack OWA Sessions"
date: 2026-12-07 08:30:41 +0000
categories: [Daily Signal]
tags: [zero-day, xss, vulnerability]
severity: critical
must_know: true
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/
  - name: Dark Reading
    url: https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day
  - name: SecurityWeek
    url: https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/
---

Microsoft shared mitigations for a critical-severity zero-day in
on-premises Exchange Server that is being actively exploited in
cross-site scripting (XSS) attacks against Outlook Web Access (OWA)
users. The flaw lets an unauthenticated attacker hijack a victim's OWA
session, and reporting indicates it can let an attacker read a
recipient's email or send mail on their behalf. No CVE identifier has
been published yet, and a full patch is still pending. Exchange
administrators should apply Microsoft's interim mitigations immediately
and monitor OWA access logs for anomalous session activity.
