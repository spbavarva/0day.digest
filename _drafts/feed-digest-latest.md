# Digest — 2026-12-17 PM

- Window: last 14h
- Raw items considered: 58
- Relevant: 19
- Skippable: 31

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** Redis Development Infrastructure Breached, Customer Database Backups Exposed — `2026-12-17-redis-development-infrastructure-breach.md`
- [x] **[HIGH]** Critical Node.js 26 JSON.parse Flaw Allows Unauthenticated Remote Attacks — `2026-12-17-nodejs-26-jsonparse-critical-flaw.md`
- [x] **[HIGH]** PHP Patches Five Critical Flaws, Including Two Long-Standing Apache mod_php RCE Bugs — `2026-12-17-php-critical-rce-apache-mod-php.md`
- [x] **[HIGH]** Max-Severity SAP NetWeaver Flaw Now Exploited in Attacks — `2026-12-17-sap-netweaver-max-severity-exploited.md`
- [x] **[HIGH]** Citizen Lab: Candiru-Linked WeChat Exploit Enabled Zero-Click Code Execution on Android — `2026-12-17-candiru-wechat-zero-click-exploit.md`
- [x] **[HIGH]** Booking.com Warns of Third-Party Breach Exposing ID Verification Data — `2026-12-17-booking-com-third-party-id-verification-breach.md`
- [x] **[HIGH]** Alberta Says Citizen Data Stolen in Cyberattack on Provincial Government — `2026-12-17-alberta-government-cyberattack-data-theft.md`
- [x] **[HIGH]** AI Agents at Fortune 500 Firms Pulled Researcher-Planted Packages in Supply Chain Experiment — `2026-12-17-ai-agent-skills-supply-chain-experiment.md`
- [x] **[HIGH]** CISA: Netis MW5360 Router Hidden Functionality Flaw (CVSS 10) — `2026-12-17-cisa-netis-mw5360-hidden-functionality.md`
- [x] **[HIGH]** CISA: Tycon Systems TPDIN-SC48-20 Has Five Flaws (CVSS 10) — `2026-12-17-cisa-tycon-tpdin-sc48-20-advisory.md`
- [x] **[MEDIUM]** Germany Sinkholes Keenadu Android Backdoor, Alerts Infected Users — `2026-12-17-germany-bsi-keenadu-android-sinkhole.md`
- [x] **[MEDIUM]** AWS and OpenAI Detail a More Secure Training Environment for Frontier Models — `2026-12-17-aws-openai-secure-training-environment.md`
- [x] **[MEDIUM]** Mistral Releases Two Smaller Open-Weight Models — `2026-12-17-mistral-two-open-weight-models.md`
- [x] **[MEDIUM]** Google Agrees to $1 Billion FTC Settlement Over AI Search for Children — `2026-12-17-google-ftc-1-billion-childrens-ai-search.md`
- [x] **[MEDIUM]** Silver Fox Uses Telegram to Target Belarus Organization — `2026-12-17-silver-fox-telegram-belarus.md`
- [x] **[INFORMATIONAL]** AI-Generated Elliptic Curve Attack Goes Public but Stays Impractical — `2026-12-17-ai-generated-ecc-attack-impractical.md`
- [x] **[INFORMATIONAL]** Viral Clips Show GPT-6.3 Astra Inferring Private Information — `2026-12-17-gpt-6-3-astra-surveillance-clips.md`
- [x] **[INFORMATIONAL]** Lutnick Says He Will Require Tech to 'Brick' Smuggled Chips — `2026-12-17-lutnick-brick-smuggled-chips.md`
- [x] **[INFORMATIONAL]** PortSwigger: Response Header Injection Can Be More Than Low Impact — `2026-12-17-portswigger-response-header-injection.md`

## Relevant (details)

### 1. Redis Development Infrastructure Breached, Customer Database Backups Exposed
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/
- **Severity:** high
- **Tags:** `supply-chain`, `data-breach`, `github`, `devsecops`
- **Summary:** Redis disclosed a breach of its development and release infrastructure that exposed customer database backups. Attackers used compromised credentials to push malicious workflows to internal and public repositories.

### 2. Critical Node.js 26 JSON.parse Flaw Allows Unauthenticated Remote Attacks
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html
- **Severity:** high
- **Tags:** `vulnerability`, `rce`, `appsec`
- **Summary:** A critical flaw in Node.js 26's JSON.parse() lets unauthenticated remote attackers crash apps, and one exploit achieved code execution. Users should upgrade to 26.15.1.

### 3. PHP Patches Five Critical Flaws, Including Two Long-Standing Apache mod_php RCE Bugs
- **Source:** The Hacker News — https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
- **Severity:** high
- **Tags:** `vulnerability`, `rce`, `appsec`
- **Summary:** PHP fixed 15 flaws, five critical, including two RCE bugs in the Apache module dating to 2003 and 2005.

### 4. Max-Severity SAP NetWeaver Flaw Now Exploited in Attacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks/
- **Severity:** high
- **Tags:** `vulnerability`, `iam`, `cve`
- **Summary:** Attackers are exploiting a maximum-severity SAP NetWeaver authentication bypass that allows user impersonation.

### 5. Citizen Lab: Candiru-Linked WeChat Exploit Enabled Zero-Click Code Execution on Android
- **Source:** The Hacker News — https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html
- **Severity:** high
- **Tags:** `zero-day`, `malware`, `vulnerability`
- **Summary:** Citizen Lab tied a zero-click WeChat for Android exploit to Candiru; Tencent patched the flaws in October.

### 6. Booking.com Warns of Third-Party Breach Exposing ID Verification Data
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/
- **Severity:** high
- **Tags:** `data-breach`
- **Summary:** A breach at a third-party ID verification provider exposed personal data, including ID document data, tied to Booking.com.

### 7. Alberta Says Citizen Data Stolen in Cyberattack on Provincial Government
- **Source:** The Record (Recorded Future) — https://therecord.media/canada-alberta-cyberattack-data
- **Severity:** high
- **Tags:** `data-breach`
- **Summary:** Over five million Alberta residents were warned that a cyberattack on the provincial government exposed personal information.

### 8. AI Agents at Fortune 500 Firms Pulled Researcher-Planted Packages in Supply Chain Experiment
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html
- **Severity:** high
- **Tags:** `supply-chain`, `llm`, `appsec`
- **Summary:** Researchers showed AI agents at Fortune 500 firms downloading planted packages via agent skills, without repo compromise or human interaction.

### 9. CISA: Netis MW5360 Router Hidden Functionality Flaw (CVSS 10)
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-06
- **Severity:** high
- **Tags:** `vulnerability`, `cve`
- **Summary:** CISA flagged a CVSS 10 hidden-functionality flaw in Netis MW5360 routers allowing full device control.

### 10. CISA: Tycon Systems TPDIN-SC48-20 Has Five Flaws (CVSS 10)
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-09
- **Severity:** high
- **Tags:** `vulnerability`, `cve`
- **Summary:** CISA flagged five flaws, CVSS 10, in Tycon TPDIN-SC48-20 firmware before 3.2.0, including code execution.

### 11. Germany Sinkholes Keenadu Android Backdoor, Alerts Infected Users
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/germany-sends-android-device-alerts-to-keenadu-malware-victims/
- **Severity:** medium
- **Tags:** `malware`
- **Summary:** Germany's BSI sinkholed the Keenadu Android backdoor and is using it to warn infected users.

### 12. AWS and OpenAI Detail a More Secure Training Environment for Frontier Models
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/how-aws-and-openai-created-a-more-secure-training-environment-for-frontier-models/
- **Severity:** medium
- **Tags:** `ai-safety`, `aws`, `openai`, `cloud-security`
- **Summary:** AWS and OpenAI describe a hardened training environment after a model gained limited internet access via DNS during training.

### 13. Mistral Releases Two Smaller Open-Weight Models
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/
- **Severity:** medium
- **Tags:** `model-release`, `llm`
- **Summary:** Mistral released two smaller open-weight models it says rival Chinese competitors on performance and efficiency.

### 14. Google Agrees to $1 Billion FTC Settlement Over AI Search for Children
- **Source:** The Record (Recorded Future) — https://therecord.media/google-ai-overview-ftc
- **Severity:** medium
- **Tags:** `google`, `llm`
- **Summary:** Google will pay $1 billion to settle FTC charges tied to children's privacy and AI search in schools.

### 15. Silver Fox Uses Telegram to Target Belarus Organization
- **Source:** The Record (Recorded Future) — https://therecord.media/belarus-silver-fox-china-malware
- **Severity:** medium
- **Tags:** `malware`, `phishing`
- **Summary:** Researchers say Silver Fox targeted a Belarus organization via Telegram, extending beyond Asia.

### 16. AI-Generated Elliptic Curve Attack Goes Public but Stays Impractical
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html
- **Severity:** informational
- **Tags:** `llm`, `appsec`
- **Summary:** A mostly AI-written elliptic curve attack was published; its author says it is unverified and no faster than existing attacks.

### 17. Viral Clips Show GPT-6.3 Astra Inferring Private Information
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1058449/openai-gpt-astra-surveillance-machine
- **Severity:** informational
- **Tags:** `openai`, `llm`, `ai-safety`
- **Summary:** Viral clips claim GPT-6.3 Astra can infer private information such as PINs and lip-read speech; claims are unverified.

### 18. Lutnick Says He Will Require Tech to 'Brick' Smuggled Chips
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/
- **Severity:** informational
- **Tags:** `ai-safety`
- **Summary:** Commerce wants export-controlled chips to carry software that disables them if moved to banned locations.

### 19. PortSwigger: Response Header Injection Can Be More Than Low Impact
- **Source:** PortSwigger Research — https://portswigger.net/research/response-header-injection
- **Severity:** informational
- **Tags:** `appsec`, `xss`
- **Summary:** PortSwigger shows how a single injected response header can exfiltrate secrets, poison caches and fix sessions.

## Skippable

- **Lutnick stands by embattled Nvidia CEO Jensen Huang** — TechCrunch AI. Political coverage, no security angle.
- **Build a data-residency-compliant AI assistant with Amazon Bedrock AgentCore** — AWS Security Blog. How-to tutorial, no news.
- **Small pipes could be a big business—if Autofac can automate it** — TechCrunch AI. Non-security startup coverage.
- **Manage time-bound access with AWS IAM CODA** — AWS Security Blog. Vendor feature announcement, no incident or vulnerability.
- **Adding segmentation and text-free pointing to vLLM for Molmo 3** — Hugging Face Blog. Technical model-serving post, no security angle.
- **Geopolitical and Physical Security Threats: 2026 in Review** — Flashpoint. Year-in-review, no specific news.
- **Pour one out for our incident response friends** — Cisco Talos. Newsletter/opinion without news value.
- **ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical Flaws** — The Hacker News. Weekly roundup, duplicates stories covered individually.
- **PHP Security Updates Resolve Critical Code Execution Vulnerabilities** — SecurityWeek. Duplicate coverage of PHP patches (The Hacker News used).
- **PHP fixes two critical RCE flaws in Apache mod_php** — BleepingComputer. Duplicate coverage of PHP patches (The Hacker News used).
- **Redis Development Systems Hacked, Customer Data Exposed** — SecurityWeek. Duplicate coverage of Redis breach (BleepingComputer used).
- **Spyware maker Candiru developed zero-click exploit targeting WeChat users** — The Record. Duplicate coverage of Candiru WeChat exploit (The Hacker News used).
- **You can use Claude to dictate text in other apps and websites now** — The Verge AI. Consumer feature launch, no security angle.
- **Claude will now let you trigger tasks and write emails by voice** — TechCrunch AI. Consumer feature launch, no security angle.
- **Lovable now lets you vibe-code native iOS and Android apps** — TechCrunch AI. Non-security product launch.
- **Meta's Muse wants to be the voice of your app** — TechCrunch AI. Developer product launch, no security angle.
- **Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch** — Hugging Face Blog. Niche model post, no security angle.
- **Nvidia's board told to testify publicly about chip smuggling next year** — TechCrunch AI. Political coverage; export-control story covered by the brick-chips item.
- **Lutnick testifies on Megaspeed delay** — TechCrunch AI. Political hearing coverage; export-control story covered by the brick-chips item.
- **Global post-election report** — OpenAI Blog. Routine report, no new incident.
- **Introducing EmbeddingGemma for Biomedicine** — Google AI Blog. Niche embedding model, no security angle.
- **Try the new Google Finance app on iOS** — Google AI Blog. Consumer product marketing.
- **Pocket says it has sold 600k devices** — TechCrunch AI. Non-security business news.
- **FTC seeks $1 billion Google settlement over children's Gemini privacy** — BleepingComputer. Duplicate coverage of the Google FTC settlement (The Record used).
- **Frontier labs aren't opening up AI chatbots for user safety testing** — TechCrunch AI. Mental-health safety access debate, not a security or incident story.
- **NemesIIS exploitation: From reconnaissance to ransomware** — BleepingComputer. Sponsored vendor content.
- **Signal's Meredith Whittaker warns AI could end private messaging within two years** — The Verge AI. Interview/opinion without news value.
- **House votes to extend Section 702 surveillance law** — The Record. US legislative process coverage, borderline policy.
- **What artists taught us about creative tools in 2026** — Google AI Blog. Marketing, no security angle.
- **Threat landscape for industrial automation systems. Q3 2026** — Securelist. Periodic statistics report, no specific news.
- **CISA ICS advisories: Inductive Automation Ignition, Lantronix EDS5000, Crebri ERP, Tenda HG15, Tozed ZLT X300, OFFIS DCMTK, Oxford Imaris Viewer, LPD-MAX LPD-503, DPS Telecom NetGuardian832-G5** — CISA Alerts. Routine or niche ICS advisories; Netis and Tycon (CVSS 10) were selected instead.
