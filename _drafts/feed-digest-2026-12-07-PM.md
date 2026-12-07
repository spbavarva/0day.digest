# Digest — 2026-12-07 PM

- Window: last 14h
- Raw items considered: 38
- Relevant: 18
- Skippable: 20

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** HashiCorp GitHub Breach Exposes Keys Used to Publish Software — `2026-12-07-hashicorp-github-breach-exposes-release-signing-keys.md`
- [x] **[CRITICAL]** Microsoft Exchange Server Zero-Day Exploited to Hijack OWA Sessions — `2026-12-07-microsoft-exchange-zero-day-owa-session-hijack.md`
- [x] **[CRITICAL]** CISA Warns of Exploited Azure API Management Vulnerability (CVE-2026-139934) — `2026-12-07-cisa-azure-api-management-vulnerability-exploited.md`
- [x] **[CRITICAL]** TeamViewer Patches Critical CVSS 10.0 RCE Flaw (CVE-2026-125690) — `2026-12-07-teamviewer-critical-rce-cve-2026-125690.md`
- [x] **[CRITICAL]** Critical PingIDM Vulnerabilities Exploited in Attacks — `2026-12-07-pingidm-critical-vulnerabilities-exploited.md`
- [x] **[CRITICAL]** UN Refugee Agency Data Breach Impacts 660,000 People — `2026-12-07-unhcr-data-breach-660000-refugees.md`
- [x] **[HIGH]** AI-Assisted Hacker Breaches Apereo CAS Servers, Steals ~9,000 MFA Secrets — `2026-12-07-ai-assisted-hacker-breaches-apereo-cas-mfa-secrets.md`
- [x] **[HIGH]** DoorDash Hack Allegedly Exposes 274 Million Email Addresses — `2026-12-07-doordash-breach-274-million-emails-exposed.md`
- [x] **[HIGH]** NRG Energy Discloses Customer Data Theft After LockBit Claims Breach — `2026-12-07-nrg-energy-lockbit-ransomware-customer-data-theft.md`
- [x] **[HIGH]** Mixpanel Resets Credentials After Third-Party Software Vulnerability Exploited — `2026-12-07-mixpanel-credential-reset-third-party-vulnerability.md`
- [x] **[HIGH]** Poland's PM Says NSO Group Had Full Access to Pegasus Spyware Data — `2026-12-07-poland-nso-group-pegasus-full-data-access.md`
- [x] **[HIGH]** Patchwork Hackers Target 123 Organizations With BADNEWS Backdoor — `2026-12-07-patchwork-hackers-badnews-backdoor-espionage.md`
- [x] **[MEDIUM]** OpenAI, Anthropic Confirm AI Models Found Cryptographic Flaws Ahead of P-256 Phase-Out — `2026-12-07-openai-anthropic-cryptographic-flaws-p256.md`
- [x] **[INFORMATIONAL]** AWS KMS Adds ML-KEM Keys for Quantum-Resistant Encryption — `2026-12-07-aws-kms-ml-kem-quantum-resistant-keys.md`
- [x] **[INFORMATIONAL]** Nvidia, Microsoft, OpenAI Back New Standard to Connect AI Agents — `2026-12-07-nvidia-microsoft-openai-ai-agent-interoperability.md`
- [x] **[INFORMATIONAL]** Cohere Updates Open Source Transcription Model, Launches Nano Version — `2026-12-07-cohere-transcription-model-nano-update.md`
- [x] **[INFORMATIONAL]** Flashpoint: The 2026 AI Threat Landscape, From AI-Assisted Cybercrime to Autonomous Attacks — `2026-12-07-flashpoint-2026-ai-threat-landscape-report.md`
- [x] **[INFORMATIONAL]** DOJ Outlines How Prosecutors Will Assess Corporate AI Safeguards — `2026-12-07-doj-corporate-ai-safeguards-assessment.md`

## Relevant (details)

### 1. HashiCorp GitHub Breach Exposes Keys Used to Publish Software
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `github`, `privilege-escalation`, `data-breach`
- **Slug:** `hashicorp-github-breach-exposes-release-signing-keys`
- **Must-know:** yes
- **Summary:** Hackers compromised two HashiCorp bot accounts to run credential-stealing workflows across 12 repositories, including Vault and major Terraform providers. Release-signing credentials were likely exposed, raising supply chain integrity concerns for consumers of HashiCorp software.

### 2. Microsoft Exchange Server Zero-Day Exploited to Hijack OWA Sessions
- **Source:** BleepingComputer, Dark Reading, SecurityWeek — https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `xss`, `vulnerability`
- **Slug:** `microsoft-exchange-zero-day-owa-session-hijack`
- **Must-know:** yes
- **Summary:** Microsoft shared mitigations for a critical, actively exploited Exchange Server zero-day being used in XSS attacks to hijack Outlook Web Access sessions, letting unauthenticated attackers read or send mail as the victim. No CVE ID has been published yet.

### 3. CISA Warns of Exploited Azure API Management Vulnerability (CVE-2026-139934)
- **Source:** BleepingComputer, SecurityWeek — https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `privilege-escalation`, `cloud-security`, `azure`
- **Slug:** `cisa-azure-api-management-vulnerability-exploited`
- **Must-know:** yes
- **Summary:** CISA ordered federal agencies to mitigate an actively exploited Azure API Management flaw (CVE-2026-139934) that lets unauthenticated attackers gain admin privileges and has been used to steal API credentials. CISA added the bug to its KEV catalog.

### 4. TeamViewer Patches Critical CVSS 10.0 RCE Flaw (CVE-2026-125690)
- **Source:** The Hacker News, BleepingComputer — https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `rce`, `cve`, `vulnerability`
- **Slug:** `teamviewer-critical-rce-cve-2026-125690`
- **Must-know:** no
- **Summary:** TeamViewer released patches for all supported platforms fixing a maximum-severity (CVSS 10.0) vulnerability chain, tracked as CVE-2026-125690, that could let an attacker execute code remotely on affected devices.

### 5. Critical PingIDM Vulnerabilities Exploited in Attacks
- **Source:** SecurityWeek — https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `privilege-escalation`, `cve`, `vulnerability`, `iam`
- **Slug:** `pingidm-critical-vulnerabilities-exploited`
- **Must-know:** no
- **Summary:** Critical vulnerabilities in Ping Identity's PingIDM are being exploited to elevate privileges and execute arbitrary scripts on the IDM server, threatening identity management infrastructure.

### 6. UN Refugee Agency Data Breach Impacts 660,000 People
- **Source:** The Record (Recorded Future) — https://therecord.media/unhcr-says-660000-impacted-data-breach-refugees
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `data-breach`
- **Slug:** `unhcr-data-breach-660000-refugees`
- **Must-know:** yes
- **Summary:** UNHCR disclosed a breach affecting 660,000 people, exposing names, emails, employment details, and for some, health information. The sensitivity of refugee data and the scale push this above the generic-breach bar.

### 7. AI-Assisted Hacker Breaches Apereo CAS Servers, Steals ~9,000 MFA Secrets
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `data-breach`, `privilege-escalation`
- **Slug:** `ai-assisted-hacker-breaches-apereo-cas-mfa-secrets`
- **Must-know:** no
- **Summary:** CrowdStrike reported a threat actor used an LLM-assisted, human-guided agentic workflow to breach Apereo CAS servers at three organizations, stealing roughly 9,000 MFA secrets, with each attack more technically complex than the last.

### 8. DoorDash Hack Allegedly Exposes 274 Million Email Addresses
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `doordash-breach-274-million-emails-exposed`
- **Must-know:** no
- **Summary:** Have I Been Pwned received 274 million unique email addresses allegedly tied to a previously disclosed DoorDash hack, making it one of the larger breach datasets processed by HIBP this year.

### 9. NRG Energy Discloses Customer Data Theft After LockBit Claims Breach
- **Source:** SecurityWeek, BleepingComputer — https://www.securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `ransomware`, `data-breach`
- **Slug:** `nrg-energy-lockbit-ransomware-customer-data-theft`
- **Must-know:** no
- **Summary:** Fortune 500 power company NRG Energy disclosed theft of customer data after the LockBit ransomware group claimed it breached NRG subsidiary Direct Energy. The number of affected customers has not been disclosed.

### 10. Mixpanel Resets Credentials After Third-Party Software Vulnerability Exploited
- **Source:** SecurityWeek — https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `data-breach`
- **Slug:** `mixpanel-credential-reset-third-party-vulnerability`
- **Must-know:** no
- **Summary:** Analytics vendor Mixpanel reset credentials after attackers exploited a vulnerability in third-party open source software to access its systems, a notable risk given how widely Mixpanel API keys are embedded in other products.

### 11. Poland's PM Says NSO Group Had Full Access to Pegasus Spyware Data
- **Source:** The Hacker News — https://thehackernews.com/2026/12/polands-pm-says-nso-group-had-full.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `spyware`, `data-breach`
- **Slug:** `poland-nso-group-pegasus-full-data-access`
- **Must-know:** no
- **Summary:** Polish PM Donald Tusk disclosed that NSO Group had complete access to private data gathered through Pegasus spyware surveillance of political opponents, including himself and his family, carried out by the prior governing party.

### 12. Patchwork Hackers Target 123 Organizations With BADNEWS Backdoor
- **Source:** The Hacker News — https://thehackernews.com/2026/12/patchwork-hackers-target-123.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `phishing`
- **Slug:** `patchwork-hackers-badnews-backdoor-espionage`
- **Must-know:** no
- **Summary:** The India-nexus threat actor Patchwork ran spear-phishing espionage campaigns against 123 government and telecom organizations in Pakistan, China, and Sri Lanka, delivering the BADNEWS backdoor.

### 13. OpenAI, Anthropic Confirm AI Models Found Cryptographic Flaws Ahead of P-256 Phase-Out
- **Source:** SecurityWeek — https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `vulnerability`, `anthropic`, `openai`
- **Slug:** `openai-anthropic-cryptographic-flaws-p256`
- **Must-know:** no
- **Summary:** Anthropic and OpenAI said their AI models uncovered flaws in the math underlying existing cryptographic implementations, as browser makers prepare to drop the P-256 elliptic curve. Few technical specifics have been published so far.

### 14. AWS KMS Adds ML-KEM Keys for Quantum-Resistant Encryption
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/using-ml-kem-keys-in-aws-kms-to-replace-rsa-encryption/
- **Section:** Cloud Security & Infrastructure
- **Severity:** informational
- **Tags:** `cloud-security`, `aws`
- **Slug:** `aws-kms-ml-kem-quantum-resistant-keys`
- **Must-know:** no
- **Summary:** AWS KMS now supports Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM) keys, giving customers a quantum-resistant alternative to RSA for encrypting data keys and secrets.

### 15. Nvidia, Microsoft, OpenAI Back New Standard to Connect AI Agents
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-launch`, `llm`, `microsoft`, `openai`
- **Slug:** `nvidia-microsoft-openai-ai-agent-interoperability`
- **Must-know:** no
- **Summary:** Nvidia, Microsoft, OpenAI, and Notion are backing a new "Interoperable Context" initiative to let AI agents share skills, plugins, and instructions across platforms. No technical spec or timeline has been published yet.

### 16. Cohere Updates Open Source Transcription Model, Launches Nano Version
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `model-release`, `ai-launch`
- **Slug:** `cohere-transcription-model-nano-update`
- **Must-know:** no
- **Summary:** Cohere updated its open source transcription model with a speech-cleanup mode suited for dictation and released a smaller "nano" version targeting lower-resource deployments.

### 17. Flashpoint: The 2026 AI Threat Landscape, From AI-Assisted Cybercrime to Autonomous Attacks
- **Source:** Flashpoint — https://flashpoint.io/blog/the-2026-ai-threat-landscape-from-ai-assisted-cybercrime-to-autonomous-attacks/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `ai-safety`, `llm`, `malware`
- **Slug:** `flashpoint-2026-ai-threat-landscape-report`
- **Must-know:** no
- **Summary:** Flashpoint published trend analysis on the evolution of malicious AI use in 2026, from AI-assisted cybercrime toward more autonomous, agentic attack frameworks, with predictions for 2027.

### 18. DOJ Outlines How Prosecutors Will Assess Corporate AI Safeguards
- **Source:** SecurityWeek — https://www.securityweek.com/doj-outlines-how-prosecutors-will-assess-corporate-ai-safeguards/
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `ai-safety`
- **Slug:** `doj-corporate-ai-safeguards-assessment`
- **Must-know:** no
- **Summary:** The DOJ outlined how federal prosecutors will weigh AI access controls, third-party risk, record retention, and security testing when assessing corporate compliance programs for AI-related risk.

## Skippable

- **Suno wants to redefine what counts as AI-generated music with new label** — TechCrunch AI. Product/marketing news, no security angle.
- **Access Reviews Are Compliance Theater; Here's What Actually Reduces Risk** — Dark Reading. Opinion piece without a specific news event.
- **Join Google and Kaggle's new AI Evaluation Intensive** — Google AI Blog. Course/educational promotion, not news.
- **Introducing Splunk SecOps on AWS: Agentic SecOps, built for AWS** — AWS Security Blog. Vendor marketing for a product integration, no technical substance beyond press release wording.
- **⚡ Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More** — The Hacker News. Weekly roundup duplicating stories already covered individually in this digest.
- **Attackers Exploit Critical Microsoft Exchange Zero-Day Flaw** — Dark Reading. Duplicate coverage of the Exchange zero-day; merged into the BleepingComputer-sourced item above.
- **OpenAI moves to dismiss school shooting lawsuits after judge rejects bid to seal ChatGPT conversations** — TechCrunch AI. Ongoing litigation development, no new technical or security disclosure.
- **Grand Theft Access: How GTA VI Became a Lure in a Cybercrime Ecosystem** — BleepingComputer. Generic infostealer campaign leveraging game hype, no novel technique or IOCs in the summary.
- **Greece takes tax portal offline amid investigation into cyberattack** — The Record. National portal outage under investigation; no confirmed data loss or technical detail yet.
- **Reddit agrees to nearly $19 million fine over alleged UK online child safety violations** — The Record. Regulatory fine on child-safety grounds, not an AI or security technical story.
- **Method Security Hits $1.4 Billion Valuation With $140 Million Series B** — SecurityWeek. Funding/business news, no technical substance.
- **Tesla, SpaceX call off merger over disagreements on valuation** — TechCrunch AI. Corporate business news, no AI or security angle.
- **The Detection Gap AI-driven Attackers Are Exploiting—And How to Close It** — The Hacker News. Vendor-sponsored opinion piece on AI SOC detection, no specific incident or new technique.
- **Battery giant LG Energy Solution restarts some factories after cyberattack halts production** — The Record. Cyberattack disclosure without TTPs or IOCs.
- **QIZ Security raises $19M Series A, promising better encryption in a time of cyber anxiety** — TechCrunch AI. Funding news, no technical substance.
- **Welcome to the age of AI paranoia** — The Verge AI. Culture/opinion piece, no news value.
- **TeamViewer urges customers to patch max severity RCE chain** — BleepingComputer. Duplicate coverage of the TeamViewer CVE-2026-125690 item above.
- **NRG Energy discloses data breach exposing customer information** — BleepingComputer. Duplicate coverage of the NRG/LockBit item above.
- **CISA Adds Exploited Azure API Management Vulnerability to KEV** — SecurityWeek. Duplicate coverage of the Azure APIM CVE-2026-139934 item above.
- **Microsoft Warns of Exploited Exchange Zero-Day** — SecurityWeek. Duplicate coverage of the Exchange zero-day item above.
