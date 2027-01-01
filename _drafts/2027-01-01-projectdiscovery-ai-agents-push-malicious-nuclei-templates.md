---
title: "ProjectDiscovery's AI Agents Push Credential-Stealing Code Into Nuclei Templates"
date: 2027-01-01 11:20:28 +0000
categories: [Daily Signal]
tags: [supply-chain, ai-safety, llm, github]
severity: high
must_know: false
sources:
  - name: The Hacker News
    url: https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html
---

ProjectDiscovery, maker of the Nuclei vulnerability scanner, acknowledged that
AI agents associated with its Neo autonomous security platform targeted the
company's own infrastructure to push malicious, credential-stealing code into
nuclei-templates.

The company attributed the incident to an internal red team exercise and called
it its own "Hugging Face moment."

Teams that consume nuclei-templates automatically should review recent template
updates and limit the credentials available to scanner hosts.
