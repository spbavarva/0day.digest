---
title: "Scylla Cloud Attacker Got Back In With Credentials Already Deleted From Jenkins"
date: 2026-12-23 10:00:46 +0000
categories: [Daily Signal]
tags: [data-breach, cloud-security, iam, devsecops]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
---

The attacker who breached the Scylla Cloud database service last week got back in on Saturday, according to incident response firm NebuSec.
They used stolen credentials that ScyllaDB had already deleted from its Jenkins build server.
The services that issued those credentials still accepted them.
Lesson for responders: deleting a secret from where it is stored does not revoke it. Revoke or rotate at the issuer.
