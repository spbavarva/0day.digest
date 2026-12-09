---
title: "Chrome CORS Bypass Lets Attackers Force Insecure HTTP Navigation"
date: 2026-12-08 14:28:00 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec]
severity: medium
must_know: false
sources:
  - name: PortSwigger Research
    url: https://portswigger.net/research/racing-past-https-first
---

PortSwigger researchers detailed a vulnerability in Chrome 157 where a
mismatch between two separate checks in the browser's HTTPS-Upgrades logic
lets a malicious page force a top-level navigation to plain HTTP despite
HTTPS-first protections. The bug effectively creates a CORS vulnerability
by abusing "trusted insecure protocols" handling. The research shows how
browser security features that are individually correct can still be
bypassed when their checks don't agree on edge cases. Site operators
relying on HTTPS-Upgrades as a security boundary should review
PortSwigger's technical write-up for affected scenarios.
