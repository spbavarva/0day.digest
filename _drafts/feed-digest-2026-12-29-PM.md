# Digest — 2026-12-29 PM

- Window: last 14h
- Raw items considered: 39
- Relevant: 15
- Skippable: 24

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** PaperCut Patches Seven Flaws, Some Exploited as Zero-Days — `2026-12-29-papercut-seven-flaws-zero-day-attacks.md`
- [x] **[CRITICAL]** HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure — `2026-12-29-halopsa-halo2shell-zero-day-exploited.md`
- [x] **[HIGH]** Google Confirms Attacker Stole Gemini 4 Model Code From Test Environment — `2026-12-29-google-gemini-4-model-code-stolen.md`
- [x] **[HIGH]** Red Hat Takes Ansible Galaxy Offline to Investigate Security Breach — `2026-12-29-ansible-galaxy-offline-security-breach.md`
- [x] **[HIGH]** Citrix Cloud Breach May Have Exposed Device Management Credentials — `2026-12-29-citrix-endpoint-management-cloud-breach.md`
- [x] **[HIGH]** Attackers Exploit Critical Unauthenticated RCE in ByteDance's UI-TARS AI Agent — `2026-12-29-bytedance-ui-tars-rce-exploited.md`
- [x] **[HIGH]** CISA Flags Active Exploitation of SonicWall, Movable Type, and Rocket Software Flaws — `2026-12-29-cisa-kev-sonicwall-movable-type-rocket.md`
- [x] **[HIGH]** CISA Adds GLPI, CAREL, and Nu.Validator Flaws to Exploited List — `2026-12-29-cisa-kev-glpi-carel-nu-validator.md`
- [x] **[HIGH]** Laravel Livewire Patches Critical Unauthenticated PHP Code Execution Flaw — `2026-12-29-laravel-livewire-critical-rce.md`
- [x] **[HIGH]** QEMU VM Escape Flaw Forces Hosting Customers to Power-Cycle Servers — `2026-12-29-qemu-vm-escape-netcup-power-cycle.md`
- [x] **[MEDIUM]** BunkerBuster Linux Kernel Flaw Bypasses IPv6 Firewall Rules — `2026-12-29-bunkerbuster-linux-ipv6-firewall-bypass.md`
- [x] **[MEDIUM]** Anthropic Removes Hidden Device-Fingerprinting Module From Claude Desktop — `2026-12-29-anthropic-removes-claude-desktop-fingerprinting.md`
- [x] **[MEDIUM]** Microsoft Defender Web Protection Fails to Block Sites on iOS 27 — `2026-12-29-defender-ios-27-web-protection-gap.md`
- [x] **[INFORMATIONAL]** Sony Tells PlayStation Users Their Personal Data May Train AI — `2026-12-29-sony-playstation-data-ai-training.md`
- [x] **[INFORMATIONAL]** Vienna Students Hack Starlink Dish, Earn $100,000 SpaceX Bounty — `2026-12-29-vienna-students-hack-starlink-dish.md`

## Relevant (details)

### 1. PaperCut Patches Seven Flaws, Some Exploited as Zero-Days
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `vulnerability`
- **Slug:** `papercut-seven-flaws-zero-day-attacks`
- **Must-know:** yes
- **Summary:** PaperCut issued emergency updates for seven flaws in NG and MF, some exploited against internet-exposed servers. Attackers have been chaining up to four of them for remote code execution.

### 2. HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure
- **Source:** SecurityWeek — https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `vulnerability`
- **Slug:** `halopsa-halo2shell-zero-day-exploited`
- **Must-know:** yes
- **Summary:** The Halo2Shell zero-day was exploited one day after disclosure. Hosted instances are patched, but self-hosted deployments are being targeted.

### 3. Google Confirms Attacker Stole Gemini 4 Model Code From Test Environment
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `google`, `data-breach`, `llm`, `cloud-security`, `iam`
- **Slug:** `google-gemini-4-model-code-stolen`
- **Must-know:** no
- **Summary:** An attacker used a flaw involving an employee credential to breach a Google test environment and copy Gemini 4 Hydrogen and Carbon code. It is a notable theft from a frontier lab; consider raising to critical if you treat it as a major source code leak.

### 4. Red Hat Takes Ansible Galaxy Offline to Investigate Security Breach
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `zero-day`, `devsecops`, `github`
- **Slug:** `ansible-galaxy-offline-security-breach`
- **Must-know:** no
- **Summary:** Red Hat took Ansible Galaxy offline after a reported breach. A zero-day reportedly allowed code execution during collection imports and exposed tokens and admin credentials in public logs.

### 5. Citrix Cloud Breach May Have Exposed Device Management Credentials
- **Source:** The Record — https://therecord.media/citrix-cyberattack-breach-cloud
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `cloud-security`, `vulnerability`
- **Slug:** `citrix-endpoint-management-cloud-breach`
- **Must-know:** no
- **Summary:** An attacker exploited a known Apache Axis flaw in Citrix's Endpoint Management cloud service and stole customer data. Device management passwords and keys may be exposed.

### 6. Attackers Exploit Critical Unauthenticated RCE in ByteDance's UI-TARS AI Agent
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `cve`, `llm`, `vulnerability`
- **Slug:** `bytedance-ui-tars-rce-exploited`
- **Must-know:** no
- **Summary:** CVE-2026-81735 in ByteDance's open-source UI-TARS agent is being exploited. It allows command execution without authentication.

### 7. CISA Flags Active Exploitation of SonicWall, Movable Type, and Rocket Software Flaws
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `appsec`
- **Slug:** `cisa-kev-sonicwall-movable-type-rocket`
- **Must-know:** no
- **Summary:** CISA added actively exploited flaws in SonicWall SMA 1000, Movable Type, and Rocket Terminal Emulator to KEV. Federal agencies were ordered to secure systems against the SonicWall auth bypass by Thursday.

### 8. CISA Adds GLPI, CAREL, and Nu.Validator Flaws to Exploited List
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
- **Section:** Government / Advisory
- **Severity:** high
- **Tags:** `vulnerability`, `cve`
- **Slug:** `cisa-kev-glpi-carel-nu-validator`
- **Must-know:** no
- **Summary:** CISA added four exploited flaws affecting GLPI, its GenericObject plugin, CAREL boss, and Nu.Validator. Organizations running these products should patch or restrict access.

### 9. Laravel Livewire Patches Critical Unauthenticated PHP Code Execution Flaw
- **Source:** The Hacker News — https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `appsec`, `vulnerability`
- **Slug:** `laravel-livewire-critical-rce`
- **Must-know:** no
- **Summary:** Livewire patched a critical flaw that could allow unauthenticated PHP code execution. It is tracked as GHSA-cj62-77f8-5j8p with no CVE.

### 10. QEMU VM Escape Flaw Forces Hosting Customers to Power-Cycle Servers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `privilege-escalation`, `cloud-security`
- **Slug:** `qemu-vm-escape-netcup-power-cycle`
- **Must-know:** no
- **Summary:** A high-severity QEMU flaw lets a guest admin run code on the host. netcup customers must power-cycle virtual servers to apply the fix.

### 11. BunkerBuster Linux Kernel Flaw Bypasses IPv6 Firewall Rules
- **Source:** The Hacker News — https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `cve`
- **Slug:** `bunkerbuster-linux-ipv6-firewall-bypass`
- **Must-know:** no
- **Summary:** CVE-2026-157642 can let public IPv6 traffic reach SSH despite host firewall rules. It needs a separate fix from an earlier IPv6 bypass.

### 12. Anthropic Removes Hidden Device-Fingerprinting Module From Claude Desktop
- **Source:** The Hacker News — https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `anthropic`, `ai-safety`, `privacy`
- **Slug:** `anthropic-removes-claude-desktop-fingerprinting`
- **Must-know:** no
- **Summary:** Anthropic removed an undisclosed module that silently collected device information from some Claude Desktop users. It calls it a fraud prevention test and says it is deleting the data.

### 13. Microsoft Defender Web Protection Fails to Block Sites on iOS 27
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `microsoft`, `phishing`
- **Slug:** `defender-ios-27-web-protection-gap`
- **Must-know:** no
- **Summary:** iPhones updated to iOS 27 can still open sites blocked by Defender for Endpoint Web Protection. Organizations relying on it have a coverage gap.

### 14. Sony Tells PlayStation Users Their Personal Data May Train AI
- **Source:** The Record — https://therecord.media/playstation-privacy-policy-ai
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `privacy`, `llm`
- **Slug:** `sony-playstation-data-ai-training`
- **Must-know:** no
- **Summary:** Sony's September policy change allows PlayStation personal data to be used to train AI. Users were notified only recently.

### 15. Vienna Students Hack Starlink Dish, Earn $100,000 SpaceX Bounty
- **Source:** The Record — https://therecord.media/starlink-hack-vienna-students
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `vulnerability`, `hardware-security`
- **Slug:** `vienna-students-hack-starlink-dish`
- **Must-know:** no
- **Summary:** Two Vienna students took control of a Starlink terminal's operating system. SpaceX paid a $100,000 bounty.

## Skippable

- **PaperCut Rolls Out Patches for Exploited Zero-Days** — SecurityWeek. Duplicate of item 1; cited as a second source.
- **Google Working to Identify Hacker Who Stole Gemini AI Code** — SecurityWeek. Duplicate of the Gemini 4 theft.
- **Testing environment for two AI models penetrated by attacker, Google says** — The Record. Duplicate of the Gemini 4 theft.
- **Google confirms hackers stole Gemini 4 AI model code in breach** — BleepingComputer. Duplicate of the Gemini 4 theft; cited as a second source.
- **Red Hat Investigating Ansible Galaxy Hack** — SecurityWeek. Duplicate of the Ansible Galaxy breach; cited as a second source.
- **Citrix Cloud Service Hacked via Known Apache Vulnerability** — SecurityWeek. Duplicate of the Citrix breach; cited as a second source.
- **CISA confirms SonicWall auth bypass now exploited in attacks** — BleepingComputer. Merged into the CISA SonicWall item.
- **Hidden Claude Code data collector used on less than 10% of users** — BleepingComputer. Duplicate of the Claude Desktop fingerprinting story; cited as a source.
- **Anthropic removes Claude feature that silently scanned your devices** — The Verge AI. Duplicate of the Claude Desktop fingerprinting story; cited as a source.
- **PlayStation has been training AI on your personal data for months** — The Verge AI. Duplicate of the Sony AI training story; cited as a second source.
- **Wyoming latest state to declare state of emergency after series of cyber intrusions** — The Record. Regional government incident with no technical detail.
- **Wyoming declares state of emergency after flood of cyberattacks** — BleepingComputer. Regional government incident with no technical detail.
- **Datasette video advent calendar retrospective** — Simon Willison. Project retrospective, no security or launch news.
- **XPeng CEO says humanoid robots could become more profitable than its cars** — TechCrunch AI. Business forecast.
- **Nvidia’s biggest startup bets since 2023, from AI labs to robots** — TechCrunch AI. Investment roundup.
- **AI will get cheaper to use, and pricier to build, in 2027** — TechCrunch AI. Predictions piece.
- **60 of our biggest announcements in 2026** — Google AI Blog. Year-end marketing recap.
- **The latest AI news we announced in December 2026** — Google AI Blog. Monthly recap of announcements.
- **3 AI Adoption Risks That Can Be Corrected — If You Act Now** — Dark Reading. General advice, no new findings in the summary.
- **Panic, Prepare & Nothing Happens: The Paradox of Crisis Prevention** — Dark Reading. Opinion piece on post-quantum preparation.
- **CISO Conversations: James Blake, CISO of CISOs** — SecurityWeek. Career interview.
- **Claude’s office suite is a logical step toward workplace slopification** — The Verge AI. Opinion piece.
- **A guide to Congress’ big plans for Big Tech** — The Verge AI. Political preview with no concrete regulatory action yet.
- **A Defensive Framework to Mitigate Agentic Attacks** — The Hacker News. General framework article with no new incident or tool in the summary.
