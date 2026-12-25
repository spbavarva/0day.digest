---
title: "Google Finds Backdoor in Debian's anacron Package, Also Shipped by Ubuntu"
date: 2026-12-25 05:46:28 +0000
categories: [Daily Signal]
tags: [supply-chain, malware, privilege-escalation]
severity: critical
must_know: true
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html
---

Google security researcher Charlie Schaezlein reported a backdoor in Debian's anacron package on the oss-security mailing list.
The modification can run a small, preselected payload with root privileges.
It was introduced in December 2025 and affects versions 2.3-46 through 2.3-53.
The package also ships with Ubuntu.
Check anacron versions on Debian and Ubuntu hosts and follow distribution advisories for remediation.
