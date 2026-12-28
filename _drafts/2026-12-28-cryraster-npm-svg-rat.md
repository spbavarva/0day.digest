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

SafeDep detailed CryRaster, a campaign using three harmless-looking npm packages
to deliver the CryBound remote access trojan to Windows.

A 64 MB Windows installer is hidden in a package's SVG logo. The kit is split
across the three packages so that no single one detonates the attack.

The packages have been removed from npm. Check dependency trees against the
names in the report, and do not rely on per-package scanning alone.
