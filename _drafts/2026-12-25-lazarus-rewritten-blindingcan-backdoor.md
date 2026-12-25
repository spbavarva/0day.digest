---
title: "Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords"
date: 2026-12-25 10:01:01 +0000
categories: [Daily Signal]
tags: [malware, apt, credential-theft]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
---

Researchers identified a new generation of the BLINDINGCAN backdoor used by the
North Korea-linked Lazarus Group (Hidden Cobra) against a machine in Japan in
November 2026.

It keeps the command set and response formats of earlier builds, but the code
is rewritten from scratch and now uses X25519 key agreement, ChaCha20
encryption, and LZMA. It was deployed with tools to decrypt Chrome and Edge
passwords. Older detections may not match the new build.
