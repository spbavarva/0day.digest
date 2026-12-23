---
title: "DNSSEC Flaw Let Attackers Forge Authenticated Answers in BIND, Knot and PowerDNS"
date: 2026-12-23 12:56:04 +0000
categories: [Daily Signal]
tags: [vulnerability, dns]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
---

A DNSSEC validation flaw affected BIND, Knot Resolver and PowerDNS Recursor.
Vulnerable resolvers could return forged addresses for nonexistent names and mark the answers as authenticated.
An attacker needed only their own DNSSEC-signed domain to forge answers for nonexistent names in the parent zone above it.
No traffic interception was required.
Operators of validating resolvers should check vendor advisories and update.
