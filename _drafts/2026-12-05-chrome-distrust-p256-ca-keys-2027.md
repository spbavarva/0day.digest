---
title: "Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027"
date: 2026-12-05 11:17:01 +0000
categories: [Daily Signal]
tags: [appsec, pki]
severity: medium
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
---

Google Chrome will stop trusting website certificate chains that rely on a
certificate authority key using ECDSA P-256 — one of the most common CA
key types on the web — starting March 15, 2027. Visitors to affected sites
will see a full-page warning instead of the page loading. The trigger is
the CA's key in the chain, not the site's own key type. Certificate
authorities and organizations managing their own PKI should confirm
whether any CA in their trust chain uses P-256 and plan migration well
ahead of the deadline.
