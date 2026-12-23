---
title: "Ivanti Attackers Created Their Own App Secrets in Microsoft Tenants"
date: 2026-12-23 08:06:55 +0000
categories: [Daily Signal]
tags: [iam, azure, microsoft, supply-chain]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
---

Microsoft says attackers who used credentials stolen from Ivanti's cloud service desk created their own secrets for other applications in customer tenants.
They then signed in with them; Microsoft matched key IDs from later sign-ins to those client secrets.
Replacing the stolen credentials alone can leave a way back in.
Affected customers should audit all app registrations and service principals for new secrets and remove unrecognized ones.
