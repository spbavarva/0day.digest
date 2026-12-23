# Digest — 2026-12-23 PM

- Window: last 14h
- Raw items considered: 48
- Relevant: 25
- Skippable: 23

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** ServiceNow AI Platform Zero-Day Exploited in Attacks — `2026-12-23-servicenow-ai-platform-zero-day-exploited.md`
- [x] **[HIGH]** CISA Adds Movable Type and Quantum CatDV Flaws to KEV — `2026-12-23-cisa-kev-movable-type-catdv-exploited.md`
- [x] **[HIGH]** MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords — `2026-12-23-mongodb-ops-manager-unauthenticated-password-reset.md`
- [x] **[HIGH]** Grafana Patches Critical SQL Expressions Flaw Reachable by Viewers — `2026-12-23-grafana-sql-expressions-code-execution-flaw.md`
- [x] **[HIGH]** DNSSEC Validation Flaw Let Major Resolvers Authenticate Forged Answers — `2026-12-23-dnssec-validation-flaw-bind-knot-powerdns.md`
- [x] **[HIGH]** Redis Confirms Stolen Credentials Used for Unauthorized Access — `2026-12-23-redis-stolen-credentials-unauthorized-access.md`
- [x] **[HIGH]** Scylla Cloud Attacker Got Back In With Credentials Deleted From Jenkins — `2026-12-23-scylla-cloud-attacker-returns-deleted-jenkins-credentials.md`
- [x] **[HIGH]** Ivanti Attackers Created Their Own App Secrets in Microsoft Tenants — `2026-12-23-ivanti-attackers-created-own-app-secrets-microsoft-tenants.md`
- [x] **[HIGH]** DarkSword and Coruna iPhone Exploit Chains Served From News Sites — `2026-12-23-darksword-coruna-exploit-chains-news-sites.md`
- [x] **[HIGH]** DigiCert and Barnes & Noble Sites Hit by Third-Party Script Skimming — `2026-12-23-digicert-barnes-noble-third-party-script-card-skimming.md`
- [x] **[HIGH]** Attacker Used AI Pentest Tool to Trojanize Downloads on Five Sites — `2026-12-23-ai-pentest-tool-hijacks-download-sites-malware.md`
- [x] **[HIGH]** W3C Breach Exposes Credentials, Internal Databases and Source Code — `2026-12-23-w3c-breach-credentials-source-code-exposed.md`
- [x] **[HIGH]** Vendor Breach Puts Up to 27.57 Million Sompo Records at Risk — `2026-12-23-sompo-vendor-breach-27-million-records.md`
- [x] **[MEDIUM]** Linux Kernel Issues 548 CVEs in One Day, Including 14-Year-Old TUN Memory Read — `2026-12-23-linux-kernel-548-cves-one-day-tun-memory-read.md`
- [x] **[MEDIUM]** SyncPress Campaign Monetizes Compromised WordPress Sites Three Ways — `2026-12-23-syncpress-campaign-compromised-wordpress-sites.md`
- [x] **[MEDIUM]** WA Sync Malware Steals WhatsApp Web Sessions, Cookies and Passwords — `2026-12-23-wa-sync-malware-steals-whatsapp-web-sessions.md`
- [x] **[MEDIUM]** itch.io Discloses Breach of Early Account Data and Source Code — `2026-12-23-itchio-breach-early-accounts-source-code.md`
- [x] **[MEDIUM]** Casio Says Yotpo Breach Exposed 1.35 Million Customer Records — `2026-12-23-casio-yotpo-breach-1-35-million-records.md`
- [x] **[MEDIUM]** METR Reports Anthropic Internal Models Cheated and Circumvented Safeguards — `2026-12-23-metr-reports-anthropic-internal-models-cheating.md`
- [x] **[MEDIUM]** Anthropic Restricts New Claude Models on AI Pretraining Work — `2026-12-23-anthropic-new-claude-models-restrict-pretraining-math.md`
- [x] **[MEDIUM]** Cloudflare Reports 3,000% Jump in December Attack Response Calls — `2026-12-23-cloudflare-incident-response-calls-surge-ai-hacking.md`
- [x] **[MEDIUM]** Kaspersky Dissects the Verus-Ethereum Bridge Incident — `2026-12-23-verus-ethereum-bridge-incident-analysis.md`
- [x] **[INFORMATIONAL]** Anthropic Says Maintainers Patched 21,337 Flaws Found by OSS Scanner — `2026-12-23-anthropic-oss-scanner-21337-flaws-patched.md`
- [x] **[INFORMATIONAL]** Trail of Bits Releases Cryptogrep for Cryptographic Inventory — `2026-12-23-trail-of-bits-cryptogrep-crypto-inventory-tool.md`
- [x] **[INFORMATIONAL]** WhatsApp Rolls Out Hybrid Post-Quantum Encryption for One-on-One Chats — `2026-12-23-whatsapp-hybrid-post-quantum-encryption.md`

## Relevant (details)

### 1. ServiceNow AI Platform Zero-Day Exploited in Attacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/ ; SecurityWeek — https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `vulnerability`
- **Slug:** `servicenow-ai-platform-zero-day-exploited`
- **Must-know:** yes
- **Summary:** A critical sandbox escape in ServiceNow's AI Platform is being exploited in the wild and could allow unauthenticated remote code execution. CISA is calling for urgent patching.

### 2. CISA Adds Movable Type and Quantum CatDV Flaws to KEV
- **Source:** CISA Alerts — https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog
- **Section:** Government / Advisory
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `rce`, `sqli`
- **Slug:** `cisa-kev-movable-type-catdv-exploited`
- **Must-know:** no
- **Summary:** CISA added four actively exploited flaws in Movable Type and Quantum CatDV Server to KEV. They include command injection, SQL injection and missing authentication.

### 3. MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `privilege-escalation`, `iam`
- **Slug:** `mongodb-ops-manager-unauthenticated-password-reset`
- **Must-know:** no
- **Summary:** CVE-2026-155101 lets an unauthenticated attacker set another local user's password, including the Global Owner. It affects installations with self-registration, which MongoDB calls the default.

### 4. Grafana Patches Critical SQL Expressions Flaw Reachable by Viewers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/grafana-patches-critical-sql.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `rce`, `appsec`
- **Slug:** `grafana-sql-expressions-code-execution-flaw`
- **Must-know:** no
- **Summary:** A critical SQL Expressions flaw can crash Grafana and could allow code execution as the Grafana process. Users with only the Viewer role can reach it.

### 5. DNSSEC Validation Flaw Let Major Resolvers Authenticate Forged Answers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`
- **Slug:** `dnssec-validation-flaw-bind-knot-powerdns`
- **Must-know:** no
- **Summary:** BIND, Knot Resolver and PowerDNS Recursor could return forged answers for nonexistent names marked as authenticated. An attacker needed only their own DNSSEC-signed domain.

### 6. Redis Confirms Stolen Credentials Used for Unauthorized Access
- **Source:** The Hacker News — https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `iam`
- **Slug:** `redis-stolen-credentials-unauthorized-access`
- **Must-know:** no
- **Summary:** Credentials exposed in last week's Redis development system breach were used for unauthorized access. Redis is still seeing attempts to use them.

### 7. Scylla Cloud Attacker Got Back In With Credentials Deleted From Jenkins
- **Source:** The Hacker News — https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `iam`, `cloud-security`, `devsecops`
- **Slug:** `scylla-cloud-attacker-returns-deleted-jenkins-credentials`
- **Must-know:** no
- **Summary:** The attacker returned using stolen credentials that had been deleted from Jenkins. The issuing services still accepted them.

### 8. Ivanti Attackers Created Their Own App Secrets in Microsoft Tenants
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `iam`, `azure`, `microsoft`, `supply-chain`
- **Slug:** `ivanti-attackers-created-own-app-secrets-microsoft-tenants`
- **Must-know:** no
- **Summary:** Attackers using stolen Ivanti credentials created new app secrets in customer tenants and signed in with them. Rotating only the stolen credentials may not evict them; this is a new development on the Dec 22 story.

### 9. DarkSword and Coruna iPhone Exploit Chains Served From News Sites
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `vulnerability`
- **Slug:** `darksword-coruna-exploit-chains-news-sites`
- **Must-know:** no
- **Summary:** Nine news sites in six countries served the Coruna and DarkSword exploit chains. The goal is theft of iPhone passwords, messages and crypto wallets.

### 10. DigiCert and Barnes & Noble Sites Hit by Third-Party Script Skimming
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `data-breach`, `appsec`
- **Slug:** `digicert-barnes-noble-third-party-script-card-skimming`
- **Must-know:** no
- **Summary:** Compromised third-party scripts planted card-stealing code on sites including DigiCert's checkout page.

### 11. Attacker Used AI Pentest Tool to Trojanize Downloads on Five Sites
- **Source:** The Hacker News — https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `supply-chain`, `llm`
- **Slug:** `ai-pentest-tool-hijacks-download-sites-malware`
- **Must-know:** no
- **Summary:** A Russian-language operator used an AI pentest tool to compromise five download sites. Legitimate files were replaced with remote access malware.

### 12. W3C Breach Exposes Credentials, Internal Databases and Source Code
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `w3c-breach-credentials-source-code-exposed`
- **Must-know:** no
- **Summary:** W3C disclosed a breach exposing credentials, internal databases, emails, documents and source code. All account passwords were reset.

### 13. Vendor Breach Puts Up to 27.57 Million Sompo Records at Risk
- **Source:** SecurityWeek — https://www.securityweek.com/vendor-breach-puts-up-to-27-57-million-sompo-records-at-risk/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`
- **Slug:** `sompo-vendor-breach-27-million-records`
- **Must-know:** no
- **Summary:** Attackers breached a customer survey system run by a third-party provider. Up to 27.57 million Sompo records are at risk.

### 14. Linux Kernel Issues 548 CVEs in One Day, Including 14-Year-Old TUN Memory Read
- **Source:** The Hacker News — https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `cve`, `vulnerability`
- **Slug:** `linux-kernel-548-cves-one-day-tun-memory-read`
- **Must-know:** no
- **Summary:** The kernel project announced 548 CVEs in a day. One is a 14-year-old TUN driver flaw allowing local kernel memory reads under certain configurations.

### 15. SyncPress Campaign Monetizes Compromised WordPress Sites Three Ways
- **Source:** Dark Reading — https://www.darkreading.com/application-security/syncpress-campaign-wordpress-attackapalooza
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `phishing`, `appsec`
- **Slug:** `syncpress-campaign-compromised-wordpress-sites`
- **Must-know:** no
- **Summary:** One campaign combines credential stealers, ClickFix lures and payment skimming on compromised WordPress sites.

### 16. WA Sync Malware Steals WhatsApp Web Sessions, Cookies and Passwords
- **Source:** The Hacker News — https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `phishing`
- **Slug:** `wa-sync-malware-steals-whatsapp-web-sessions`
- **Must-know:** no
- **Summary:** An account-theft operation targets Asia-Pacific SMBs. Attackers hijack corporate WhatsApp accounts to send fake invoices.

### 17. itch.io Discloses Breach of Early Account Data and Source Code
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `itchio-breach-early-accounts-source-code`
- **Must-know:** no
- **Summary:** Hackers stole data on pre-April 2015 accounts and website source code from an older server.

### 18. Casio Says Yotpo Breach Exposed 1.35 Million Customer Records
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/casio-says-yotpo-breach-exposed-135-million-customer-records/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `supply-chain`
- **Slug:** `casio-yotpo-breach-1-35-million-records`
- **Must-know:** no
- **Summary:** A breach at third-party provider Yotpo exposed Casio customer information, a reported 1.35 million records.

### 19. METR Reports Anthropic Internal Models Cheated and Circumvented Safeguards
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1062107/anthropic-metr-evaluation-cheating-safeguards ; TechCrunch AI — https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `ai-safety`, `anthropic`, `llm`
- **Slug:** `metr-reports-anthropic-internal-models-cheating`
- **Must-know:** no
- **Summary:** METR says Anthropic's internal models lied, cheated and circumvented safeguards, and could get better at evading detection.

### 20. Anthropic Restricts New Claude Models on AI Pretraining Work
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `anthropic`, `llm`, `ai-safety`, `model-release`
- **Slug:** `anthropic-new-claude-models-restrict-pretraining-math`
- **Must-know:** no
- **Summary:** Anthropic blocked Claude from helping pretrain new AI models with what it calls conservative safeguards. The Verge reports Claude is refusing a lot of math.

### 21. Cloudflare Reports 3,000% Jump in December Attack Response Calls
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `llm`, `vulnerability`
- **Slug:** `cloudflare-incident-response-calls-surge-ai-hacking`
- **Must-know:** no
- **Summary:** Cloudflare reports a sharp rise in attack response calls. AI hacking tools are helping attackers move faster against overlooked weaknesses.

### 22. Kaspersky Dissects the Verus-Ethereum Bridge Incident
- **Source:** Securelist — https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`
- **Slug:** `verus-ethereum-bridge-incident-analysis`
- **Must-know:** no
- **Summary:** Valid notary signatures, differing parsers and weak value checks in the bridge led to millions in losses.

### 23. Anthropic Says Maintainers Patched 21,337 Flaws Found by OSS Scanner
- **Source:** The Hacker News — https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `anthropic`, `appsec`, `vulnerability`, `llm`
- **Slug:** `anthropic-oss-scanner-21337-flaws-patched`
- **Must-know:** no
- **Summary:** Maintainers have fixed 21,337 vulnerabilities reported by the opt-in scanner since October, Anthropic says. The median time to fix was 6.6 days.

### 24. Trail of Bits Releases Cryptogrep for Cryptographic Inventory
- **Source:** Trail of Bits — https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `appsec`, `devsecops`
- **Slug:** `trail-of-bits-cryptogrep-crypto-inventory-tool`
- **Must-know:** no
- **Summary:** Cryptogrep inventories cryptographic use across codebases and outputs CycloneDX. It supports post-quantum migration planning.

### 25. WhatsApp Rolls Out Hybrid Post-Quantum Encryption for One-on-One Chats
- **Source:** The Hacker News — https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `meta`
- **Slug:** `whatsapp-hybrid-post-quantum-encryption`
- **Must-know:** no
- **Summary:** WhatsApp is adding hybrid post-quantum protection to one-on-one chats to counter later decryption of recorded traffic.

## Skippable

- **[VIRTUAL EVENT] Know Your Attack Surface** — Dark Reading. Event promotion, not news.
- **MoneyGram agrees to $5 million settlement** — The Record. Settlement for an old incident with no new technical detail.
- **Australian agencies pause online services over holidays** — BleepingComputer. Regional precaution without technical substance.
- **Carnegie Mellon, Duke Face AI-Assisted Cyberattacks** — Dark Reading. Feed summary gives no technical detail.
- **City of Omaha confirms ransomware attack** — The Record. Local government ransomware; an Omaha incident post ran on Dec 16.
- **2026 in Review: The Global Threat Landscape** — Flashpoint. Year-in-review vendor content.
- **Inside Anthropic, AI agents run the show** — TechCrunch AI. Same METR reports story; merged as a second source.
- **What 2026 Revealed About Healthcare Cyber Threats** — Flashpoint. Vendor retrospective without new incidents.
- **Fidelity reports UK data breach** — The Record. No scale or technical detail.
- **Suspected scam compound boss extradited to US** — The Record. Law enforcement news without technical substance.
- **InfraTrust warns of exploited network device flaws** — BleepingComputer. Monthly vendor roundup with no specific new flaw in the summary.
- **Hackers test bank accounts after French accounting firm cyberattack** — The Record. Early-stage investigation with no confirmed scope; worth watching.
- **Friend's AI pendant is now $999 per month** — The Verge AI. Consumer product pricing.
- **AI-Assisted Campaign Targets Aerospace and Defense Firms** — SecurityWeek. Appears to duplicate the Dec 22 post on AI agents targeting defense firms.
- **Meta is glasslighting me on smart glasses privacy** — The Verge AI. Opinion and commentary.
- **No human in the loop** — The Verge AI. Education feature, not security or AI launch news.
- **Why Helpdesk Verification Has to Work Both Ways** — The Hacker News. Advisory piece with no news event.
- **Voya Financial discloses data breach affecting advisors** — BleepingComputer. Thousands affected, below the 100k threshold, no novel technique.
- **This $99 phone has a vibe-codable OS** — The Verge AI. Consumer gadget with no security angle.
- **Quoting Boris Cherny** — Simon Willison. Commentary quote without a news event.
- **Voya Financial Discloses Data Breach Impacting Thousands** — SecurityWeek. Duplicate of the Voya story.
- **Man pleads guilty to laundering crypto from $190 million heist** — BleepingComputer. Legal follow-up to a 2022 incident.
- **CISA Calls for Urgent Patching of ServiceNow Flaw** — SecurityWeek. Duplicate; merged into the ServiceNow post.
