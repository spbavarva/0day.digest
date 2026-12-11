---
title: "Python orjson Has Unpatched Code Execution Flaws"
date: 2026-12-10 12:00:00 +0000
categories: [Daily Signal]
tags: [pypi, vulnerability, rce, supply-chain]
severity: high
must_know: false
sources:
  - name: Trail of Bits
    url: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
  - name: The Hacker News
    url: https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
---

Trail of Bits and OpenAI independently found unpatched flaws in orjson, a widely used Python JSON library. Both demonstrated code execution in testing.
They can allow arbitrary code execution when serializing untrusted data, and let attackers alter what an application reads when parsing untrusted JSON.
About 3,000 packages depend on orjson directly and 17,000 indirectly. No patched upstream release exists yet.
