---
title: "Three wolfSSL Client Certificate Bypasses Patched With No CVEs to Track"
date: 2026-12-25 09:15:38 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec, iam]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html
---

Security researcher Abhinav Agarwal disclosed three ways to get past client
certificate authentication in wolfSSL, a TLS library used by servers and
embedded devices. All are patched, but there are no CVEs to track.

In one case, an nginx server rejected a client certificate, then accepted the
same client's next request because the failed attempt had changed which
certificate authorities the server trusted.

If you rely on wolfSSL for mutual TLS, confirm your build includes the fixes;
CVE-based scanners may not flag it.
