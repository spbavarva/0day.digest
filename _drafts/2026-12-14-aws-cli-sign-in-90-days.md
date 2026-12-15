---
title: "AWS Extends Sign-In Duration Up to 90 Days for CLI, SDK, and MCP"
date: 2026-12-14 20:05:50 +0000
categories: [Daily Signal]
tags: [aws, iam, cloud-security]
severity: informational
must_know: false
sources:
  - name: AWS Security Blog
    url: https://aws.amazon.com/blogs/security/extend-aws-sign-in-duration-up-to-90-days-for-aws-cli-sdk-and-mcp/
---

Users can now stay signed in to the AWS CLI via `aws login`, or to OAuth-enabled apps such as the AWS MCP server, for up to 90 days.
Administrators can also control how long their users stay signed in.
Longer sessions raise token-theft impact, so review the configured duration.
