---
title: "Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts"
date: 2026-12-09 11:07:42 +0000
categories: [Daily Signal]
tags: [supply-chain, xss]
severity: critical
must_know: true
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html
---

Researchers disclosed a software supply chain attack targeting the
ExtendThemes ecosystem by poisoning the remote notification feeds associated
with eight WordPress plugins, rather than modifying the plugins' source code
on WordPress.org directly. The poisoned feeds run malicious JavaScript on
sites using the affected plugins and create rogue administrator accounts.
Because the attack bypasses WordPress.org's code review by targeting the
notification channel instead of the plugin package, sites running any of
the eight affected ExtendThemes plugins should check for unexpected admin
accounts and review outbound JavaScript loaded via plugin notification
feeds.
