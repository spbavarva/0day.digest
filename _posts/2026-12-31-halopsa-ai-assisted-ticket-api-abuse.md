---
title: "AI-Assisted Operation Abused HaloPSA Ticket API Before Halo2Shell Disclosure"
date: 2026-12-31 01:14:13 +0000
categories: [Daily Signal]
tags: [vulnerability, llm, appsec]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html
---

An AI-assisted operation abused the anonymous ticket-creation function in
HaloPSA 24 days before details of Halo2Shell became public.

The activity involved Numa, an AI agent harness assessed to be used by a
Russian-speaking operator to break into websites. It was observed on December 3,
2026, between 6:59 and 7:31 p.m. UTC, using anonymous POST requests to the API.

HaloPSA operators should review logs from before the public disclosure, not only
after it, for unexpected anonymous ticket submissions.
