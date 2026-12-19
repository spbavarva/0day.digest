# Digest — 2026-12-19 PM

- Window: last 14h
- Raw items considered: 9
- Relevant: 6
- Skippable: 3

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP — `2026-12-19-linux-kernel-tcp-flaw-no-multipath.md`
- [x] **[HIGH]** Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers — `2026-12-19-acronis-backup-plugin-cpanel-kev.md`
- [x] **[MEDIUM]** Russian Jailed in US for Role in ICS Hacking Spree — `2026-12-19-russian-jailed-ics-hacking-sector16.md`
- [x] **[MEDIUM]** Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA — `2026-12-19-fake-meta-muse-apps-app-store.md`
- [x] **[MEDIUM]** AWS Guidance on Detecting ARTEX AI Agent Activity in AWS Environments — `2026-12-19-aws-detect-artex-ai-agent-activity.md`
- [x] **[INFORMATIONAL]** NSPM-19 Directs Federal Agencies to Shrink Exposure and Use AI for Vulnerability Discovery — `2026-12-19-nspm-19-vulnerability-management-aws.md`

## Relevant (details)

### 1. Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `privilege-escalation`
- **Slug:** `linux-kernel-tcp-flaw-no-multipath`
- **Must-know:** no
- **Summary:** Google Project Zero's Jann Horn showed a critical Linux kernel TCP flaw can be triggered over a single ordinary TCP connection in a lab test. Disabling Multipath TCP is not a mitigation; a fix has been available since October.

### 2. Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `zero-day`
- **Slug:** `acronis-backup-plugin-cpanel-kev`
- **Must-know:** no
- **Summary:** CISA added two high-severity flaws in the Acronis Backup plugin for cPanel/WHM to KEV after reports of active exploitation. Linux hosting servers running the plugin are affected.

### 3. Russian Jailed in US for Role in ICS Hacking Spree
- **Source:** SecurityWeek — https://www.securityweek.com/russian-jailed-in-us-for-role-in-ics-hacking-spree/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`
- **Slug:** `russian-jailed-ics-hacking-sector16`
- **Must-know:** no
- **Summary:** Artem Revenskii was jailed in the US for working with Sector16, a Russian government-sponsored group, on operations against ICS and SCADA systems.

### 4. Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA
- **Source:** The Hacker News — https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `phishing`, `malware`, `meta`
- **Slug:** `fake-meta-muse-apps-app-store`
- **Must-know:** no
- **Summary:** Five fake Meta Muse apps on the App Store reportedly hijack Facebook accounts even with 2FA. Meta is also adding an optional Interests feature to Muse.

### 5. How to detect and defend against ARTEX AI agent activity in your AWS environment
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/how-to-detect-and-defend-against-artex-ai-agent-activity-in-your-aws-environment/
- **Section:** Cloud Security & Infrastructure
- **Severity:** medium
- **Tags:** `aws`, `llm`, `cloud-security`, `devsecops`
- **Slug:** `aws-detect-artex-ai-agent-activity`
- **Must-know:** no
- **Summary:** AWS describes orchestrated AI-agent intrusions where a planner agent directs worker agents running offensive tools. The post offers detection and defense guidance for AWS environments.

### 6. Managing vulnerabilities across the software lifecycle on AWS
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/managing-vulnerabilities-across-the-software-lifecycle-on-aws/
- **Section:** Cloud Security & Infrastructure
- **Severity:** informational
- **Tags:** `vulnerability`, `aws`, `appsec`, `devsecops`
- **Slug:** `nspm-19-vulnerability-management-aws`
- **Must-know:** no
- **Summary:** NSPM-19 (Dec 11, 2026) directs federal civilian agencies to inventory internet-facing systems, remove unneeded exposure, and use AI tools to find and rank vulnerabilities. AWS covers lifecycle vulnerability management in this context.

## Skippable

- **a16z star Martin Casado on why we shouldn't fear an AI security apocalypse** — TechCrunch AI. Opinion/interview without news value.
- **ChatGPT's Skydive voice control is now on Windows** — The Verge AI. Product feature rollout, no security angle.
- **Code behind the air gap, ship at cloud speed: High-side DevX with Google Antigravity on Google Distributed Cloud** — Google Cloud Security. Vendor marketing for a developer product; no summary and no security news.
