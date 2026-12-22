---
title: "OpenWrt Patches 13-Year-Old Unauthenticated Root Flaw in Router Web Interface"
date: 2026-12-22 08:51:20 +0000
categories: [Daily Signal]
tags: [vulnerability, rce]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html
---

OpenWrt 25.12.7 fixes a critical flaw that lets anyone who can reach a router's web interface run commands as root without logging in.
The bug is in uhttpd, the web server enabled by default alongside the LuCI management interface.
The default firewall blocks access to the web server from the internet.
Upgrade to 25.12.7 and confirm the web interface is not exposed to untrusted networks.
