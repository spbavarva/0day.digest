---
title: "QEMU VM Escape Flaw Forces Hosting Customers to Power-Cycle Servers"
date: 2026-12-29 16:07:53 +0000
categories: [Daily Signal]
tags: [vulnerability, privilege-escalation, cloud-security]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html
---

A high-severity flaw in QEMU can let an attacker with admin rights inside a
virtual machine run code on the host.

German hosting provider netcup says customers must switch their virtual servers
off and back on to apply the fix. Rebooting from inside the server does not
count.

If you operate QEMU hosts, patch and fully restart guest VM processes.
