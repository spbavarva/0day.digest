---
title: "AWS KMS Adds ML-KEM Keys for Quantum-Resistant Encryption"
date: 2026-12-07 20:04:04 +0000
categories: [Daily Signal]
tags: [cloud-security, aws]
severity: informational
must_know: false
sources:
  - name: AWS Security Blog
    url: https://aws.amazon.com/blogs/security/using-ml-kem-keys-in-aws-kms-to-replace-rsa-encryption/
---

AWS KMS now supports Module-Lattice-Based Key-Encapsulation Mechanism
(ML-KEM) keys, giving customers a quantum-resistant alternative to RSA
for encrypting data keys and other secrets. The feature targets
applications that currently rely on RSA encryption within AWS KMS. AWS
positions this as a proactive step ahead of future quantum computing
threats to current public-key cryptography. Organizations with
long-lived encrypted data should evaluate migrating sensitive
RSA-protected secrets to ML-KEM where supported.
