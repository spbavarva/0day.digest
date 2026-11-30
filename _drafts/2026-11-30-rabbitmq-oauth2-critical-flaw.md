---
title: "Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials"
date: 2026-11-30 12:23:02 +0000
categories: [Daily Signal]
tags: [vulnerability, cve, privilege-escalation]
severity: critical
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html
---

A critical vulnerability tracked as GHSA-cfvg-5q96-8mhm allows anyone who
can reach a RabbitMQ management port to mint privileged access tokens
without credentials, on deployments using the management plugin's OAuth2
login.

RabbitMQ maintainers disclosed the flaw and shipped fixed releases 4.4.1
and 4.3.8, available since November 16. Operators using OAuth2-based
management plugin login should patch immediately and verify management
ports are not unnecessarily exposed.
