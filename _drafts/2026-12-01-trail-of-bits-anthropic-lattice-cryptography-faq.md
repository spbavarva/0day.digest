---
title: "Trail of Bits: Anthropic's Lattice Cryptography Result Does Not Break ML-KEM or ML-DSA"
date: 2026-12-01 18:30:00 +0000
categories: [Daily Signal]
tags: [anthropic, vulnerability, llm]
severity: informational
must_know: false
sources:
  - name: Trail of Bits
    url: https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/
---

Trail of Bits published a technical FAQ clarifying that Anthropic's
recently announced quantum algorithms for module lattice problems do not
break lattice-based cryptography in practice. The algorithms can more
efficiently solve certain abstract lattice problems underlying standards
like ML-KEM, ML-DSA, and FN-DSA, but no practical attack currently exists
against deployed post-quantum systems. Trail of Bits recommends no
immediate action for organizations deploying these standards, while noting
cryptographers will need to study the theoretical results further. The FAQ
follows days of online speculation that an Anthropic model had broken
RSA-2048 encryption, which Trail of Bits and other cryptographers have
refuted.
