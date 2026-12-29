# Digest — 2026-12-29 AM

- Window: last 14h
- Raw items considered: 32
- Relevant: 15
- Skippable: 17

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** HaloPSA Urges Self-Hosted Users to Go Offline Amid Zero-Day Attacks — `2026-12-28-halopsa-self-hosted-zero-day-attacks.md`
- [x] **[HIGH]** CISA KEV Adds Movable Type, SonicWall SMA1000 and Rocket Terminal Emulator Flaws — `2026-12-28-cisa-kev-movable-type-sonicwall-rocket.md`
- [x] **[HIGH]** Mistral AI Discloses Vibe Sandbox Breach — `2026-12-28-mistral-ai-vibe-sandbox-breach.md`
- [x] **[HIGH]** Nine AdalFlow Releases on PyPI Backdoored With Credential Stealer — `2026-12-28-adalflow-pypi-backdoored-releases.md`
- [x] **[HIGH]** React2Shell Attacker Steals LiteLLM Master Key — `2026-12-28-react2shell-attacker-steals-litellm-master-key.md`
- [x] **[HIGH]** Coinbase Confirms Security Incident After $84 Million Theft — `2026-12-28-coinbase-christmas-day-crypto-theft.md`
- [x] **[HIGH]** Japan Suspends Some Online Services After My Number Portal Breach — `2026-12-28-japan-my-number-portal-breach.md`
- [x] **[MEDIUM]** CryRaster Hides Windows RAT Installer in npm Package's SVG Logo — `2026-12-28-cryraster-npm-svg-logo-rat.md`
- [x] **[MEDIUM]** Anthropic Removes Claude Desktop System Scanner — `2026-12-28-anthropic-removes-claude-desktop-system-scanner.md`
- [x] **[MEDIUM]** Blackboard Confirms Security Breach Behind Global LMS Outage — `2026-12-28-blackboard-security-breach-lms-outage.md`
- [x] **[MEDIUM]** Springer Nature Takes Systems Offline After Cyberattack — `2026-12-28-springer-nature-cyberattack.md`
- [x] **[INFORMATIONAL]** Google Bans Use of Gemini to Crack Encryption — `2026-12-28-google-bans-gemini-cracking-encryption.md`
- [x] **[INFORMATIONAL]** Trump Will Let AI Chip Export Control Bill Become Law — `2026-12-28-trump-ai-chip-export-control-bill.md`
- [x] **[INFORMATIONAL]** Exchange Online SMTP Basic Auth to Be Disabled by Default — `2026-12-28-exchange-online-smtp-basic-auth-disabled.md`
- [x] **[INFORMATIONAL]** Unit 42: Hunting Malicious RMM Abuse — `2026-12-28-unit42-rmm-abuse-threat-hunting.md`

## Relevant (details)

### 1. HaloPSA Urges Self-Hosted Users to Go Offline Amid Zero-Day Attacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `vulnerability`
- **Slug:** `halopsa-self-hosted-zero-day-attacks`
- **Must-know:** yes
- **Summary:** A critical flaw in unpatched self-hosted HaloPSA is being exploited after exploit code became public. IT service providers use the platform. The `rce` tag is inferred and not stated in the feed, so verify it.

### 2. CISA KEV Adds Movable Type, SonicWall SMA1000 and Rocket Terminal Emulator Flaws
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog
- **Section:** Government / Advisory
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `rce`
- **Slug:** `cisa-kev-movable-type-sonicwall-rocket`
- **Must-know:** no
- **Summary:** CISA added CVE-2026-139968, CVE-2026-152654 and CVE-2026-155261 to KEV. All three have evidence of active exploitation.

### 3. Mistral AI Discloses Vibe Sandbox Breach
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/ (also SecurityWeek)
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `llm`, `cloud-security`, `iam`
- **Slug:** `mistral-ai-vibe-sandbox-breach`
- **Must-know:** no
- **Summary:** Attackers accessed some Vibe sandboxes in early November, potentially exposing source code, files and session histories. Users are asked to rotate credentials.

### 4. Nine AdalFlow Releases on PyPI Backdoored With Credential Stealer
- **Source:** The Hacker News — https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `pypi`, `malware`, `llm`
- **Slug:** `adalflow-pypi-backdoored-releases`
- **Must-know:** no
- **Summary:** Versions 1.1.5 to 1.1.13 carried a stealer aimed at AI API keys, cloud credentials and SSH material. It can survive uninstallation.

### 5. React2Shell Attacker Steals LiteLLM Master Key
- **Source:** The Hacker News — https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `rce`, `cloud-security`, `iam`
- **Slug:** `react2shell-attacker-steals-litellm-master-key`
- **Must-know:** no
- **Summary:** An attacker targeting AI infrastructure stole a LiteLLM master key and created a virtual key with a $1 million budget. The activity dates to October 10–16.

### 6. Coinbase Confirms Security Incident After $84 Million Theft
- **Source:** The Record — https://therecord.media/coinbase-crypto-theft-cyberattack
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `cryptocurrency`
- **Slug:** `coinbase-christmas-day-crypto-theft`
- **Must-know:** no
- **Summary:** Coinbase confirmed a Christmas Day incident involving more than $80 million in stolen cryptocurrency. The feed summary gives no intrusion method.

### 7. Japan Suspends Some Online Services After My Number Portal Breach
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `government`
- **Slug:** `japan-my-number-portal-breach`
- **Must-know:** no
- **Summary:** Unauthorized access to government application systems potentially exposed data of 300,000 people. Some services are suspended.

### 8. CryRaster Hides Windows RAT Installer in npm Package's SVG Logo
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `supply-chain`, `npm`, `malware`
- **Slug:** `cryraster-npm-svg-logo-rat`
- **Must-know:** no
- **Summary:** Three npm packages split a Windows RAT kit so no single package triggers the attack. They have been taken down.

### 9. Anthropic Removes Claude Desktop System Scanner
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `anthropic`, `privacy`
- **Slug:** `anthropic-removes-claude-desktop-system-scanner`
- **Must-know:** no
- **Summary:** Anthropic disabled a device-fingerprinting mechanism in Claude Desktop. A researcher had uncovered an extensive data-collection module.

### 10. Blackboard Confirms Security Breach Behind Global LMS Outage
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/blackboard-confirms-security-breach-behind-global-lms-outage/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `education`
- **Slug:** `blackboard-security-breach-lms-outage`
- **Must-know:** no
- **Summary:** Blackboard took its LMS offline after a breach affecting some customer environments. Scope is not yet detailed.

### 11. Springer Nature Takes Systems Offline After Cyberattack
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/ (also The Record)
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `springer-nature-cyberattack`
- **Must-know:** no
- **Summary:** A Christmas Eve attack led the publisher to take platforms offline, disrupting journal access. It reports no evidence that research records were affected.

### 12. Google Bans Use of Gemini to Crack Encryption
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `google`, `ai-safety`, `llm`, `cryptography`
- **Slug:** `google-bans-gemini-cracking-encryption`
- **Must-know:** no
- **Summary:** Google is adding model safeguards and a policy ban against breaking widely used cryptography. Anthropic and OpenAI made similar moves.

### 13. Trump Will Let AI Chip Export Control Bill Become Law
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-policy`, `export-controls`
- **Slug:** `trump-ai-chip-export-control-bill`
- **Must-know:** no
- **Summary:** The president will not sign the bill limiting China's access to advanced AI chips but will let it become law. This affects AI hardware supply.

### 14. Exchange Online SMTP Basic Auth to Be Disabled by Default
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/microsoft/microsoft-will-disable-exchange-online-basic-auth-in-january/
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `microsoft`, `iam`, `email-security`
- **Slug:** `exchange-online-smtp-basic-auth-disabled`
- **Must-know:** no
- **Summary:** Microsoft will begin disabling SMTP basic auth by default in late January 2027. Legacy mail senders need migration.

### 15. Unit 42: Hunting Malicious RMM Abuse
- **Source:** Unit 42 — https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `malware`, `threat-hunting`
- **Slug:** `unit42-rmm-abuse-threat-hunting`
- **Must-know:** no
- **Summary:** Guidance on how attackers abuse ScreenConnect, AnyDesk and similar tools. It covers hunting for that activity.

## Skippable

- **AI's gift to workers in 2027 could be more security holes to patch** — TechCrunch AI. Labor-market commentary with no specific security news.
- **Can a word-guessing game keep AI under control?** — TechCrunch AI. Analysis of a capability-measurement idea with little concrete news in the summary.
- **When OpenAI ships your roadmap: 5 lessons for AI founders in 2027** — TechCrunch AI. Startup advice.
- **University of Arizona delays classes after cyberattack** — The Record. Single-institution incident with no technical detail.
- **Cyberattack targets Hamburg hacker conference, sends fake security warnings to attendees** — The Record. Single-event phishing.
- **⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Hack and More** — The Hacker News. Roundup; it mentions a W3C breach that has no standalone item in this pull, so check it if you want coverage.
- **6 ways to stick to your 2027 resolutions with Search** — Google AI Blog. Consumer marketing.
- **French law firm whose clients include Telegram's Durov confirms cyberattack** — The Record. Ransomware victim disclosure without TTPs or IOCs.
- **A Tour of Hacktivism in the United States** — Dark Reading. Podcast overview.
- **Re-Evaluating the Cyber Crystal Ball: Did 2026 Live Up to Expectations?** — Dark Reading. Year-end retrospective.
- **Microsoft Teams now lets admins block custom file extensions** — BleepingComputer. Minor admin feature update.
- **I'm ready to hand my inbox over to AI** — The Verge AI. Opinion.
- **The year AI broke our faith in the written world** — The Verge AI. Feature essay on AI writing.
- **Cyberattack disrupts access to hundreds of scientific journals** — The Record. Duplicate of the Springer Nature story; added as a second source.
- **Mistral AI Discloses Security Breach Affecting Vibe Users** — SecurityWeek. Duplicate of the Mistral story; added as a second source.
- **The AI race to where?** — The Verge AI. Opinion.
- **What happens after infection? A look at common C2 communication methods** — Securelist. General explainer tied to a vendor product.
