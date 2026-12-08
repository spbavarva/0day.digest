---
title: "PortSwigger Research: Chrome HTTPS-Upgrades CORS Bypass"
date: 2026-12-08 14:28:00 +0000
categories: [Daily Signal]
tags: [appsec, vulnerability, google]
severity: medium
must_know: false
sources:
  - name: PortSwigger Research
    url: https://portswigger.net/research/racing-past-https-first
---

PortSwigger researchers detailed a CORS vulnerability involving trusted but
insecure protocols in Chrome's HTTPS-Upgrades code, disclosed under the
title "Racing Past HTTPS-First." A mismatch between two separate checks in
the HTTPS-upgrade logic lets an attacker-controlled page force a plain-HTTP
top-level navigation, bypassing protections HTTPS-First is meant to
provide. The issue was reported as fixed in Chrome 157.
