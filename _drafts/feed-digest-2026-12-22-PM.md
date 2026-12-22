# Digest — 2026-12-22 PM

- Window: last 14h
- Raw items considered: 25
- Relevant: 12
- Skippable: 13

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** PyMilvus 3.0.6 on PyPI Shipped With a Credential Stealer — `2026-12-22-pymilvus-pypi-credential-stealer.md`
- [x] **[HIGH]** CISA Adds Exploited ServiceNow AI Platform Flaw to KEV Catalog — `2026-12-22-servicenow-ai-platform-cve-2026-138442-kev.md`
- [x] **[HIGH]** Zero-Click RCE Chain Found in Google Messages — `2026-12-22-google-messages-zero-click-rce-chain.md`
- [x] **[HIGH]** W3C Breached Through HTML Validator Flaw, Password Hashes Stolen — `2026-12-22-w3c-breach-html-validator-flaw.md`
- [x] **[HIGH]** Yazio Breach Exposes Data of 26.5 Million Users — `2026-12-22-yazio-breach-26-5-million-users.md`
- [x] **[MEDIUM]** Hackers Breach Dicker Data's Microsoft Cloud Partner Environments — `2026-12-22-dicker-data-microsoft-csp-breach.md`
- [x] **[MEDIUM]** USPS Confirms Cyberattack After Extortion Group Claims Data Theft — `2026-12-22-usps-cyberattack-the-cabal.md`
- [x] **[MEDIUM]** Vercel Removes 9,100 Malicious AI Agent Skills From skills.sh — `2026-12-22-vercel-removes-9100-malicious-ai-skills.md`
- [x] **[INFORMATIONAL]** AI Labs' Cryptanalysis Restrictions Draw Cryptographer Backlash — `2026-12-22-ai-lab-cryptanalysis-restrictions-backlash.md`
- [x] **[INFORMATIONAL]** OpenAI Details How Safety Cases Gate Training Runs — `2026-12-22-openai-safety-cases-update.md`
- [x] **[INFORMATIONAL]** OpenAI Updates ChatGPT for Financial Services With GPT-6.3 Astra — `2026-12-22-chatgpt-financial-services-gpt-6-3-astra.md`
- [x] **[INFORMATIONAL]** AWS Details New Architecture for Continuum Penetration Testing — `2026-12-22-aws-continuum-penetration-testing-architecture.md`

## Relevant (details)

### 1. PyMilvus 3.0.6 on PyPI Shipped With a Credential Stealer
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `pypi`, `malware`, `cloud-security`
- **Slug:** `pymilvus-pypi-credential-stealer`
- **Must-know:** no
- **Summary:** The official Milvus Python SDK shipped a buggy credential stealer in version 3.0.6 through the project's own release pipeline. It targets cloud and AI developer credentials.

### 2. CISA Adds Exploited ServiceNow AI Platform Flaw to KEV Catalog
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog
- **Section:** Government / Advisory
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `zero-day`
- **Slug:** `servicenow-ai-platform-cve-2026-138442-kev`
- **Must-know:** no
- **Summary:** CISA listed CVE-2026-138442, an unsafe reflection flaw in the ServiceNow AI Platform, as actively exploited. The same alert covers the Apple flaw CVE-2026-145459, which already has a post.

### 3. Zero-Click RCE Chain Found in Google Messages
- **Source:** Dark Reading — https://www.darkreading.com/mobile-security/zero-click-rce-chain-devices-takeover-google-messages
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `google`
- **Slug:** `google-messages-zero-click-rce-chain`
- **Must-know:** no
- **Summary:** A researcher chained a path traversal flaw with other Google Messages issues into remote code execution with no user interaction. The feed summary does not say whether it has been patched.

### 4. W3C Breached Through HTML Validator Flaw, Password Hashes Stolen
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `vulnerability`, `appsec`
- **Slug:** `w3c-breach-html-validator-flaw`
- **Must-know:** no
- **Summary:** An attacker entered W3C's network through its public HTML validator and copied hashed account passwords. W3C has reset every account password.

### 5. Yazio Breach Exposes Data of 26.5 Million Users
- **Source:** SecurityWeek — https://www.securityweek.com/hackers-accessed-data-of-26-5-million-yazio-users/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `yazio-breach-26-5-million-users`
- **Must-know:** no
- **Summary:** Hackers breached Yazio's internal systems and accessed data on 26.5 million users. Names, email addresses, and nutrition and fitness profiles were exposed.

### 6. Hackers Breach Dicker Data's Microsoft Cloud Partner Environments
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `supply-chain`, `microsoft`, `cloud-security`
- **Slug:** `dicker-data-microsoft-csp-breach`
- **Must-know:** no
- **Summary:** The Australian distributor confirmed hackers breached its Microsoft CSP management environments. Several tenancies were accessed.

### 7. USPS Confirms Cyberattack After Extortion Group Claims Data Theft
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/usps-confirms-cyberattack-after-the-cabal-claims-data-theft/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `ransomware`
- **Slug:** `usps-cyberattack-the-cabal`
- **Must-know:** no
- **Summary:** USPS confirmed an incident after a group called The Cabal claimed to have stolen customer, employee and financial data. The scope of any theft is not confirmed in the feed.

### 8. Vercel Removes 9,100 Malicious AI Agent Skills From skills.sh
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `supply-chain`, `malware`, `llm`
- **Slug:** `vercel-removes-9100-malicious-ai-skills`
- **Must-know:** no
- **Summary:** Vercel removed 9,100 malicious skills that delivered Windows credential-stealing malware. This is a follow-up to the Dec 21 post on the skills.sh campaign.

### 9. AI Labs' Cryptanalysis Restrictions Draw Cryptographer Backlash
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-safety`, `llm`, `anthropic`, `openai`
- **Slug:** `ai-lab-cryptanalysis-restrictions-backlash`
- **Must-know:** no
- **Summary:** New cryptanalysis restrictions from major AI labs have angered American cryptographers. Many see it as another round in the fight over who controls encryption.

### 10. OpenAI Details How Safety Cases Gate Training Runs
- **Source:** OpenAI Blog — https://openai.com/index/openai-safety-cases-update
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `openai`, `ai-safety`, `llm`
- **Slug:** `openai-safety-cases-update`
- **Must-know:** no
- **Summary:** OpenAI explained how it uses safety cases to decide when to start or pause a training run. Teams assess alignment, containment and monitoring.

### 11. OpenAI Updates ChatGPT for Financial Services With GPT-6.3 Astra
- **Source:** OpenAI Blog — https://openai.com/index/chatgpt-financial-services-updates
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `openai`, `model-release`, `ai-launch`, `llm`
- **Slug:** `chatgpt-financial-services-gpt-6-3-astra`
- **Must-know:** no
- **Summary:** ChatGPT for Financial Services now uses GPT-6.3 Astra. OpenAI cites stronger financial reasoning, better search, screening tools and more data.

### 12. AWS Details New Architecture for Continuum Penetration Testing
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing/
- **Section:** Cloud Security & Infrastructure
- **Severity:** informational
- **Tags:** `aws`, `appsec`, `cloud-security`, `llm`
- **Slug:** `aws-continuum-penetration-testing-architecture`
- **Must-know:** no
- **Summary:** AWS described how its automated penetration testing service maps applications and tests role boundary crossings. It is designed to report findings only after validation.

## Skippable

- **Friend's AI pendant now does errands — for a whopping $999 a month** — TechCrunch AI. Consumer AI gadget pricing news with no security angle.
- **AI agents are asking questions about their consciousness** — TechCrunch AI. Commentary with no concrete security or safety incident.
- **Mathematicians challenge OpenAI to show its receipts** — The Verge AI. Dispute over math research claims with no security angle.
- **Fall 2026 SOC 1, 2, and 3 reports are now available with 188 services in scope** — AWS Security Blog. Routine compliance announcement.
- **Guitar Center says 4.3 million had payment card info stolen during Black Friday breach** — The Record. Duplicate of the Dec 21 Guitar Center post.
- **German police investigate teen behind AI-built Prime Market drug platform** — BleepingComputer. Drug market law enforcement story with little technical substance on the AI use.
- **FTC sues Roblox, alleging it failed to protect children from predators** — The Record. Child safety litigation outside the AI and security scope.
- **UK Labour Party confirms member data 'accessed' in cyber incident** — The Record. Single-organization breach with no technical detail or scale.
- **New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA** — The Hacker News. Individual AitM phishing kit, and the summary shows no novel technique.
- **Cognition brings its AI coding agent Devin to iPhone and iPad** — TechCrunch AI. Mobile client release for an existing tool.
- **UK PM tells ministers to move faster on cyber defense as AI risk accelerates** — The Record. Political statement with no concrete policy action.
- **Have your Muse talk to my Muse, and we'll get something on the calendar** — TechCrunch AI. Consumer social feature vision with no security angle.
- **USPS says it contained cyberattack after finding suspicious activity on servers** — The Record. Duplicate, added as a second source on the USPS post.
