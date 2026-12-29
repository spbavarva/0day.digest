---
title: "Lantern VPN Still Signs Android Downloads With Key Exposed in Breach"
date: 2026-12-29 04:07:44 +0000
categories: [Daily Signal]
tags: [data-breach, supply-chain, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html
---

Lantern, a nonprofit censorship-circumvention VPN, had Android and Linux signing
keys exposed in a December breach. It kept signing the Android app on its own
download channel with the exposed key, and a test build released Sunday still
carries that signature, The Hacker News confirmed.

There is no public evidence that anyone has used the key to push a fake update.
Users of direct APK downloads should not treat that signature as proof of
authenticity.
