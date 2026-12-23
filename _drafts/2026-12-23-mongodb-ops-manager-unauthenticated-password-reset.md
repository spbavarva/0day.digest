---
title: "MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords"
date: 2026-12-23 16:09:00 +0000
categories: [Daily Signal]
tags: [cve, vulnerability, privilege-escalation, iam]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html
---

MongoDB disclosed CVE-2026-155101, a critical flaw in Ops Manager.
An attacker without a login can set the password of another local user account, including Global Owner, the console's most privileged account.
It affects installations that let new users register themselves, a setting MongoDB calls the default.
Patch, disable self-registration where possible, and audit privileged accounts for unexpected password changes.
