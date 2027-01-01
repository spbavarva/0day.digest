---
title: "Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets"
date: 2027-01-01 07:02:29 +0000
categories: [Daily Signal]
tags: [data-breach, iam, microsoft, vulnerability]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html
---

Foxit disclosed a coordinated cyberattack on its systems, including Foxit
Admin Console, following reports of mass malicious sign-ins to Foxit PDF SSO
applications.

Attackers exploited a cross-tenant authorization vulnerability in the Admin
Console and accessed certain customer integration settings and credentials.

Microsoft Entra users with Foxit integrations should revoke the associated app
secrets and review sign-in logs for those applications.
