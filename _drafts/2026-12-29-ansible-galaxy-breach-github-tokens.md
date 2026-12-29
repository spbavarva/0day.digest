---
title: "Ansible Galaxy Breached, Malicious Collections Target GitHub OAuth Tokens"
date: 2026-12-29 03:17:05 +0000
categories: [Daily Signal]
tags: [supply-chain, zero-day, github, data-breach, devsecops]
severity: critical
must_know: true
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/
  - name: SecurityWeek
    url: https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/
---

Attackers compromised Ansible Galaxy, the public registry for shared Ansible
automation code, and uploaded collections built to run on its servers and steal
credentials, StepSecurity reported. A zero-day flaw allowed code execution
during collection imports, exposing API tokens, GitHub tokens, and admin
credentials in public logs. The last upload queried Galaxy's database for users'
GitHub OAuth tokens. Red Hat has taken Galaxy offline while it investigates.

If you have signed in to Galaxy with GitHub, revoke that OAuth grant, rotate
Galaxy API tokens, and review your GitHub audit logs.
