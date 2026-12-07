---
title: "HashiCorp GitHub Breach Exposes Keys Used to Publish Software"
date: 2026-12-07 18:25:28 +0000
categories: [Daily Signal]
tags: [supply-chain, github, privilege-escalation, data-breach]
severity: critical
must_know: true
sources:
  - name: BleepingComputer
    url: https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/
---

Hackers compromised two HashiCorp bot accounts and used them to run
credential-stealing workflows across 12 repositories, including Vault and
major Terraform providers. The attackers likely obtained release-signing
credentials, raising concerns about the integrity of future HashiCorp
software releases. HashiCorp has not yet disclosed the full scope of
exposed keys or its remediation timeline. Organizations consuming Vault
or Terraform provider releases should watch for official guidance on key
rotation and verify release signatures on new builds.
