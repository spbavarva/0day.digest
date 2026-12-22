---
title: "PyMilvus 3.0.6 on PyPI Shipped With a Credential Stealer"
date: 2026-12-22 14:53:38 +0000
categories: [Daily Signal]
tags: [supply-chain, pypi, malware, cloud-security]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
---

Version 3.0.6 of PyMilvus, the official Python SDK for the Milvus vector database, shipped with a credential stealer.
The malicious release went out through the project's own release pipeline, according to multiple security vendors.
The attack targets cloud and AI developer credentials, and the stealer is reported to be buggy.
Check lockfiles, images and CI logs for pymilvus 3.0.6.
If you installed it, move off that version and rotate credentials reachable from the affected hosts.
