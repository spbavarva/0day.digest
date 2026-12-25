---
title: "Three wolfSSL Client Certificate Authentication Bypasses Patched Without CVEs"
date: 2026-12-25 09:15:38 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html
---

Researcher Abhinav Agarwal disclosed three ways to bypass client certificate authentication in the wolfSSL TLS library.
In one case, an nginx server rejected a client certificate, then accepted the same client's next request.
The failed first attempt had changed which certificate authorities the server trusted.
All three are patched, but there are no CVEs to track, so CVE-based scanners may not flag affected builds.
If you rely on wolfSSL for mutual TLS, including on embedded devices, confirm your build includes the fixes.
