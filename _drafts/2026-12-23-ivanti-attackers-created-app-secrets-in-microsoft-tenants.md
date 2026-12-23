---
title: "Ivanti Breach Attackers Created Their Own App Secrets in Microsoft Tenants"
date: 2026-12-23 08:06:55 +0000
categories: [Daily Signal]
tags: [iam, azure, microsoft, supply-chain]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
---

Microsoft says attackers used credentials stolen from Ivanti's cloud service desk to access customers' Microsoft environments.
Once inside, they created their own secrets for other applications and signed in with them.
Replacing the stolen Ivanti credentials alone can therefore leave the attackers a way back in.
Affected tenants should audit client secrets across all app registrations, not just Ivanti-related ones, and remove any they did not create.
