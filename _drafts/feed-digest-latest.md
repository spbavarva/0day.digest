# Digest — 2026-12-18 PM

- Window: last 14h
- Raw items considered: 33
- Relevant: 18
- Skippable: 15

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider Key Theft — `2026-12-18-litellm-proxy-admin-takeover-api-key-theft.md`
- [x] **[HIGH]** Critical PingAM Flaw Exploited in Attacks, Added to CISA KEV — `2026-12-18-pingam-vulnerability-exploited-cisa-kev.md`
- [x] **[MEDIUM]** Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors — `2026-12-18-iranian-fake-news-sites-backdoors.md`
- [x] **[HIGH]** Barracuda ESG Zero-Day Exploited for Root Access, Third Exploited Flaw Since November — `2026-12-18-barracuda-esg-zero-day-exploited.md`
- [x] **[HIGH]** Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 10.0 Flaws — `2026-12-18-apache-traffic-server-39-vulnerabilities.md`
- [x] **[HIGH]** Second Anthropic-Found Drupal Flaw Exploited in Attacks — `2026-12-18-second-anthropic-found-drupal-flaw-exploited.md`
- [x] **[HIGH]** Deloitte Breach Exposed Payroll Data of Nearly 390,000 Employees — `2026-12-18-deloitte-breach-390000-employees.md`
- [x] **[HIGH]** SonicWall Patches Critical SMA 1000 Auth Bypass After Suspected Exploitation — `2026-12-18-sonicwall-sma1000-auth-bypass-targeted.md`
- [x] **[HIGH]** 1Password Breach Began With Fake Job Interview, Led to Customer Account Data Theft — `2026-12-18-1password-breach-fake-job-interview.md`
- [x] **[MEDIUM]** New Rekoobe Linux Backdoor Variant Seen in the Wild — `2026-12-18-new-rekoobe-linux-backdoor-variant.md`
- [x] **[MEDIUM]** Attackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks — `2026-12-18-acronis-cpanel-privilege-escalation-exploited.md`
- [x] **[HIGH]** Critical ServiceNow AI Platform Sandbox Escape Exploited, Allows Unauthenticated Code Execution — `2026-12-18-servicenow-ai-platform-sandbox-escape-rce.md`
- [x] **[HIGH]** Critical VMware Flaws Could Enable VM Escape and Code Execution on Hosts — `2026-12-18-vmware-critical-vm-escape-flaws.md`
- [x] **[HIGH]** Britain's Christmas Cyber Breach Wave: 22 Brands Hit in 10 Days — `2026-12-18-britain-christmas-breach-wave-22-brands.md`
- [x] **[MEDIUM]** Crypto Thefts Top Record $10 Billion in 2026, North Korea Behind Most Losses — `2026-12-18-crypto-thefts-record-10-billion-north-korea.md`
- [x] **[INFORMATIONAL]** Russian Hacker Jailed for Attacks on U.S. and European Energy Facilities — `2026-12-18-russian-hacker-revenskii-sentenced.md`
- [x] **[INFORMATIONAL]** Microsoft Security Scan Triggered Major Azure Outage — `2026-12-18-microsoft-security-scan-azure-outage.md`
- [x] **[INFORMATIONAL]** Thinking Machines Launches Real-Time AI Model in Limited Preview — `2026-12-18-thinking-machines-real-time-model-preview.md`

## Relevant (details)

### 1. LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider Key Theft
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
- **Severity:** high
- **Tags:** `llm`, `vulnerability`, `appsec`, `cve`
- **Summary:** Five advisories show a caller with any valid key can take admin control of the LiteLLM gateway. The attacker can then read stored AI provider keys and the master key.

### 2. Critical PingAM Flaw Exploited in Attacks, Added to CISA KEV
- **Source:** SecurityWeek — https://www.securityweek.com/critical-ping-identity-vulnerability-exploited-in-attacks/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `iam`, `zero-day`
- **Summary:** An improper validation flaw (CVE-2026-133146, CVSS 9.5) in default self-hosted PingAM is being exploited. CISA added it to KEV.

### 3. Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors
- **Source:** The Hacker News — https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html
- **Severity:** medium
- **Tags:** `malware`, `phishing`
- **Summary:** Iru links fake think-tank and news pages hosting macOS and Windows backdoors to a suspected Iranian campaign. Targets are think-tank fellows, former officials, and experts.

### 4. Barracuda ESG Zero-Day Exploited for Root Access, Third Exploited Flaw Since November
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/
- **Severity:** high
- **Tags:** `zero-day`, `vulnerability`, `cve`, `rce`
- **Summary:** Barracuda patched an exploited ESG command injection flaw (CVE-2026-151754). Attackers gained root, deleted logs, and planted persistent files.

### 5. Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 10.0 Flaws
- **Source:** The Hacker News — https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `appsec`
- **Summary:** Fixes in 9.2.17 and 10.2.2 address 39 flaws, including two that let attackers smuggle hidden requests past the proxy. Another bypasses IP-based access rules in some 10.2.x setups.

### 6. Second Anthropic-Found Drupal Flaw Exploited in Attacks
- **Source:** SecurityWeek — https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `anthropic`, `appsec`
- **Summary:** CVE-2026-154269 lets unauthenticated attackers read restricted data via Drupal's JSON:API module and is being exploited.

### 7. Deloitte Breach Exposed Payroll Data of Nearly 390,000 Employees
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/
- **Severity:** high
- **Tags:** `data-breach`
- **Summary:** Deloitte disclosed that attackers stole payroll data of nearly 390,000 employees in a September hack.

### 8. SonicWall Patches Critical SMA 1000 Auth Bypass After Suspected Exploitation
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `zero-day`
- **Summary:** CVE-2026-152654 (CVSS 9.8) is an authentication bypass in the SMA 1000 management API. SonicWall warned that attackers are targeting it.

### 9. 1Password Breach Began With Fake Job Interview, Led to Customer Account Data Theft
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`, `malware`
- **Summary:** Malware from a fake job interview on a developer's PC led to a stolen token and customer account record theft. No evidence encrypted vaults or their keys were accessed.

### 10. New Rekoobe Linux Backdoor Variant Seen in the Wild
- **Source:** Securelist (Kaspersky GReAT) — https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/
- **Severity:** medium
- **Tags:** `malware`
- **Summary:** A new Rekoobe variant based on Tiny SHell uses XOR and AES encryption and changes the SELinux context.

### 11. Attackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html
- **Severity:** medium
- **Tags:** `privilege-escalation`, `vulnerability`
- **Summary:** Two high-severity privilege escalation flaws in the Acronis Backup plugin for cPanel & WHM were used in limited, targeted attacks. A fixed build is 1.9.3.1039.

### 12. Critical ServiceNow AI Platform Sandbox Escape Exploited, Allows Unauthenticated Code Execution
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `rce`
- **Summary:** CVE-2026-138442 (CVSS 9.3) is a sandbox escape allowing unauthenticated code execution. ServiceNow shipped fixes for three flaws.

### 13. Critical VMware Flaws Could Enable VM Escape and Code Execution on Hosts
- **Source:** The Hacker News — https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `rce`
- **Summary:** Broadcom fixed 13 VMware flaws, three of them critical and enabling arbitrary code execution.

### 14. Britain's Christmas Cyber Breach Wave: 22 Brands Hit in 10 Days
- **Source:** The Record (Recorded Future) — https://therecord.media/british-brands-report-wave-of-christmas-breaches
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`
- **Summary:** At least 22 brands in Britain reported cyber incidents in 10 days, often via shared technology suppliers. Exposed data may include addresses and medical prescriptions.

### 15. Crypto Thefts Top Record $10 Billion in 2026, North Korea Behind Most Losses
- **Source:** The Record (Recorded Future) — https://therecord.media/crypto-thefts-hit-record-ten-billion
- **Severity:** medium
- **Tags:** `data-breach`
- **Summary:** Chainalysis says over $10 billion was stolen in 2026, a record. North Korean groups account for most of it.

### 16. Russian Hacker Jailed for Attacks on U.S. and European Energy Facilities
- **Source:** The Record (Recorded Future) — https://therecord.media/russian-hacker-artem-revenskii-sentenced
- **Severity:** informational
- **Tags:** `malware`
- **Summary:** A Russian national received 100 months in prison for attacks on energy infrastructure and hotels.

### 17. Microsoft Security Scan Triggered Major Azure Outage
- **Source:** SecurityWeek — https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/
- **Severity:** informational
- **Tags:** `azure`, `microsoft`, `cloud-security`
- **Summary:** An internal security scan exposed a dormant Host Agent bug that knocked Azure Storage servers offline in multiple regions.

### 18. Thinking Machines Launches Real-Time AI Model in Limited Preview
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/
- **Severity:** informational
- **Tags:** `ai-launch`, `model-release`, `llm`
- **Summary:** Thinking Machines released its real-time AI model in limited preview, about seven months after first showing it.

## Skippable

- **Anthropic wants scientists to test Claude's biology 'discoveries'** — The Verge AI. AI research/grants news with no security angle.
- **Palo Alto Networks Confirms Clutch Security Deal** — SecurityWeek. M&A announcement, not an incident or release.
- **How to Prove Your AI Guardrails Stop Real Attacks** — The Hacker News. Promotional/vendor-style content.
- **Quoting Hang Xu** — Simon Willison. Opinion quote on design tools.
- **llm-openai-via-codex 0.1a1** — Simon Willison. Minor plugin release.
- **Arabic ASR with NVIDIA Nemotron 3.5 Transcribe** — Hugging Face Blog. Speech-model tutorial, no security angle.
- **Meta's AI data center and Congress' permitting law** — The Verge AI. Energy/policy story with no security angle.
- **India's deep tech ambitions collide with its VCs' risk appetite** — TechCrunch AI. Funding-climate piece.
- **Quoting Gilad Edelman** — Simon Willison. Opinion quote.
- **Qwen4 harness adapters** — Hugging Face Blog. Thin feed content, technical how-to.
- **Barracuda: third exploited ESG vulnerability since November** — SecurityWeek. Duplicate, merged into the Barracuda post.
- **SonicWall warns of critical SMA1000 flaw targeted in attacks** — BleepingComputer. Duplicate, merged into the SonicWall post.
- **SonicWall Fixes SMA 1000 Flaw After Suspected Attacks** — SecurityWeek. Duplicate, merged into the SonicWall post.
- **CISA Flags 21 Flaws Under Active Attack** — The Hacker News. KEV roundup, merged into the PingAM post.
- **1Password Hack Began With a Fake Job Interview** — The Hacker News. Duplicate, merged into the 1Password post.
