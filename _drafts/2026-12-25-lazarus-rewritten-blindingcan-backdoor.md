---
title: "Lazarus Deploys Rewritten BLINDINGCAN Backdoor With Browser Password Decryption Tools"
date: 2026-12-25 10:01:01 +0000
categories: [Daily Signal]
tags: [malware, north-korea]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
---

Researchers identified a new generation of the BLINDINGCAN backdoor used by North Korea-linked Lazarus Group.
It was used against a machine in Japan in November 2026.
The code is rewritten from scratch but keeps the command set and response formats of earlier builds.
It now uses X25519 key agreement and ChaCha20 encryption, and came with tools to decrypt Chrome and Edge passwords.
Detections built on older BLINDINGCAN code or encryption may need updating.
