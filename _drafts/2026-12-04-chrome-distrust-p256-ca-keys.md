---
title: "Chrome to Distrust P-256 CA Keys Starting March 2027 Amid Cryptography Concerns"
date: 2026-12-04 09:56:39 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
  - name: The Record (Recorded Future)
    url: https://therecord.media/cryptography-google-chrome-security
---

Google announced that Chrome will stop trusting certificate authority keys
that use ECDSA P-256, one of the most common CA key types on the web,
starting March 15, 2027. Sites with affected certificate chains will show
visitors a full-page warning instead of loading. The move comes amid
broader, unconfirmed rumors of a cryptographic "break" affecting widely
used algorithms, though Google has not disclosed a specific vulnerability.
The trigger is the CA's key in the chain, not every certificate that uses
P-256 elsewhere. Site operators relying on P-256 CA keys should plan
certificate chain migrations well ahead of the deadline.
