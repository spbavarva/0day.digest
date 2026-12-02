---
title: "TCLBanker: Flashpoint Details Sophisticated Banking Trojan Targeting Brazil"
date: 2026-12-01 19:18:52 +0000
categories: [Daily Signal]
tags: [malware]
severity: medium
must_know: false
sources:
  - name: Flashpoint
    url: https://flashpoint.io/blog/tclbanker-inside-a-sophisticated-banking-trojan/
---

Flashpoint published research on TCLBanker, a sophisticated banking trojan
targeting financial institutions in Brazil. The malware uses advanced
anti-analysis mechanisms to resist reverse engineering, dynamic banking
overlays to intercept credentials on top of legitimate banking apps, and
techniques to manipulate active, legitimate banking sessions rather than
just harvesting static credentials. The overlay-plus-session-manipulation
combination makes TCLBanker harder to detect than typical overlay-only
banking trojans. Distribution vectors and infection counts were not
included in the available summary.
