---
title: "Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP"
date: 2026-12-19 07:23:54 +0000
categories: [Daily Signal]
tags: [vulnerability, privilege-escalation]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
---

A critical flaw in the Linux kernel's TCP code can be triggered over a single ordinary TCP connection, according to a lab test published by Google Project Zero researcher Jann Horn.

Disabling Multipath TCP therefore does not take a server out of the flaw's reach.

Horn ran the test on a modified kernel. A kernel fix has been available since October, so patch if you haven't.
