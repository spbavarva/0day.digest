---
title: "Attacker Abuses University Firewall in WordPress Campaign That Scanned Over 351,000 Sites"
date: 2026-12-25 18:28:52 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec, wordpress]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html
---

Censys researchers disclosed a large-scale campaign targeting WordPress sites
that used an Indonesian university network's firewall as attack infrastructure.
The campaign scanned over 351,000 sites.

The addresses 103.69.197[.]43 and 103.69.197[.]44 belong to a single
FreeBSD-based OPNsense firewall on that network. WordPress operators should
check access logs for activity from both.
