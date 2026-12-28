---
title: "Nine AdalFlow Releases on PyPI Backdoored With Credential Stealer"
date: 2026-12-28 16:09:24 +0000
categories: [Daily Signal]
tags: [supply-chain, pypi, malware, llm]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html
---

Unknown attackers pushed nine malicious versions of the Python library adalflow
to PyPI within two hours on December 24, according to StepSecurity.

Versions 1.1.5 through 1.1.13 run a credential stealer targeting AI API keys,
cloud credentials and SSH material. The report says the stealer can survive
uninstallation.

Check lockfiles, build logs and environments for those versions. Treat affected
hosts as compromised and rotate credentials; removing the package is not enough.
