---
title: "WebRTC Payment Card Skimmer Abuses jsDelivr and Lowe's CDNs"
date: 2026-12-17 12:57:41 +0000
categories: [Daily Signal]
tags: [malware, appsec]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html
---

Reflectiz disclosed a WebRTC-based skimmer found on eight sites, served from the genuine jsDelivr CDN and disguised as Vue, jQuery and Bootstrap.
The loader opens a WebRTC data channel on UDP port 40000 and runs received code with eval.
