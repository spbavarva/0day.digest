---
title: "GitLab Patches Critical ExifTool Flaw Enabling Code Execution via Crafted Images"
date: 2026-12-16 11:24:34 +0000
categories: [Daily Signal]
tags: [vulnerability, cve, rce, devsecops]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html
---

GitLab released CE and EE updates for CVE-2026-151084 in Image::ExifTool.
The flaw affects ExifTool for Perl versions 13.20 up to before 13.68 and could allow arbitrary Perl code execution.
Self-managed GitLab instances should update.
