---
title: "Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027"
date: 2026-12-05 11:17:01 +0000
categories: [Daily Signal]
tags: [appsec, cryptography]
severity: informational
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
---

Google plans to have Chrome stop trusting website certificate chains
anchored by a certificate authority key that uses ECDSA P-256, one of
the most common CA key types in use today. The change takes effect
March 15, 2027; after that date, visitors to affected sites will see a
full-page warning instead of the page loading. The trigger is the CA's
own key type in the chain, not the site's end-entity certificate. Site
operators should check whether their issuer's root or intermediate keys
use P-256 ECDSA and plan migration ahead of the deadline if so.
