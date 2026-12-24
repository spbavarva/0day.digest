---
title: "Critical MongoDB Ops Manager Flaw Enables Admin Password Resets"
date: 2026-12-24 09:49:51 +0000
categories: [Daily Signal]
tags: [vulnerability, privilege-escalation, iam]
severity: high
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/
---

MongoDB has warned of a critical vulnerability in Ops Manager that could let
attackers reset the Global Owner account password and gain full admin
privileges.

Ops Manager administrators should apply MongoDB's fix, keep the management
interface off untrusted networks, and review Global Owner account activity.
