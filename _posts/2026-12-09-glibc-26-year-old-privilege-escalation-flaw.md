---
title: "26-Year-Old glibc Flaw Lets Local Attackers Escalate Privileges on Ubuntu, Debian"
date: 2026-12-09 14:54:01 +0000
categories: [Daily Signal]
tags: [cve, privilege-escalation, vulnerability]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html
---

Glibc maintainers disclosed a flaw that has existed in the GNU C Library
since November 2000, letting a local attacker escalate privileges through
setuid programs. Tracked as CVE-2026-136270 (CVSS 7.8), it affects glibc
versions shipped with major Linux distributions; fixed packages are already
available for Ubuntu and Debian. Administrators of affected systems should
apply distro patches for CVE-2026-136270.
