---
title: "Lean Web Editor Sandbox Flaw Let Sessions Read Each Other's IPC Messages"
date: 2026-12-22 12:00:00 +0000
categories: [Daily Signal]
tags: [vulnerability, appsec, container-security]
severity: medium
must_know: false
sources:
  - name: Trail of Bits
    url: https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/
---

Trail of Bits found a sandbox escape in Lean's web editor that let one user's session read messages created in another user's session.
The cause was a missing Bubblewrap flag that left the IPC message queue shared between sandboxes.
Lean fixed the bug last month by adding `--unshare-ipc` to the configuration.
If you run untrusted code on shared infrastructure, check that each sandbox gets its own IPC namespace.
