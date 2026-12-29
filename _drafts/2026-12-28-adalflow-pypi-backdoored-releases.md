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

Unknown attackers published nine malicious versions of the Python library
adalflow (1.1.5 to 1.1.13) within two hours on December 24, according to
StepSecurity.
The releases run a credential stealer targeting AI API keys, cloud
credentials, SSH material, and more. The malware can survive uninstallation.
Check lockfiles and build logs for these versions. On affected hosts, do not
rely on uninstalling the package: rebuild and rotate credentials.
