---
title: "Scylla Cloud Attacker Got Back In With Credentials Deleted From Jenkins"
date: 2026-12-23 10:00:46 +0000
categories: [Daily Signal]
tags: [data-breach, iam, cloud-security, devsecops]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
---

The attacker who broke into Scylla Cloud last week got back in on Saturday, according to incident responder NebuSec.
They used stolen credentials that ScyllaDB had already deleted from its Jenkins build server.
The services that had issued those credentials still accepted them.
Lesson for incident response: removing a secret from storage does not revoke it. Revoke and rotate at the issuer.
