---
title: "Emperador Ransomware Deploys Microsoft-Signed 'SystemKiller' Tool to Disable Security Software"
date: 2026-12-09 11:00:00 +0000
categories: [Daily Signal]
tags: [ransomware, malware]
severity: high
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/
---

Ransomware group Emperador is using a new tool called SystemKiller to
disable security products before encrypting victim files. Notably,
SystemKiller carries a valid Microsoft signature, letting it disable
security software from roughly 30 vendors while passing code-signing
checks. Abuse of trusted code signing to bypass endpoint defenses is a
significant evasion technique. Defenders should add SystemKiller indicators
to detection rules and review code-signing-based allowlisting policies that
might otherwise trust it.
