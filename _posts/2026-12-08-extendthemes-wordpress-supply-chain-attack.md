---
title: "ExtendThemes Supply Chain Attack Creates Rogue WordPress Admins"
date: 2026-12-08 20:55:48 +0000
categories: [Daily Signal]
tags: [supply-chain, privilege-escalation, malware]
severity: high
must_know: false
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/
---

A supply chain attack poisoned the update/notification feeds of eight
WordPress plugins published by ExtendThemes, causing sites running the
plugins to execute malicious JavaScript. The injected code created rogue
administrator accounts on affected WordPress installs, giving attackers
persistent access. Site owners running any ExtendThemes plugin should
check for unexpected admin accounts and review recent plugin update
activity. The attack underscores the risk of trusting plugin-delivered
update channels without integrity verification.
