---
title: "Google Brings Post-Quantum TLS to Android 12 and Newer"
date: 2026-12-31 08:34:19 +0000
categories: [Daily Signal]
tags: [google, appsec]
severity: informational
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html
---

Google is upgrading Android's network stack to resist future quantum computers.
It is rolling out hybrid post-quantum key exchange X25519MLKEM768, pairing
classical X25519 with NIST's ML-KEM-768, as the preferred TLS 1.3 key exchange
on supported Android 12 and higher devices.

App and server teams should confirm their TLS endpoints and middleboxes handle
the larger hybrid handshake.
