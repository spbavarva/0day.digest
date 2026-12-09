---
title: "HashiCorp Restricts Releases After Attackers Steal Signing-Capable Secrets"
date: 2026-12-08 13:29:32 +0000
categories: [Daily Signal]
tags: [supply-chain, data-breach]
severity: critical
must_know: true
sources:
  - name: SecurityWeek
    url: https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/
---

HashiCorp restricted its software release process after attackers abused
two compromised HashiCorp bot accounts to steal secrets, including
credentials capable of signing and shipping software releases. HashiCorp
maintains widely used infrastructure tools including Terraform, Vault, and
Consul, making compromised release-signing credentials a supply chain risk
for downstream users. The company has not disclosed whether any malicious
releases were actually signed or distributed using the stolen credentials.
Users of HashiCorp tooling should watch for official guidance on verifying
the integrity of recent releases.
