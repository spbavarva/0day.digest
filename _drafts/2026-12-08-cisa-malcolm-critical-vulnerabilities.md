---
title: "CISA's Own Malcolm Network Traffic Analysis Tool Carries Multiple Critical Vulnerabilities"
date: 2026-12-08 12:00:00 +0000
categories: [Daily Signal]
tags: [cve, vulnerability]
severity: high
must_know: false
sources:
  - name: CISA Alerts
    url: https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-02
---

Malcolm, the open-source network traffic analysis tool published by CISA,
contains seven vulnerabilities (CVE-2026-117672 and nine others) affecting
versions up to v26.10.0, with a top CVSS score of 9.3. Successful
exploitation could let an attacker read and write data, bypass login
requirements, inject fabricated indicators, leak exception details, or
execute scripts. The advisory lists generation of error messages containing
sensitive information among the underlying weaknesses. Organizations
running Malcolm should check CISA's advisory for patched versions.
