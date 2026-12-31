# Digest — 2026-12-31 PM

- Window: last 14h
- Raw items considered: 20
- Relevant: 10
- Skippable: 10

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** CISA Adds 8 Exploited Trellix HX, VMware vCenter and PaperCut Flaws to KEV — `2026-12-31-cisa-kev-trellix-vcenter-papercut.md`
- [x] **[HIGH]** GitHub Fixes Flaw That Could Compromise Actions Workflows — `2026-12-31-github-actions-workflow-compromise-flaw.md`
- [x] **[HIGH]** AI-Assisted Operation Abused HaloPSA Ticket API Before Halo2Shell Disclosure — `2026-12-31-halopsa-ai-assisted-ticket-api-abuse.md`
- [x] **[HIGH]** NIST Deprecates P-256 and Ed25519, Sets 2027 Cutoff After AI Discoveries — `2026-12-31-nist-deprecates-p256-ed25519-2027.md`
- [x] **[HIGH]** Vim Flaw Lets Crafted Text Files Run Commands When Opened — `2026-12-31-vim-crafted-file-command-execution.md`
- [x] **[MEDIUM]** Zoho Confirms Customer Data Theft After Two Employee Accounts Were Hijacked — `2026-12-31-zoho-customer-data-social-engineering.md`
- [x] **[MEDIUM]** Anthropic Blocked Attack Similar to the One Behind Google's Gemini 4 Code Theft — `2026-12-31-anthropic-blocks-attack-similar-to-gemini-4-theft.md`
- [x] **[MEDIUM]** France Takes State Websites Offline Amid Unprecedented Hacking Wave — `2026-12-31-france-state-websites-offline-hacks.md`
- [x] **[MEDIUM]** 18 European Banks Restrict Online Services as Cyberattacks Surge — `2026-12-31-european-banks-restrict-online-services.md`
- [x] **[INFORMATIONAL]** Google Brings Post-Quantum TLS to Android 12 and Newer — `2026-12-31-android-post-quantum-tls-rollout.md`

## Relevant (details)

### 1. CISA Adds 8 Exploited Trellix HX, VMware vCenter and PaperCut Flaws to KEV
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html; SecurityWeek — https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `rce`
- **Slug:** `cisa-kev-trellix-vcenter-papercut`
- **Must-know:** no
- **Summary:** CISA added eight actively exploited flaws in Trellix HX Console, VMware vCenter, and PaperCut NG/MF to the KEV catalog. SecurityWeek reports exploited vCenter command injection CVE-2026-149566, the third vCenter flaw flagged in two months.

### 2. GitHub Fixes Flaw That Could Compromise Actions Workflows
- **Source:** The Hacker News — https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `github`, `supply-chain`, `devsecops`, `vulnerability`
- **Slug:** `github-actions-workflow-compromise-flaw`
- **Must-know:** no
- **Summary:** GitHub acted on a potential security issue that could have let a threat actor compromise certain Actions workflows, temporarily disrupting Actions. It matters because of the CI/CD supply chain exposure.

### 3. AI-Assisted Operation Abused HaloPSA Ticket API Before Halo2Shell Disclosure
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `llm`, `appsec`
- **Slug:** `halopsa-ai-assisted-ticket-api-abuse`
- **Must-know:** no
- **Summary:** An AI-assisted operation abused HaloPSA's anonymous ticket creation 24 days before Halo2Shell details became public. It used Numa, an agent harness assessed to be run by a Russian-speaking operator.

### 4. NIST Deprecates P-256 and Ed25519, Sets 2027 Cutoff After AI Discoveries
- **Source:** The Hacker News — https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html; SecurityWeek — https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `llm`, `appsec`
- **Slug:** `nist-deprecates-p256-ed25519-2027`
- **Must-know:** no
- **Summary:** NIST will disallow P-256 and Ed25519 for new signatures and key establishment after December 31, 2027. US agencies also flag DSA, old Diffie-Hellman groups, and pairing-based cryptography for immediate attention.

### 5. Vim Flaw Lets Crafted Text Files Run Commands When Opened
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/vim-flaw-lets-a-crafted-text-file-run-commands-when-opened/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `rce`
- **Slug:** `vim-crafted-file-command-execution`
- **Must-know:** no
- **Summary:** A Vim vulnerability allows arbitrary OS command execution when a user opens a crafted text file. It affects Linux and other Unix-like systems, including macOS.

### 6. Zoho Confirms Customer Data Theft After Two Employee Accounts Were Hijacked
- **Source:** The Hacker News — https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html; BleepingComputer — https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `social-engineering`, `iam`
- **Slug:** `zoho-customer-data-social-engineering`
- **Must-know:** no
- **Summary:** Attackers socially engineered two Zoho employees and copied information from the customer records system. Zoho says no credentials, payment data, or customer business data were involved.

### 7. Anthropic Blocked Attack Similar to the One Behind Google's Gemini 4 Code Theft
- **Source:** The Hacker News — https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `anthropic`, `google`, `data-breach`
- **Slug:** `anthropic-blocks-attack-similar-to-gemini-4-theft`
- **Must-know:** no
- **Summary:** Anthropic detected and blocked breach attempts similar to an incident Google disclosed this week, Reuters reported via a person familiar. There is no evidence of material impact.

### 8. France Takes State Websites Offline Amid Unprecedented Hacking Wave
- **Source:** The Record — https://therecord.media/france-cyberattacks-website-offline
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `france-state-websites-offline-hacks`
- **Must-know:** no
- **Summary:** France took its tax website offline and suspended driver's license applications after a cyber intrusion. The Prime Minister warned of an unprecedented wave of attacks disrupting public services.

### 9. 18 European Banks Restrict Online Services as Cyberattacks Surge
- **Source:** The Record — https://therecord.media/european-banks-shut-online-services-amid-ai-fears
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `ai-safety`
- **Slug:** `european-banks-restrict-online-services`
- **Must-know:** no
- **Summary:** At least 18 banks in six countries restricted online services over two weeks, some after breaches and others as a precaution. Concern is growing about AI-enabled attacks on the financial sector.

### 10. Google Brings Post-Quantum TLS to Android 12 and Newer
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `google`, `appsec`
- **Slug:** `android-post-quantum-tls-rollout`
- **Must-know:** no
- **Summary:** Google is making hybrid X25519MLKEM768 the preferred TLS 1.3 key exchange on supported Android 12+ devices. This prepares Android traffic for future quantum attacks.

## Skippable

- **Zoho confirms data breach after hackers compromise employee accounts** — BleepingComputer. Duplicate coverage; added as a source on the Zoho post.
- **Zoho Customer Data Exfiltrated in Social Engineering Attack** — SecurityWeek. Duplicate coverage of the Zoho breach.
- **Third VMware vCenter Flaw Flagged as Exploited in Two Months** — SecurityWeek. Folded into the CISA KEV post as a second source.
- **US Government Names Crypto Algorithms at Risk From AI Discoveries** — SecurityWeek. Folded into the NIST post as a second source.
- **Italian luxury brand Brunello Cucinelli confirms data theft, ransom demand** — The Record. Ransom victim disclosure with no TTPs or IOCs.
- **Spanish soccer federation hit by cyberattack ahead of winter transfer window** — The Record. Single-organization incident without technical detail.
- **Your Quote-to-Cash System Is the Worst Place to Learn Agentic AI Security** — Dark Reading. Opinion piece; the feed gave no summary.
- **The Good News: Cybersecurity's Bright Spots in 2026** — Dark Reading. Year-end retrospective with no new news.
- **2026's biggest power play** — The Verge AI. AI data center energy feature with no security angle.
- **In Other News: Anthropic Foils Cyberattacks, $100K Starlink Hack, Linux Backdoor** — SecurityWeek. Roundup with only headline mentions; its ZeroTier suspected zero-day item may merit a manual look.
