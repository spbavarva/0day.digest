---
title: "Unpatched Zimbra Flaw Lets Attackers Retain Mailbox Access After Password Resets"
date: 2026-12-04 07:26:58 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html
---

Rapid7 disclosed a technique that lets an attacker who has already
compromised a Zimbra Collaboration Suite mailbox quietly retain access
even after the owner resets their password. It's one of nine
vulnerabilities detailed in Rapid7's report, five of which have no
public fix as of disclosure. Zimbra released version 10.1.22 the same
day the report came out, though it's unclear whether that release
addresses all nine issues. Organizations running self-hosted Zimbra
should review the Rapid7 advisory to determine which fixes apply to
their deployment.
