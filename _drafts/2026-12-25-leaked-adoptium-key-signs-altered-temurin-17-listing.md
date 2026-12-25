---
title: "Leaked Adoptium Key Used to Sign Altered Temurin 17 Marketplace Listing"
date: 2026-12-25 06:09:38 +0000
categories: [Daily Signal]
tags: [supply-chain, java]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html
---

An Eclipse Adoptium bot account pointed the marketplace download link for a Linux build of Temurin 17 to an outside web host.
The altered listing was live for just over four minutes on December 24.
Researchers found it carried fresh signatures that verify against the project's marketplace signing key.
A valid signature on this listing is therefore not proof of a legitimate download.
Teams that pull Temurin through the marketplace should check where recent Linux downloads came from.
