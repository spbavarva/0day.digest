---
title: "Kaspersky Dissects the Verus-Ethereum Bridge Incident"
date: 2026-12-23 10:00:34 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec]
severity: medium
must_know: false
sources:
  - name: Securelist
    url: https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/
---

Kaspersky's GERT published a forensic look at the Verus-Ethereum cross-chain bridge incident.
It describes how valid notary signatures, different parsers and weak value checks led to millions in losses.
The takeaway for protocol developers: a valid signature is not enough. Validate values and ensure all components parse data the same way.
