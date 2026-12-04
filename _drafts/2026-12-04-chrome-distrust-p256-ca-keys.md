---
title: "Google Chrome to Distrust ECDSA P-256 CA Keys Starting March 2027"
date: 2026-12-04 09:56:39 +0000
categories: [Daily Signal]
tags: [post-quantum-cryptography]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
---

Google announced that Chrome will stop trusting certificate chains that
rely on a certificate authority key using ECDSA P-256, one of the most
common CA key types on the web, starting March 15, 2027. Visitors to
affected sites will see a full-page warning instead of the page. The
trigger is the CA's key in the chain, not the leaf certificate's key,
meaning site operators need to confirm their issuing CA's key type. The
move is part of Google's broader push toward post-quantum cryptography
readiness.
