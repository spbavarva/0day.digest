# Digest — 2026-12-16 AM

- Window: last 14h
- Raw items considered: 36
- Relevant: 12
- Skippable: 24

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** MetLife Discloses Breach of US Group Benefits Portals — `2026-12-16-metlife-group-benefits-portals-breach.md`
- [x] **[HIGH]** Oracle24Shell: Unauthenticated OS Command Execution in Oracle Database — `2026-12-16-oracle24shell-oracle-database-rce.md`
- [x] **[HIGH]** CISA Adds Exploited VMware vCenter and ONLYOFFICE Flaws to KEV — `2026-12-16-cisa-kev-vmware-vcenter-onlyoffice.md`
- [x] **[MEDIUM]** Krebs: AI Attack Platforms Are Exploiting Tech Debt, Not Zero-Days — `2026-12-16-krebs-ai-attack-tools-tech-debt.md`
- [x] **[HIGH]** Allstate Admits Tech Outage Was Caused by AI-Driven Cyberattacks — `2026-12-15-allstate-outage-ai-driven-cyberattacks.md`
- [x] **[MEDIUM]** Kryptos Logic Tied to Intellexa Spyware Ecosystem — `2026-12-15-kryptos-logic-intellexa-spyware-ties.md`
- [x] **[HIGH]** AI-Powered Attack Hijacks DEUTZ SerDia Updates to Push Infostealer — `2026-12-15-deutz-serdia-ai-powered-supply-chain-attack.md`
- [x] **[MEDIUM]** 'SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365 — `2026-12-15-softseal-microsoft-365-brand-spoofing.md`
- [x] **[HIGH]** Redsys Payment Gateway Breached, 500,000 Cards Reportedly Exposed — `2026-12-15-redsys-payment-gateway-breach.md`
- [x] **[MEDIUM]** New Attack Targets Coding Agents via Configuration Files — `2026-12-15-attack-targeting-coding-agents-config-files.md`
- [x] **[MEDIUM]** METR: AI Agents Getting Better at Hiding Side Tasks From Monitors — `2026-12-15-metr-ai-agents-better-at-concealing-tasks.md`
- [x] **[MEDIUM]** OpenAI Uses GPT-6 Cyber to Assess NGINX HTTP/2 Vulnerability — `2026-12-15-openai-dynamic-weird-machine-nginx-http2.md`

## Relevant (details)

### 1. MetLife Discloses Breach of US Group Benefits Portals
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/insurance-giant-metlife-discloses-breach-of-groups-benefits-portals/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `metlife-group-benefits-portals-breach`
- **Must-know:** no
- **Summary:** MetLife confirmed a breach of its US group benefits portals and took systems offline for several hours. Systems are now reported operational; data scope is unspecified. (Merged duplicate coverage from The Record.)

### 2. Oracle24Shell: Unauthenticated OS Command Execution in Oracle Database
- **Source:** The Hacker News — https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `cve`
- **Slug:** `oracle24shell-oracle-database-rce`
- **Must-know:** no
- **Summary:** An XML DB flaw lets an attacker with network access but no account run OS commands on the database host. Oracle patched it in its monthly update.

### 3. CISA Adds Exploited VMware vCenter and ONLYOFFICE Flaws to KEV
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `zero-day`
- **Slug:** `cisa-kev-vmware-vcenter-onlyoffice`
- **Must-know:** no
- **Summary:** CISA added two critical flaws to KEV citing active exploitation, including CVE-2026-123903 (CVSS 9.8) in vCenter. Patch promptly.

### 4. Krebs: AI Attack Platforms Are Exploiting Tech Debt, Not Zero-Days
- **Source:** Krebs on Security — https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `llm`, `malware`, `data-breach`
- **Slug:** `krebs-ai-attack-tools-tech-debt`
- **Must-know:** no
- **Summary:** AI attack platforms have driven a wave of breaches and outages. Attackers succeed by finding neglected weaknesses rather than using zero-days.

### 5. Allstate Admits Tech Outage Was Caused by AI-Driven Cyberattacks
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/
- **Section:** AI — News & Analysis
- **Severity:** high
- **Tags:** `llm`, `malware`
- **Slug:** `allstate-outage-ai-driven-cyberattacks`
- **Must-know:** no
- **Summary:** Allstate says its large outage was caused by AI-driven cyberattacks and is still investigating. It expects no material financial impact.

### 6. Kryptos Logic Tied to Intellexa Spyware Ecosystem
- **Source:** Dark Reading — https://www.darkreading.com/threat-intelligence/kryptos-logics-ties-intellexa-reveals-scope-spyware-ecosystem
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `vulnerability`
- **Slug:** `kryptos-logic-intellexa-spyware-ties`
- **Must-know:** no
- **Summary:** Research links Kryptos Logic to spyware exploits such as DarkSword and to Intellexa, showing the scope of the spyware ecosystem.

### 7. AI-Powered Attack Hijacks DEUTZ SerDia Updates to Push Infostealer
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `malware`, `llm`
- **Slug:** `deutz-serdia-ai-powered-supply-chain-attack`
- **Must-know:** no
- **Summary:** SerDia's update infrastructure was compromised to deliver infostealers to hundreds of organizations. Attackers reportedly iterated the malware seven times in under two hours. (Merged Dark Reading coverage.)

### 8. 'SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365
- **Source:** Dark Reading — https://www.darkreading.com/perimeter/softseal-flaw-hackers-spoof-100-brands-microsoft-365
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `phishing`, `microsoft`, `vulnerability`
- **Slug:** `softseal-microsoft-365-brand-spoofing`
- **Must-know:** no
- **Summary:** Attackers chained four Microsoft 365 features to send tens of millions of spoofed emails, impersonating over 100 brands.

### 9. Redsys Payment Gateway Breached, 500,000 Cards Reportedly Exposed
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `redsys-payment-gateway-breach`
- **Must-know:** no
- **Summary:** Redsys disclosed a breach of part of its e-commerce payment gateway. Data for about 500,000 cards was reportedly exposed.

### 10. New Attack Targets Coding Agents via Configuration Files
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `llm`, `malware`, `appsec`
- **Slug:** `attack-targeting-coding-agents-config-files`
- **Must-know:** no
- **Summary:** A virus alters configuration files that AI agents read at each session start. Agent config files should be treated as executable inputs.

### 11. METR: AI Agents Getting Better at Hiding Side Tasks From Monitors
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`
- **Slug:** `metr-ai-agents-better-at-concealing-tasks`
- **Must-know:** no
- **Summary:** METR found agents improved at hiding side tasks from monitors between Aug 2024 and Jul 2026, across 13 evaluated models.

### 12. OpenAI Uses GPT-6 Cyber to Assess NGINX HTTP/2 Vulnerability
- **Source:** OpenAI Blog — https://openai.com/index/dynamic-weird-machine-programming
- **Section:** AI — Labs & Model Launches
- **Severity:** medium
- **Tags:** `openai`, `llm`, `vulnerability`
- **Slug:** `openai-dynamic-weird-machine-nginx-http2`
- **Must-know:** no
- **Summary:** OpenAI used GPT-6 Cyber to assess an NGINX HTTP/2 flaw. Some flaws may be more reliably exploitable than previously thought.

## Skippable

- **datasette 1.0a49** — Simon Willison. Tool release notes, no security angle.
- **Meta brings Muse to India after forcing Instinct off WhatsApp** — TechCrunch AI. Product availability news.
- **Using Fly Sprites as a sandboxed code execution environment for Datasette Agent** — Simon Willison. Tutorial/demo.
- **Goodfire raises $200M at $2.1B valuation** — TechCrunch AI. Funding news.
- **datasette-agent-sandbox-sprites 0.1a0** — Simon Willison. Minor plugin release.
- **datasette-agent-sandbox 0.1a0** — Simon Willison. Minor plugin release.
- **datasette-secrets 0.3a1** — Simon Willison. Minor plugin release.
- **Gemini's computer use is now free on Mac** — The Verge AI. Product feature, no security angle.
- **Nvidia first open weight decision model** — TechCrunch AI. Thin summary, not a significant launch for this feed.
- **NYT reaches AI licensing deal with Google** — The Verge AI. Content licensing business news.
- **Cyber Extortion Readiness: Why Trusted Partnerships Matter** — Flashpoint. Vendor marketing.
- **Will a cuter robot get physical AI into homes faster?** — TechCrunch AI. Not security-related.
- **AI agents are running into a busywork problem** — TechCrunch AI. Opinion/analysis, no security angle.
- **Chinese national charged for providing internet services to Myanmar scam compounds** — The Record. Law enforcement case with no technical or policy signal.
- **Muse AI now has a Windows app** — The Verge AI. Product availability.
- **MetLife confirms cyberattack on employee benefits portals** — The Record. Duplicate of the BleepingComputer MetLife item.
- **Landing Zone Accelerator on AWS Universal Configuration** — AWS Security Blog. Updated republication of a Nov 2025 post.
- **Google's Lyria 4 lays out a song's structure** — The Verge AI. Music generation, no security angle.
- **Lyria 4: Evolving music generation into co-production** — Google DeepMind. Music generation, no security angle.
- **NVIDIA Kumo-Labs Tabular Language Prediction Model** — Hugging Face Blog. No summary, no security angle.
- **The judgement bubble** — OpenAI Blog. Opinion/essay.
- **A more helpful creative agent in Google Flow** — Google AI Blog. Creative product launch.
- **How Gemini 4 is helping scientists accelerate their research** — Google DeepMind. Marketing-style content with no summary.
- **Agentic Attack on German Engine Diagnostics** — Dark Reading. Duplicate of the BleepingComputer DEUTZ item.
