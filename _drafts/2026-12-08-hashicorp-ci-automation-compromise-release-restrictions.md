---
title: "HashiCorp Restricts Software Releases After CI Automation Account Compromise"
date: 2026-12-08 13:29:32 +0000
categories: [Daily Signal]
tags: [supply-chain, data-breach, devsecops]
severity: critical
must_know: true
sources:
  - name: SecurityWeek
    url: https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html
---

HashiCorp has restricted new software releases and is urging users to
pause automated upgrades of Terraform, Vault, and other products after
attackers abused two of its own bot accounts to run credential-stealing
code inside its repositories. Stolen credentials reportedly could have
been used to sign and ship releases, raising supply chain integrity
concerns for downstream users. HashiCorp says it has not yet identified
evidence that malicious releases were shipped, but recommends rotating
secrets and avoiding automated upgrades until the investigation concludes.
