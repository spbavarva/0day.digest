---
title: "Critical Cacti Flaw Lets Unauthenticated Attackers Create Admin Accounts on Some Nginx Setups"
date: 2026-12-28 05:46:55 +0000
categories: [Daily Signal]
tags: [vulnerability, privilege-escalation, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html
---

A critical flaw in the Cacti network monitoring tool lets an unauthenticated
attacker create a permanent administrator account. Versions 1.2.0 through
1.2.31 are listed as affected.

The bypass works only where nginx passes requests to PHP-FPM without first
checking that the requested file exists.

Update to a fixed release per the project advisory, add a file-existence check
to the nginx PHP handler, and audit Cacti for unknown admin accounts.
