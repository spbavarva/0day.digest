---
title: "Google Finds New Way to Trigger Critical Linux Kernel TCP Flaw Without Multipath TCP"
date: 2026-12-19 07:23:54 +0000
categories: [Daily Signal]
tags: [vulnerability, cve, google]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
---

Google Project Zero researcher Jann Horn published a lab test showing a critical flaw in the Linux kernel's TCP code can be triggered over a single ordinary TCP connection.

Servers are therefore not safe from the flaw just because Multipath TCP is switched off.

A kernel fix has been available since October. The test ran on a modified kernel. Patch affected systems rather than relying on disabling MPTCP.
