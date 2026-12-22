---
title: "Ivanti Suspends ITSM Cloud After AI-Assisted Attack and Credential Abuse"
date: 2026-12-22 11:11:31 +0000
categories: [Daily Signal]
tags: [supply-chain, iam, azure, data-breach]
severity: critical
must_know: true
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/
  - name: SecurityWeek
    url: https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
---

Ivanti suspended all ITSM cloud environments on Monday to respond to an AI-powered cyberattack that first affected its Washington (WAZ) data center region.
The attacker used credentials harvested during the attack to target customer environments, succeeding in at least one instance.
Microsoft tracks a suspected AI-assisted campaign as Storm-3429, which has targeted Ivanti service principals and application integrations in Entra ID tenants since December 19.
Ivanti customers should review sign-ins and activity for Ivanti-related app registrations and service principals, and rotate their credentials.
