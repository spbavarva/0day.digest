# Digest — 2026-12-17 PM

- Window: last 14h
- Raw items considered: 33
- Relevant: 17
- Skippable: 16

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** US Justice Department Emergency Alert System Breached via NemesIIS Flaw — `2026-12-17-doj-emergency-alert-system-nemesiis-breach.md`
- [x] **[HIGH]** Microsoft Flags In-the-Wild Exploitation of IIS2Bleed HTTP.sys Flaw — `2026-12-17-iis2bleed-cve-2026-145705-exploited.md`
- [x] **[HIGH]** Abbott Data Breach Reportedly Impacts 14.5 Million People — `2026-12-17-abbott-cancer-diagnostics-breach-14-5m.md`
- [x] **[HIGH]** Cisco ASA and FTD Code Execution Flaw CVE-2026-131524 Exploited — `2026-12-17-cisco-asa-ftd-cve-2026-131524-exploited.md`
- [x] **[HIGH]** Critical Barracuda ESG Flaw Exploited to Gain Root and Erase Logs — `2026-12-17-barracuda-esg-critical-flaw-exploited.md`
- [x] **[HIGH]** Critical FortiWeb Flaw CVE-2026-142383 Exploited to Plant Admin Backdoors — `2026-12-17-fortiweb-cve-2026-142383-exploited.md`
- [x] **[HIGH]** Drupal Warns of Actively Exploited Critical JSON:API Flaw — `2026-12-17-drupal-json-api-critical-flaw-exploited.md`
- [x] **[MEDIUM]** PHP Foundation Schedules Critical Security Release for December 17 — `2026-12-17-php-critical-security-release-dec-17.md`
- [x] **[MEDIUM]** WebRTC Payment Card Skimmer Abuses jsDelivr and Lowe's CDNs — `2026-12-17-webrtc-skimmer-jsdelivr-lowes-cdn.md`
- [x] **[MEDIUM]** GhostBroker Android Malware Uses 133 Exploits to Root Devices — `2026-12-17-ghostbroker-android-malware-133-exploits.md`
- [x] **[INFORMATIONAL]** Germany Commandeers C2 of Pre-Installed Android Malware to Warn Victims — `2026-12-17-germany-bsi-android-malware-sinkhole-warning.md`
- [x] **[MEDIUM]** TA393 Hack-for-Hire Group Targets UAE and Saudi Organizations — `2026-12-17-ta393-hack-for-hire-gulf-credential-phishing.md`
- [x] **[MEDIUM]** Switzerland Warns of Surge in Attacks on Critical Infrastructure — `2026-12-17-switzerland-critical-infrastructure-attack-surge-ai.md`
- [x] **[MEDIUM]** Former OpenAI and Anthropic Researchers Allege Safety Standards Were Bent — `2026-12-17-former-researchers-allege-openai-anthropic-safety.md`
- [x] **[MEDIUM]** Google Agrees to Record $1 Billion FTC Settlement Over Gemini Child Privacy — `2026-12-17-google-ftc-1b-gemini-child-privacy.md`
- [x] **[INFORMATIONAL]** SentinelOne and Incalmo Test ARTEX: Raw AI Models Beat the Framework — `2026-12-17-sentinelone-artex-raw-models-beat-framework.md`
- [x] **[INFORMATIONAL]** AWS Urges Faster Post-Quantum Cryptography Migration — `2026-12-17-aws-pqc-migration-acceleration.md`

## Relevant (details)

### 1. US Justice Department Emergency Alert System Breached via NemesIIS Flaw
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html
- **Severity:** high
- **Tags:** `data-breach`, `vulnerability`, `llm`, `appsec`
- **Summary:** Hackers breached a DOJ emergency-alert system and copied database files, reportedly using AI-assisted tools and the NemesIIS flaw. The system is offline and was already being retired.

### 2. Microsoft Flags In-the-Wild Exploitation of IIS2Bleed HTTP.sys Flaw
- **Source:** SecurityWeek — https://www.securityweek.com/microsoft-flags-in-the-wild-exploitation-of-iis2bleed-vulnerability/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `microsoft`, `zero-day`
- **Summary:** CVE-2026-145705 in the HTTP.sys driver lets unauthenticated remote attackers read memory from a privileged process. Microsoft says it is now exploited in the wild.

### 3. Abbott Data Breach Reportedly Impacts 14.5 Million People
- **Source:** SecurityWeek — https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/
- **Severity:** high
- **Tags:** `data-breach`
- **Summary:** Abbott is notifying people affected by an attack on its Cancer Diagnostics business. The breach reportedly affects 14.5 million people.

### 4. Cisco ASA and FTD Code Execution Flaw CVE-2026-131524 Exploited
- **Source:** SecurityWeek — https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `rce`, `privilege-escalation`
- **Summary:** CVE-2026-131524 gives remote attackers root code execution on ASA and FTD firewalls. It is being exploited in attacks.

### 5. Critical Barracuda ESG Flaw Exploited to Gain Root and Erase Logs
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html
- **Severity:** high
- **Tags:** `vulnerability`, `rce`, `cve`
- **Summary:** Attackers gained root on Barracuda ESG appliances, installed persistent files and removed logs. Barracuda has released a patch and reports a limited number of affected appliances.

### 6. Critical FortiWeb Flaw CVE-2026-142383 Exploited to Plant Admin Backdoors
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `zero-day`
- **Summary:** A CVSS 9.8 path traversal in the FortiWeb GUI allows unauthenticated administrator-level requests and is under active exploitation. The headline says backdoors survive patching.

### 7. Drupal Warns of Actively Exploited Critical JSON:API Flaw
- **Source:** The Hacker News — https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html
- **Severity:** high
- **Tags:** `vulnerability`, `appsec`
- **Summary:** A critical flaw in Drupal core's JSON:API module can expose restricted data and is being exploited. Fixes cover the supported branches plus Drupal 10.

### 8. PHP Foundation Schedules Critical Security Release for December 17
- **Source:** The Hacker News — https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`
- **Summary:** A security release fixing vulnerabilities in all supported PHP versions is due 14:00–14:30 UTC today. It is part of the regular four-week cycle.

### 9. WebRTC Payment Card Skimmer Abuses jsDelivr and Lowe's CDNs
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html
- **Severity:** medium
- **Tags:** `malware`, `appsec`
- **Summary:** Reflectiz found a skimmer on eight sites that loads from jsDelivr disguised as common libraries. It receives code over a WebRTC data channel and runs it with eval.

### 10. GhostBroker Android Malware Uses 133 Exploits to Root Devices
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/new-ghostbroker-android-malware-uses-133-exploits-to-root-devices/
- **Severity:** medium
- **Tags:** `malware`, `phishing`
- **Summary:** GhostBroker is spread via a fraudulent investment platform and carries over 100 rooting exploits. ESET ties it to the AuroraEx crypto scam.

### 11. Germany Commandeers C2 of Pre-Installed Android Malware to Warn Victims
- **Source:** The Record (Recorded Future) — https://therecord.media/germany-android-malware-infection
- **Severity:** informational
- **Tags:** `malware`
- **Summary:** Germany's cyber agency took over C2 infrastructure for malware pre-installed on cheap Android tablets. It now shows owners an infection warning.

### 12. TA393 Hack-for-Hire Group Targets UAE and Saudi Organizations
- **Source:** The Hacker News — https://thehackernews.com/2026/12/suspected-hack-for-hire-group-targets.html
- **Severity:** medium
- **Tags:** `phishing`, `malware`
- **Summary:** Proofpoint tracks TA393 targeting Gulf government, investment and energy organizations with credential phishing. Activity ran from November 2025 to September 2026.

### 13. Switzerland Warns of Surge in Attacks on Critical Infrastructure
- **Source:** The Record (Recorded Future) — https://therecord.media/swiss-ncsc-warns-of-ai-driving-attacks-on-critical-infrastructure
- **Severity:** medium
- **Tags:** `llm`
- **Summary:** Swiss operators reported more attacks in the first two weeks of December than in all of November. The government blames AI agents at least in part.

### 14. Former OpenAI and Anthropic Researchers Allege Safety Standards Were Bent
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-anthropic-bent-safety-standards-to-stay-competitive/
- **Severity:** medium
- **Tags:** `ai-safety`, `openai`, `anthropic`
- **Summary:** Sworn statements from former researchers question whether commercial pressure undermines the labs' safety self-policing. These are allegations.

### 15. Google Agrees to Record $1 Billion FTC Settlement Over Gemini Child Privacy
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-agrees-to-record-1-billion-ftc.html
- **Severity:** medium
- **Tags:** `ai-safety`, `google`, `llm`
- **Summary:** Google will pay $1 billion, the largest COPPA Rule amount ever obtained by the FTC. Parents and schools can use search without AI mode.

### 16. SentinelOne and Incalmo Test ARTEX: Raw AI Models Beat the Framework
- **Source:** SentinelOne Labs — https://www.sentinelone.com/blog/artex-inside-the-enterprise-less-than-the-hype-a-preview-of-whats-coming/
- **Severity:** informational
- **Tags:** `llm`, `ai-safety`
- **Summary:** A 168-run test found raw AI models outperformed the ARTEX framework. The authors argue model capability is the risk.

### 17. AWS Urges Faster Post-Quantum Cryptography Migration
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/accelerating-pqc-migration-on-aws/
- **Severity:** informational
- **Tags:** `aws`, `cloud-security`, `anthropic`, `openai`
- **Summary:** Amazon, Anthropic, OpenAI and others backed U.S. guidance to speed PQC adoption. AWS cites AI-assisted cryptographic research as the reason to move to higher security levels.

## Skippable

- **Who's responsible for what an AI agent does with your money?** — The Verge AI. Policy explainer with no new security incident.
- **TikTok fined $2 billion in Europe over addictive design** — BleepingComputer. DSA wellbeing fine, no security angle.
- **SentinelOne Partners with CMU CyLab** — SentinelOne Labs. Partnership announcement.
- **When Attackers Move at Machine Speed: 7 Predictions for 2027** — The Hacker News. Opinion/predictions piece.
- **Microsoft: Users may need to reinstall Windows to fix update failures** — BleepingComputer. Update bug, not a security issue.
- **Irregular Bags $200 Million at $1.5 Billion Valuation** — SecurityWeek. Funding news.
- **How Higgsfield built a fast-growing business around AI video** — TechCrunch AI. Startup profile, no security angle.
- **What to do when you suspect a security event in your AWS account** — AWS Security Blog. Generic best-practice guide.
- **Meta's Muse can now make images and videos** — TechCrunch AI. Consumer feature launch.
- **PerfectTed is making AI everyone's advantage** — OpenAI Blog. Customer marketing story.
- **Datasette Enrichments (Datasette Advent Day 16)** — Simon Willison. Minor tooling update.
- **US Justice Department Reportedly Hacked via NemesIIS Vulnerability** — SecurityWeek. Duplicate coverage of the DOJ breach.
- **US Justice Department confirms cyberattack amid AI hacking wave** — BleepingComputer. Duplicate coverage of the DOJ breach (added as extra source).
- **Microsoft: Windows IIS2Bleed flaw now exploited in attacks** — BleepingComputer. Duplicate of the SecurityWeek IIS2Bleed item (added as extra source).
- **Scammers deploy new Android and iOS malware to target victims' crypto savings** — The Record. Duplicate of GhostBroker coverage (added as extra source).
- **UAE, Saudi Institutions Targeted by Hackers for Hire** — Dark Reading. Duplicate of TA393 coverage (added as extra source).
