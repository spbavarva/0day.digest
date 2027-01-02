---
title: "AlmaLinux Bug Tracker Breached via Suspected MantisBT Zero-Day"
date: 2027-01-02 12:00:38 +0000
categories: [Daily Signal]
tags: [zero-day, vulnerability, appsec, data-breach]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2027/01/hackers-breach-almalinux-bug-tracker.html
---

Attackers compromised AlmaLinux's public bug tracker by exploiting a flaw in
MantisBT, the software it runs on. The flaw is suspected to be a zero-day.

AlmaLinux reset the passwords of every account that has ever signed in to the
tracker. Those users must set a new password before signing in to their central
AlmaLinux account again.

MantisBT operators should review their instances for compromise and watch for a
fix. Anyone who reused the old password elsewhere should change it.
