# Digest — 2026-12-23 PM

- Window: last 14h
- Raw items considered: 24
- Relevant: 14
- Skippable: 10

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** ServiceNow AI Platform Zero-Day Exploited in Attacks — `2026-12-23-servicenow-ai-platform-zero-day-exploited.md`
- [x] **[HIGH]** Ivanti Breach Attackers Created Their Own App Secrets in Microsoft Tenants — `2026-12-23-ivanti-attackers-created-app-secrets-in-microsoft-tenants.md`
- [x] **[HIGH]** Redis Confirms Stolen Credentials Were Used for Unauthorized Access — `2026-12-23-redis-confirms-stolen-credentials-used-for-unauthorized-access.md`
- [x] **[HIGH]** Scylla Cloud Attacker Got Back In With Credentials Already Deleted From Jenkins — `2026-12-23-scylla-attacker-returned-with-credentials-deleted-from-jenkins.md`
- [x] **[HIGH]** DNSSEC Flaw Let Attackers Forge Authenticated Answers in BIND, Knot and PowerDNS — `2026-12-23-dnssec-flaw-forged-answers-bind-knot-powerdns.md`
- [x] **[HIGH]** Critical Trellix HX Flaws Linked to Zero-Day Attacks — `2026-12-23-trellix-hx-critical-flaws-linked-to-zero-day-attacks.md`
- [x] **[HIGH]** News Sites Serve DarkSword and Coruna Exploit Chains Targeting iPhones — `2026-12-23-darksword-coruna-exploit-chains-served-on-news-sites.md`
- [x] **[HIGH]** Vendor Breach Puts Up to 27.57 Million Sompo Records at Risk — `2026-12-23-sompo-vendor-breach-27-million-records-at-risk.md`
- [x] **[HIGH]** AI-Assisted Campaign Targets Aerospace and Defense Firms in US and Europe — `2026-12-23-ai-assisted-campaign-targets-aerospace-defense-firms.md`
- [x] **[MEDIUM]** Linux Kernel Publishes 548 CVEs in a Day, Including 14-Year-Old TUN Memory Read — `2026-12-23-linux-kernel-548-cves-tun-memory-read.md`
- [x] **[MEDIUM]** itch.io Breach Exposes Early Accounts and Website Source Code — `2026-12-23-itchio-data-breach-early-users-source-code.md`
- [x] **[MEDIUM]** Kaspersky Dissects the Verus-Ethereum Bridge Incident — `2026-12-23-verus-ethereum-bridge-incident-analysis.md`
- [x] **[INFORMATIONAL]** Trail of Bits Releases Cryptogrep to Inventory Cryptography in Code — `2026-12-23-trail-of-bits-releases-cryptogrep.md`
- [x] **[INFORMATIONAL]** WhatsApp Rolls Out Hybrid Post-Quantum Encryption for One-on-One Chats — `2026-12-23-whatsapp-hybrid-post-quantum-encryption.md`

> **Check before merging:** the aerospace/defense campaign may be the same operation as the 2026-12-22 post "AI Agents Used in Hacking Campaign Against US and European Defense Firms" (Hunt.io, via The Record). The feed summary does not say who reported it, and the article could not be fetched. Uncheck it if it is a repeat.

## Relevant (details)

### 1. ServiceNow AI Platform Zero-Day Exploited in Attacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/ (also SecurityWeek)
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `rce`, `vulnerability`
- **Slug:** `servicenow-ai-platform-zero-day-exploited`
- **Must-know:** yes
- **Summary:** A critical sandbox escape in ServiceNow's AI Platform is being exploited in the wild and could allow unauthenticated remote code execution. CISA is calling for urgent patching.

### 2. Ivanti Breach Attackers Created Their Own App Secrets in Microsoft Tenants
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `iam`, `azure`, `microsoft`, `supply-chain`
- **Slug:** `ivanti-attackers-created-app-secrets-in-microsoft-tenants`
- **Must-know:** no
- **Summary:** Attackers used credentials stolen from Ivanti to enter customer Microsoft environments and then created secrets for other apps. Rotating the stolen credentials alone may not remove their access. Follows the 2026-12-22 Ivanti post.

### 3. Redis Confirms Stolen Credentials Were Used for Unauthorized Access
- **Source:** The Hacker News — https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `data-breach`, `iam`
- **Slug:** `redis-confirms-stolen-credentials-used-for-unauthorized-access`
- **Must-know:** no
- **Summary:** Credentials exposed in last week's breach of Redis development systems have been used for unauthorized access. Redis is still seeing attempts and has identified no additional affected customers.

### 4. Scylla Cloud Attacker Got Back In With Credentials Already Deleted From Jenkins
- **Source:** The Hacker News — https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `cloud-security`, `iam`, `devsecops`
- **Slug:** `scylla-attacker-returned-with-credentials-deleted-from-jenkins`
- **Must-know:** no
- **Summary:** The Scylla Cloud attacker returned using stolen credentials that had been deleted from Jenkins but were still accepted by the issuing services. Deletion is not revocation.

### 5. DNSSEC Flaw Let Attackers Forge Authenticated Answers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `dns`
- **Slug:** `dnssec-flaw-forged-answers-bind-knot-powerdns`
- **Must-know:** no
- **Summary:** BIND, Knot Resolver and PowerDNS Recursor could mark forged answers for nonexistent names as authenticated. An attacker needed only their own DNSSEC-signed domain.

### 6. Critical Trellix HX Flaws Linked to Zero-Day Attacks
- **Source:** SecurityWeek — https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `zero-day`, `vulnerability`
- **Slug:** `trellix-hx-critical-flaws-linked-to-zero-day-attacks`
- **Must-know:** no
- **Summary:** Trellix patched three HX appliance flaws linked to zero-day attacks. How many were exploited before the fixes is unclear, so it is rated high rather than critical.

### 7. News Sites Serve DarkSword and Coruna Exploit Chains
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `vulnerability`, `mobile-security`
- **Slug:** `darksword-coruna-exploit-chains-served-on-news-sites`
- **Must-know:** no
- **Summary:** Nine news sites in six countries served iPhone exploit chains. The goal is theft of passwords, messages and crypto wallets.

### 8. Vendor Breach Puts Up to 27.57 Million Sompo Records at Risk
- **Source:** SecurityWeek — https://www.securityweek.com/vendor-breach-puts-up-to-27-57-million-sompo-records-at-risk/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `supply-chain`
- **Slug:** `sompo-vendor-breach-27-million-records-at-risk`
- **Must-know:** no
- **Summary:** Hackers breached a survey system run by third-party provider Scala Communications. Up to 27.57 million records are at risk, though theft of that many is not confirmed.

### 9. AI-Assisted Campaign Targets Aerospace and Defense Firms
- **Source:** SecurityWeek — https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `ai-safety`, `llm`
- **Slug:** `ai-assisted-campaign-targets-aerospace-defense-firms`
- **Must-know:** no
- **Summary:** An AI-assisted campaign targeted more than 130 organizations, including suppliers, weapons makers and policy institutions. Possibly a repeat of yesterday's story (see note above).

### 10. Linux Kernel Publishes 548 CVEs in a Day
- **Source:** The Hacker News — https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `cve`, `vulnerability`, `linux`
- **Slug:** `linux-kernel-548-cves-tun-memory-read`
- **Must-know:** no
- **Summary:** The kernel project announced 548 CVEs in one day. They include a 14-year-old TUN driver flaw allowing local kernel memory reads under certain configurations.

### 11. itch.io Breach Exposes Early Accounts and Source Code
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `source-code-leak`
- **Slug:** `itchio-data-breach-early-users-source-code`
- **Must-know:** no
- **Summary:** Hackers stole data on pre-April 2015 accounts and website source code from an older server. The number of affected users is not in the feed summary.

### 12. Kaspersky Dissects the Verus-Ethereum Bridge Incident
- **Source:** Securelist — https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`, `web3`
- **Slug:** `verus-ethereum-bridge-incident-analysis`
- **Must-know:** no
- **Summary:** Valid notary signatures, mismatched parsers and weak value checks led to millions in losses. The analysis is useful for anyone designing signed cross-system messages.

### 13. Trail of Bits Releases Cryptogrep
- **Source:** Trail of Bits — https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `appsec`, `devsecops`, `post-quantum-cryptography`
- **Slug:** `trail-of-bits-releases-cryptogrep`
- **Must-know:** no
- **Summary:** A new static analysis tool inventories cryptographic use and outputs CycloneDX. It supports post-quantum migration planning.

### 14. WhatsApp Rolls Out Hybrid Post-Quantum Encryption
- **Source:** The Hacker News — https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `meta`, `post-quantum-cryptography`
- **Slug:** `whatsapp-hybrid-post-quantum-encryption`
- **Must-know:** no
- **Summary:** WhatsApp is adding hybrid post-quantum protection to one-on-one chats. It counters record-now, decrypt-later attacks.

## Skippable

- **Friend's AI pendant is now $999 per month** — The Verge AI. Consumer pricing news with no security angle.
- **Meta is glasslighting me on smart glasses privacy** — The Verge AI. Opinion column on a privacy feature.
- **No human in the loop** — The Verge AI. Feature on an AI-driven school, not security or a launch.
- **Why Helpdesk Verification Has to Work Both Ways** — The Hacker News. Advisory-style piece on known social engineering, no new incident or technique.
- **Financial services giant Voya discloses data breach affecting advisors** — BleepingComputer. Single-company breach affecting thousands, below the 100k bar and without technical detail.
- **This $99 phone has a vibe-codable OS** — The Verge AI. Gadget launch with no security substance.
- **Quoting Boris Cherny** — Simon Willison. Quote about AI coding workflow, no news event.
- **CISA Calls for Urgent Patching of ServiceNow Flaw Exploited as Zero-Day** — SecurityWeek. Duplicate, merged into the ServiceNow draft as a second source.
- **Voya Financial Discloses Data Breach Impacting Thousands** — SecurityWeek. Duplicate Voya coverage, skipped for the same reason.
- **Man pleads guilty to laundering crypto stolen in $190 million heist** — BleepingComputer. Legal outcome from a 2022 hack with no technical content.
