# Digest — 2026-12-28 PM

- Window: last 14h
- Raw items considered: 30
- Relevant: 15
- Skippable: 15

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks — `2026-12-28-papercut-ng-mf-zero-days-exploited.md`
- [x] **[HIGH]** Nine AdalFlow Releases on PyPI Backdoored With Credential Stealer — `2026-12-28-adalflow-pypi-releases-backdoored.md`
- [x] **[HIGH]** Halo Takes Hosted PSA Offline After No-Login HaloPSA Exploit Goes Public — `2026-12-28-halopsa-no-login-rce-exploit-public.md`
- [x] **[HIGH]** Critical Apache ActiveMQ Classic Flaw Allows Unauthenticated RCE via WebSockets — `2026-12-28-activemq-websocket-unauthenticated-rce.md`
- [x] **[HIGH]** Critical Cacti Flaw Lets Unauthenticated Attackers Create Admin Accounts — `2026-12-28-cacti-unauthenticated-admin-creation-nginx.md`
- [x] **[HIGH]** React2Shell Attacker Steals LiteLLM Master Key — `2026-12-28-react2shell-attacker-steals-litellm-master-key.md`
- [x] **[HIGH]** Intruder Breached Mistral AI's Vibe Sandboxes — `2026-12-28-mistral-vibe-sandbox-breach.md`
- [x] **[HIGH]** Coinbase Confirms Security Incident After Christmas Day Crypto Theft — `2026-12-28-coinbase-84-million-christmas-theft.md`
- [x] **[MEDIUM]** CryRaster Hides Windows RAT Installer in npm Package's SVG Logo — `2026-12-28-cryraster-npm-svg-rat.md`
- [x] **[MEDIUM]** Anthropic Disables Claude Desktop Device Fingerprinting — `2026-12-28-anthropic-removes-claude-desktop-device-fingerprinting.md`
- [x] **[MEDIUM]** Google Bans Use of Gemini to Crack Encryption — `2026-12-28-google-bans-gemini-encryption-cracking.md`
- [x] **[MEDIUM]** AI Chip Export Control Bill to Become Law Unsigned — `2026-12-28-ai-chip-export-control-bill-becomes-law.md`
- [x] **[MEDIUM]** Blackboard Breach Triggers Global Learning Platform Outage — `2026-12-28-blackboard-breach-global-outage.md`
- [x] **[INFORMATIONAL]** Exchange Online SMTP Basic Auth Disabled by Default in January — `2026-12-28-exchange-online-smtp-basic-auth-disabled.md`
- [x] **[INFORMATIONAL]** Unit 42: Hunting Malicious Abuse of RMM Tools — `2026-12-28-unit42-hunting-rmm-abuse.md`

## Relevant (details)

### 1. PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks
- **Source:** SecurityWeek — https://www.securityweek.com/papercut-ng-mf-zero-days-exploited-in-ai-assisted-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `vulnerability`, `appsec`
- **Slug:** `papercut-ng-mf-zero-days-exploited`
- **Must-know:** yes
- **Summary:** PaperCut NG/MF zero-days are being exploited in AI-assisted attacks. The vendor advised disconnecting servers from the internet until patches due December 28.

### 2. Nine AdalFlow Releases on PyPI Backdoored With Credential Stealer
- **Source:** The Hacker News — https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `pypi`, `malware`, `llm`
- **Slug:** `adalflow-pypi-releases-backdoored`
- **Must-know:** no
- **Summary:** Versions 1.1.5 to 1.1.13 of adalflow shipped a stealer targeting AI API keys, cloud credentials and SSH material. The stealer can reportedly survive uninstallation.

### 3. Halo Takes Hosted PSA Offline After No-Login HaloPSA Exploit Goes Public
- **Source:** The Hacker News — https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `appsec`
- **Slug:** `halopsa-no-login-rce-exploit-public`
- **Must-know:** no
- **Summary:** A public exploit chain allows unauthenticated code execution on HaloPSA servers. Halo took its hosted platform offline, which matters for MSPs and their clients.

### 4. Critical Apache ActiveMQ Classic Flaw Allows Unauthenticated RCE via WebSockets
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `cve`
- **Slug:** `activemq-websocket-unauthenticated-rce`
- **Must-know:** no
- **Summary:** Brokers with a reachable WebSocket connector allow code execution without login. Fixes are in 5.19.13 and 6.4.1.

### 5. Critical Cacti Flaw Lets Unauthenticated Attackers Create Admin Accounts
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `privilege-escalation`, `appsec`
- **Slug:** `cacti-unauthenticated-admin-creation-nginx`
- **Must-know:** no
- **Summary:** Cacti 1.2.0 to 1.2.31 lets unauthenticated users create admin accounts on some nginx and PHP-FPM setups. The bypass depends on nginx not checking that the requested file exists.

### 6. React2Shell Attacker Steals LiteLLM Master Key
- **Source:** The Hacker News — https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `rce`, `iam`, `cloud-security`
- **Slug:** `react2shell-attacker-steals-litellm-master-key`
- **Must-know:** no
- **Summary:** Broadcom detailed an October campaign that stole a LiteLLM master key and created a virtual key with a $1 million budget. It targeted AI infrastructure to steal credentials and compromise cloud accounts.

### 7. Intruder Breached Mistral AI's Vibe Sandboxes
- **Source:** The Hacker News — https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `llm`, `cloud-security`
- **Slug:** `mistral-vibe-sandbox-breach`
- **Must-know:** no
- **Summary:** An intruder accessed some Vibe sandboxes in early November, potentially exposing source code, files and session histories. Mistral is asking users to rotate credentials.

### 8. Coinbase Confirms Security Incident After Christmas Day Crypto Theft
- **Source:** The Record — https://therecord.media/coinbase-crypto-theft-cyberattack
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `cryptocurrency`
- **Slug:** `coinbase-84-million-christmas-theft`
- **Must-know:** no
- **Summary:** More than $80 million in cryptocurrency was stolen in a Christmas Day incident. The feed gives no attack method.

### 9. CryRaster Hides Windows RAT Installer in npm Package's SVG Logo
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `supply-chain`, `npm`, `malware`
- **Slug:** `cryraster-npm-svg-rat`
- **Must-know:** no
- **Summary:** Three npm packages split a Windows RAT delivery kit so that no single one detonates it. They have been removed from npm.

### 10. Anthropic Disables Claude Desktop Device Fingerprinting
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `anthropic`, `privacy`, `appsec`
- **Slug:** `anthropic-removes-claude-desktop-device-fingerprinting`
- **Must-know:** no
- **Summary:** Anthropic disabled a fingerprinting mechanism in Claude Desktop for Windows and macOS. A researcher had uncovered a data-collection module called Umber Finch.

### 11. Google Bans Use of Gemini to Crack Encryption
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `google`, `ai-safety`, `llm`, `cryptography`
- **Slug:** `google-bans-gemini-encryption-cracking`
- **Must-know:** no
- **Summary:** Google is adding safeguards to Gemini against cracking widely used cryptography and updated its use policy. It follows Anthropic and OpenAI.

### 12. AI Chip Export Control Bill to Become Law Unsigned
- **Source:** The Verge — https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `regulation`, `export-controls`
- **Slug:** `ai-chip-export-control-bill-becomes-law`
- **Must-know:** no
- **Summary:** Trump will not sign a bill limiting China's access to advanced AI chips but will let it become law. This changes the rules for AI hardware exports.

### 13. Blackboard Breach Triggers Global Learning Platform Outage
- **Source:** SecurityWeek — https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `cloud-security`
- **Slug:** `blackboard-breach-global-outage`
- **Must-know:** no
- **Summary:** A breach caused an outage across multiple regions, including Blackboard's US government cloud. The scope of data accessed is not stated in the feed.

### 14. Exchange Online SMTP Basic Auth Disabled by Default in January
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/microsoft/microsoft-will-disable-exchange-online-basic-auth-in-january/
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `microsoft`, `iam`, `cloud-security`
- **Slug:** `exchange-online-smtp-basic-auth-disabled`
- **Must-know:** no
- **Summary:** Microsoft will start turning off SMTP basic authentication by default in late January 2027. Mail-sending apps and devices that rely on it need to migrate.

### 15. Unit 42: Hunting Malicious Abuse of RMM Tools
- **Source:** Unit 42 — https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `threat-hunting`, `malware`
- **Slug:** `unit42-hunting-rmm-abuse`
- **Must-know:** no
- **Summary:** Unit 42 describes how legitimate RMM tools are abused to deploy malware. It includes hunting guidance for defenders.

## Skippable

- **6 ways to stick to your 2027 resolutions with Search** — Google AI Blog. Consumer product marketing.
- **Mistral AI discloses breach, asks users to rotate credentials** — BleepingComputer. Duplicate of the Mistral item; added as a second source on that draft.
- **French law firm whose clients include Telegram's Durov confirms cyberattack** — The Record. Single-organization ransomware disclosure with no TTPs or IOCs.
- **Re-Evaluating the Cyber Crystal Ball** — Dark Reading. Year-end prediction retrospective.
- **Microsoft Teams now lets admins block custom file extensions** — BleepingComputer. Minor admin feature update.
- **Cyberattack on Krakow disrupts parking payments, municipal services** — The Record. Regional municipal incident without technical detail.
- **I'm ready to hand my inbox over to AI** — The Verge. Opinion piece.
- **The year AI broke our faith in the written world** — The Verge. Opinion and culture essay.
- **Academic publishing giant Springer Nature hit by cyberattack** — BleepingComputer. Early disclosure with no technical detail or impact figures.
- **Mistral AI Discloses Security Breach Affecting Vibe Users** — SecurityWeek. Duplicate of the Mistral item.
- **The AI race to where?** — The Verge. Opinion piece.
- **What happens after infection? A look at common C2 communication methods** — Securelist. General explainer tied to a vendor product.
- **Vodafone Says Digital Business Hit by a Cyberattack** — SecurityWeek. Limited breach disclosure without technical detail.
- **Dutch Court Bans Sales of Meta Glasses in the Netherlands** — SecurityWeek. Consumer-device privacy ruling, outside the AI and security focus.
- **Rogers Discloses Second Data Breach of 2026** — SecurityWeek. No affected count or technical detail in the feed.
