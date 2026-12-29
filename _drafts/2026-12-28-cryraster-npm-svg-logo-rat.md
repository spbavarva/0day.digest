---
title: "CryRaster Hides Windows RAT Installer in npm Package's SVG Logo"
date: 2026-12-28 16:04:50 +0000
categories: [Daily Signal]
tags: [supply-chain, npm, malware]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html
---

SafeDep disclosed CryRaster, a campaign that used three harmless-looking npm
packages to deliver the CryBound remote access trojan to Windows.
A 64 MB Windows installer was hidden in an SVG logo.
The malware kit was split across the packages so no single one detonates the
attack. The packages have been removed from npm.
Review dependencies across packages, not only one at a time, and inspect
unusually large asset files.
