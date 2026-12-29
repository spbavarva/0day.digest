# Digest — 2026-12-29 PM

- Window: last 14h
- Raw items considered: 33
- Relevant: 14
- Skippable: 19

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Ansible Galaxy Breached, Malicious Collections Target GitHub OAuth Tokens — `2026-12-29-ansible-galaxy-breach-github-tokens.md`
- [x] **[CRITICAL]** PaperCut Patches Zero-Days Chained for Remote Code Execution — `2026-12-29-papercut-exploited-zero-day-rce-chain.md`
- [x] **[CRITICAL]** HaloPSA Zero-Day 'Halo2Shell' Exploited on Self-Hosted Servers — `2026-12-29-halopsa-halo2shell-zero-day-exploited.md`
- [x] **[CRITICAL]** CVSS 10.0 ByteDance UI-TARS Flaw Exploited, Still Unpatched in 3 npm Packages — `2026-12-29-bytedance-ui-tars-flaw-actively-exploited.md`
- [x] **[HIGH]** Google Confirms Hackers Stole Gemini AI Model Code — `2026-12-29-google-gemini-model-code-stolen.md`
- [x] **[HIGH]** Citrix Endpoint Management Cloud Breached, Customers Told to Rotate Credentials — `2026-12-29-citrix-endpoint-management-cloud-breach.md`
- [x] **[HIGH]** CISA Adds Exploited SonicWall, Movable Type, and Rocket Software Flaws to KEV — `2026-12-29-cisa-kev-sonicwall-movable-type-rocket.md`
- [x] **[HIGH]** Laravel Livewire Patches Critical Unauthenticated PHP Code Execution Flaw — `2026-12-29-laravel-livewire-critical-rce.md`
- [x] **[HIGH]** mailcow Warns of Attacks on SOGo Flaw That Can Expose Every Mailbox — `2026-12-29-mailcow-sogo-flaw-exploited.md`
- [x] **[HIGH]** Lantern VPN Still Signs Android Downloads With Key Exposed in Breach — `2026-12-29-lantern-vpn-exposed-signing-key.md`
- [x] **[MEDIUM]** 'BunkerBuster' Linux Kernel Flaw Bypasses IPv6 Firewall Rules — `2026-12-29-bunkerbuster-linux-ipv6-firewall-bypass.md`
- [x] **[MEDIUM]** Anthropic Removes Hidden Device-Fingerprinting Module From Claude Desktop — `2026-12-29-anthropic-removes-claude-desktop-device-scanner.md`
- [x] **[MEDIUM]** Microsoft Defender Web Protection Fails to Block Sites on iOS 27 — `2026-12-29-defender-fails-to-block-sites-ios-27.md`
- [x] **[INFORMATIONAL]** Yale New Haven Health to Pay $7 Million Over 2025 Breach — `2026-12-29-yale-new-haven-health-breach-settlement.md`

## Relevant (details)

### 1. Ansible Galaxy Breached, Malicious Collections Target GitHub OAuth Tokens
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `zero-day`, `github`, `data-breach`, `devsecops`
- **Slug:** `ansible-galaxy-breach-github-tokens`
- **Must-know:** yes
- **Summary:** Attackers exploited a flaw in collection imports to run code on Ansible Galaxy and steal credentials, including querying for users' GitHub OAuth tokens. Red Hat took the hub offline while investigating.

### 2. PaperCut Patches Zero-Days Chained for Remote Code Execution
- **Source:** The Hacker News — https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `vulnerability`
- **Slug:** `papercut-exploited-zero-day-rce-chain`
- **Must-know:** yes
- **Summary:** Attackers chained up to four flaws for remote code execution on internet-facing PaperCut NG and MF servers. Versions 26.0.8 and 25.0.15 fix seven vulnerabilities.

### 3. HaloPSA Zero-Day 'Halo2Shell' Exploited on Self-Hosted Servers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `vulnerability`, `rce`
- **Slug:** `halopsa-halo2shell-zero-day-exploited`
- **Must-know:** yes
- **Summary:** Halo reports limited exploitation of a critical HaloPSA flaw on unpatched self-hosted instances. Hosted instances are patched.

### 4. CVSS 10.0 ByteDance UI-TARS Flaw Exploited, Still Unpatched in 3 npm Packages
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `npm`, `llm`, `cve`
- **Slug:** `bytedance-ui-tars-flaw-actively-exploited`
- **Must-know:** yes
- **Summary:** CVE-2026-81735, a missing authentication flaw in the UI-TARS AI agent, is under active exploitation and could allow arbitrary command execution. Three npm packages remain unpatched.

### 5. Google Confirms Hackers Stole Gemini AI Model Code
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `google`, `cloud-security`, `llm`
- **Slug:** `google-gemini-model-code-stolen`
- **Must-know:** no
- **Summary:** A threat actor breached a Google cloud testing environment and stole code from two Gemini models. Rated high because the feed summary is thin on scope; consider raising to critical and must-know after reading the article.

### 6. Citrix Endpoint Management Cloud Breached, Customers Told to Rotate Credentials
- **Source:** The Hacker News — https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `cloud-security`, `vulnerability`, `iam`
- **Slug:** `citrix-endpoint-management-cloud-breach`
- **Must-know:** no
- **Summary:** An attacker stole customer data, including credentials and API keys, from Citrix's device management cloud. Citrix advises all customers to rotate credentials configured through the service.

### 7. CISA Adds Exploited SonicWall, Movable Type, and Rocket Software Flaws to KEV
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `appsec`
- **Slug:** `cisa-kev-sonicwall-movable-type-rocket`
- **Must-know:** no
- **Summary:** CISA added three actively exploited flaws to KEV, including a recently patched SonicWall SMA 1000 authentication bypass. Federal agencies must secure SonicWall systems by Thursday.

### 8. Laravel Livewire Patches Critical Unauthenticated PHP Code Execution Flaw
- **Source:** The Hacker News — https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `appsec`
- **Slug:** `laravel-livewire-critical-rce`
- **Must-know:** no
- **Summary:** A critical Livewire flaw (GHSA-cj62-77f8-5j8p) could let unauthenticated attackers execute PHP code. Patches are available.

### 9. mailcow Warns of Attacks on SOGo Flaw That Can Expose Every Mailbox
- **Source:** The Hacker News — https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `data-breach`, `appsec`
- **Slug:** `mailcow-sogo-flaw-exploited`
- **Must-know:** no
- **Summary:** Attackers are exploiting an unauthenticated file read in SOGo, enabled by default in mailcow. The exposed information can give access to every mailbox on a server.

### 10. Lantern VPN Still Signs Android Downloads With Key Exposed in Breach
- **Source:** The Hacker News — https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`, `appsec`
- **Slug:** `lantern-vpn-exposed-signing-key`
- **Must-know:** no
- **Summary:** Lantern kept signing direct Android downloads with a key exposed in its December breach. There is no public evidence the key has been used to push a fake update.

### 11. 'BunkerBuster' Linux Kernel Flaw Bypasses IPv6 Firewall Rules
- **Source:** The Hacker News — https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `cve`
- **Slug:** `bunkerbuster-linux-ipv6-firewall-bypass`
- **Must-know:** no
- **Summary:** CVE-2026-157642 can let public IPv6 traffic reach an SSH service that the host firewall blocks. It needs a fix separate from an earlier IPv6 bypass patched this month.

### 12. Anthropic Removes Hidden Device-Fingerprinting Module From Claude Desktop
- **Source:** The Verge — https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `anthropic`, `ai-safety`, `appsec`
- **Slug:** `anthropic-removes-claude-desktop-device-scanner`
- **Must-know:** no
- **Summary:** Anthropic removed an undisclosed module that collected device information from some Claude Desktop users and is deleting the data. BleepingComputer's headline says "Claude Code" while both summaries describe Claude Desktop, so verify before merging.

### 13. Microsoft Defender Web Protection Fails to Block Sites on iOS 27
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `microsoft`, `phishing`, `vulnerability`
- **Slug:** `defender-fails-to-block-sites-ios-27`
- **Must-know:** no
- **Summary:** iPhones on iOS 27 can open sites that IT teams blocked with Defender for Endpoint Web Protection. This leaves a gap in mobile web filtering.

### 14. Yale New Haven Health to Pay $7 Million Over 2025 Breach
- **Source:** The Record — https://therecord.media/yale-new-haven-health-to-pay-7-million-for-breach
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `data-breach`, `iam`
- **Slug:** `yale-new-haven-health-breach-settlement`
- **Must-know:** no
- **Summary:** The health system settled with three states over a breach affecting about 5.83 million patients. The states alleged VPN multifactor authentication had been temporarily disabled.

## Skippable

- **Red Hat Investigating Ansible Galaxy Hack** — SecurityWeek. Duplicate; merged into the Ansible Galaxy item.
- **Red Hat takes Ansible Galaxy offline following security breach** — BleepingComputer. Duplicate; merged into the Ansible Galaxy item.
- **PaperCut Rolls Out Patches for Exploited Zero-Days** — SecurityWeek. Duplicate; merged into the PaperCut item.
- **HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure** — SecurityWeek. Duplicate; merged into the HaloPSA item.
- **Citrix says breach exposed customers' device management credentials** — The Record. Duplicate of the Citrix breach item.
- **Citrix Cloud Service Hacked via Known Apache Vulnerability** — SecurityWeek. Duplicate; merged into the Citrix item.
- **Citrix discloses breach, urges customers to rotate credentials** — BleepingComputer. Duplicate; merged into the Citrix item.
- **CISA confirms SonicWall auth bypass now exploited in attacks** — BleepingComputer. Duplicate; merged into the CISA KEV item.
- **Hidden Claude Code data collector used on less than 10% of users** — BleepingComputer. Duplicate; merged into the Claude Desktop item.
- **3 AI Adoption Risks That Can Be Corrected — If You Act Now** — Dark Reading. General advice piece with no new incident or finding.
- **Panic, Prepare & Nothing Happens: The Paradox of Crisis Prevention** — Dark Reading. Opinion on Y2K and post-quantum preparation.
- **PlayStation has been training AI on your personal data for months** — The Verge AI. Consumer privacy policy change with no security incident.
- **CISO Conversations: James Blake, CISO of CISOs** — SecurityWeek. Career profile.
- **Russia arrests cybersecurity executive suspected of spying for Ukraine** — The Record. Espionage arrest with no technical detail.
- **Claude's office suite is a logical step toward workplace slopification** — The Verge AI. Opinion piece.
- **A guide to Congress' big plans for Big Tech** — The Verge AI. Policy preview with no enacted action.
- **A Defensive Framework to Mitigate Agentic Attacks** — The Hacker News. General framework piece with no new incident or technique.
- **Industrial Automation Giant Phoenix Contact Hit by Cyberattack** — SecurityWeek. Single-victim disclosure without TTPs or IOCs.
- **What Happens When Security Teams Give AI a Goal Instead of a Task** — The Hacker News. Thought-leadership piece with no news value.
