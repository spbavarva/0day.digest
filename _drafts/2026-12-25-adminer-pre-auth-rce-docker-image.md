---
title: "Adminer Fixes Critical Pre-Auth RCE, but Official Docker Image Still Ships Vulnerable Version"
date: 2026-12-25 15:53:47 +0000
categories: [Daily Signal]
tags: [rce, vulnerability, appsec, container-security]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
---

Adminer 6.3.4 fixes a critical flaw that let an unauthenticated visitor run
code on the web server via the login page. The maintainer rates it 9.8 out of 10.

The attack goes through the database management tool's PostgreSQL connection
code. According to the advisory, the official Docker image is affected as it
ships.

Upgrade to 6.3.4, verify the version running inside any container deployments,
and keep Adminer off the public internet.
