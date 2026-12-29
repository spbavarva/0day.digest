---
title: "Red Hat Takes Ansible Galaxy Offline to Investigate Security Breach"
date: 2026-12-29 12:28:42 +0000
categories: [Daily Signal]
tags: [supply-chain, zero-day, devsecops, github]
severity: high
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/
  - name: SecurityWeek
    url: https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/
---

Red Hat has taken the Ansible Galaxy community hub offline while it
investigates a breach that security firm Lava reported over the weekend.

According to SecurityWeek, a zero-day flaw let an attacker run code during
collection imports and exposed API tokens, GitHub tokens, and admin
credentials in public logs.

If you publish to Galaxy, rotate your Galaxy API tokens and any linked GitHub
tokens, and watch for Red Hat's findings.
