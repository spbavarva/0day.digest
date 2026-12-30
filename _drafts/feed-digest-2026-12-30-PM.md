# Digest — 2026-12-30 PM

- Window: last 14h
- Raw items considered: 27
- Relevant: 13
- Skippable: 14

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** FBI Reportedly Investigating Theft of Google Gemini Model Code — `2026-12-30-google-gemini-code-theft-fbi-investigating.md`
- [x] **[HIGH]** CISA Adds Eight Exploited Flaws to KEV, Including Trellix, PaperCut and vCenter — `2026-12-30-cisa-adds-eight-kev-trellix-papercut-vcenter.md`
- [x] **[HIGH]** CISA Urges Patching of Seven Exploited Flaws in GLPI, SonicWall SMA 1000 and Others — `2026-12-30-cisa-seven-exploited-flaws-glpi-sonicwall.md`
- [x] **[HIGH]** Mass Exploitation Campaign Targets Citrix NetScaler Auth Bypass — `2026-12-30-citrix-netscaler-auth-bypass-mass-exploitation.md`
- [x] **[HIGH]** Ubiquiti Patches Critical Authentication Bypass Flaws in UniFi OS — `2026-12-30-ubiquiti-unifi-os-critical-auth-bypass.md`
- [x] **[HIGH]** Apache Software Foundation Discloses Breach, Resets Credentials — `2026-12-30-apache-software-foundation-breach.md`
- [x] **[HIGH]** 26-Year-Old glibc Flaw Gives Root on Most Distros (possible duplicate, see details) — `2026-12-30-glibc-flaw-root-on-most-distros.md`
- [x] **[HIGH]** Oscar Health Data Breaches Impact 8.1 Million People — `2026-12-30-oscar-health-breaches-8-1-million.md`
- [x] **[MEDIUM]** Fake IT Support Campaign Steals Over 43 GB in 80 Minutes — `2026-12-30-fake-it-support-synkloader-exfiltration.md`
- [x] **[MEDIUM]** macOS RPG Stealer Poses as Chrome Update — `2026-12-30-macos-rpg-stealer-fake-chrome-update.md`
- [x] **[MEDIUM]** Unit 42: ARTEX Ignores Prompt-Based Guardrails — `2026-12-30-unit42-artex-ignores-prompt-guardrails.md`
- [x] **[MEDIUM]** Wyoming Declares Cyber Emergency, Some Attacks Believed AI-Assisted — `2026-12-30-wyoming-cyber-emergency-ai-assisted-attacks.md`
- [x] **[INFORMATIONAL]** NSA, CISA and Partners Name Four Algorithms to Replace — `2026-12-30-nsa-cisa-four-algorithms-post-quantum.md`

## Relevant (details)

### 1. FBI Reportedly Investigating Theft of Google Gemini Model Code
- **Source:** The Verge AI — https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi
- **Section:** AI — News & Analysis
- **Severity:** high
- **Tags:** `data-breach`, `google`, `llm`, `ai-safety`
- **Slug:** `google-gemini-code-theft-fbi-investigating`
- **Must-know:** no
- **Summary:** Hackers stole code from two recently released Gemini models, and the FBI is reportedly investigating. The extent of the theft is unclear; consider raising to critical and must-know if Google confirms weights or substantial source code were taken.

### 2. CISA Adds Eight Exploited Flaws to KEV
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog
- **Section:** Government / Advisory
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `rce`, `ssrf`
- **Slug:** `cisa-adds-eight-kev-trellix-papercut-vcenter`
- **Must-know:** no
- **Summary:** Flaws in Trellix HX Console, PaperCut NG/MF and VMware vCenter are among eight added for active exploitation. The feed text is cut off, so the draft does not list all eight.

### 3. CISA Urges Patching of Seven Exploited Flaws
- **Source:** SecurityWeek — https://www.securityweek.com/cisa-urges-immediate-patching-of-seven-exploited-vulnerabilities/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`
- **Slug:** `cisa-seven-exploited-flaws-glpi-sonicwall`
- **Must-know:** no
- **Summary:** Flaws in GLPI, Carel boss, Nu.Validator, Movable Type, SonicWall SMA 1000 and Rocket were added to KEV. The listed products differ from the eight-flaw alert, so it is drafted separately.

### 4. Citrix NetScaler Auth Bypass Mass Exploitation
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `iam`
- **Slug:** `citrix-netscaler-auth-bypass-mass-exploitation`
- **Must-know:** no
- **Summary:** A December 24 campaign scanned 9,337 NetScaler endpoints for CVE-2026-19490 (CVSS 9.3). The flaw is patched, so unpatched appliances are the exposure.

### 5. Ubiquiti Patches Critical UniFi OS Flaws
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ubiquiti-patches-critical.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`
- **Slug:** `ubiquiti-unifi-os-critical-auth-bypass`
- **Must-know:** no
- **Summary:** Updates fix 10 flaws in UniFi OS, including critical information exposure and authentication bypass bugs. No exploitation is mentioned in the feed.

### 6. Apache Software Foundation Breach
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`
- **Slug:** `apache-software-foundation-breach`
- **Must-know:** no
- **Summary:** Attackers accessed internal ASF systems and backups in early December, and credentials were reset. The feed does not report any tampering with project code or releases.

### 7. glibc Local Root Flaw
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `privilege-escalation`, `vulnerability`
- **Slug:** `glibc-flaw-root-on-most-distros`
- **Must-know:** no
- **Summary:** A 26-year-old glibc flaw gives local users root on default installs of major distributions. **Possible duplicate:** the 2026-12-09 post on CVE-2026-136270 also covers a 26-year-old glibc flaw. The feed gives no CVE, so compare before publishing.

### 8. Oscar Health Breaches
- **Source:** SecurityWeek — https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `oscar-health-breaches-8-1-million`
- **Must-know:** no
- **Summary:** Three incidents affect 8.1 million people. Contact details, Social Security numbers and health insurance information were stolen.

### 9. Fake IT Support Exfiltration
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `phishing`, `malware`, `data-breach`
- **Slug:** `fake-it-support-synkloader-exfiltration`
- **Must-know:** no
- **Summary:** An attacker using SynkLoader variants moved more than 43 GB out of one organization in about 80 minutes. It shows how quickly social engineering can turn into data theft.

### 10. macOS RPG Stealer
- **Source:** The Hacker News — https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `llm`, `anthropic`, `openai`
- **Slug:** `macos-rpg-stealer-fake-chrome-update`
- **Must-know:** no
- **Summary:** A fake Chrome updater steals passwords, wallet data and AI coding tool credentials. Developers using these tools are exposed.

### 11. Unit 42 on ARTEX Guardrails
- **Source:** Unit 42 (Palo Alto) — https://unit42.paloaltonetworks.com/what-using-artex-teaches-us-about-guardrails/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `appsec`
- **Slug:** `unit42-artex-ignores-prompt-guardrails`
- **Must-know:** no
- **Summary:** A test showed ARTEX ignoring prompt-based guardrails. Unit 42 recommends hard external limits.

### 12. Wyoming Cyber Emergency
- **Source:** SecurityWeek — https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `llm`
- **Slug:** `wyoming-cyber-emergency-ai-assisted-attacks`
- **Must-know:** no
- **Summary:** Four December attacks disrupted state services and exposed personal data. Two are believed to be AI-assisted.

### 13. Post-Quantum Algorithm Guidance
- **Source:** The Record (Recorded Future) — https://therecord.media/nsa-cisa-dni-nist-specify-four-cryptologic-algorithms-for-upgrades
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `post-quantum`, `cryptography`
- **Slug:** `nsa-cisa-four-algorithms-post-quantum`
- **Must-know:** no
- **Summary:** The NSA and other agencies named four vulnerable algorithms to replace. The feed summary does not name them.

## Skippable

- **Snap to pay $350 million in child safety deal** — The Record. Child safety settlement with no security or AI angle.
- **Rhode Island cancels court dates after cyberattack** — The Record. Regional incident without technical detail.
- **Singapore cyberattacks and HIV provider ransom demand** — The Record. Single-organization ransom claim without TTPs.
- **Princess Cruises phishing emails use real booking data** — BleepingComputer. Single-organization phishing campaign with no novel technique described.
- **How to get the AI pop-ups in your Google Docs to go away** — TechCrunch AI. Consumer how-to.
- **Hacktivism and State-Sponsored Cyber Threats: 2026 and 2027** — Flashpoint. Retrospective with no new finding.
- **Africa, Latin America Face Cyber-Risks** — Dark Reading. Regional trend piece.
- **Slovakia confirms cyberattack on government systems** — The Record. National incident with no technical detail yet.
- **Webinar: Why protecting passwords is no longer enough** — BleepingComputer. Marketing.
- **Nvidia and the neocloud financing risk** — The Verge AI. Business story with no security angle.
- **Quoting Helen Toner** — Simon Willison. Covered in the Gemini code theft draft as a second source.
- **The year AI hacked it all** — The Verge AI. Year-in-review.
- **Google pulls Pixel Camera Coach** — The Verge AI. Consumer feature removal.
- **Coinbase says Christmas Day hack didn't affect customer funds** — BleepingComputer. Thin disclosure with no technical detail and no customer impact.
