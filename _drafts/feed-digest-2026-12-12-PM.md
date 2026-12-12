# Digest — 2026-12-12 PM

- Window: last 14h
- Raw items considered: 15
- Relevant: 9
- Skippable: 6

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** Ledger Signing Flaw Risks Private Key Exposure in 8 Crypto Apps — `2026-12-12-ledger-signing-flaw-private-key-risk.md`
- [x] **[HIGH]** HashiCorp Confirms HCP Terraform Breach Impacted Customers — `2026-12-12-hashicorp-hcp-terraform-breach.md`
- [x] **[HIGH]** NemesIIS Attackers Use ARTEX AI Framework to Hunt ASP.NET Machine Keys — `2026-12-12-nemesiis-artex-ai-aspnet-machine-keys.md`
- [x] **[HIGH]** Microsoft Details ShadowWraith Backdoor That Compiles C# in Memory — `2026-12-12-shadowwraith-turla-csharp-backdoor.md`
- [x] **[MEDIUM]** EVE Online Breach Exposes Players' Real-World Identities — `2026-12-12-eve-online-data-breach-real-identities.md`
- [x] **[MEDIUM]** PortSwigger: Weaponizing Documentation via Common Infrastructure Misconfigurations — `2026-12-12-portswigger-pwned-as-intended-documentation.md`
- [x] **[INFORMATIONAL]** Video Games Can Derail AI Agents Running Cyberattacks — `2026-12-12-ai-agents-distracted-by-video-games.md`
- [x] **[INFORMATIONAL]** Ex-OpenAI and Anthropic Safety Staff Lobby Lawmakers on Frontier AI — `2026-12-12-ex-ai-lab-safety-staff-push-legislation.md`
- [x] **[INFORMATIONAL]** AI-Assisted Hunting Pushes GitHub Bug Bounty Payouts Near $1 Million — `2026-12-12-github-bug-bounty-ai-assisted-hunting.md`

## Relevant (details)

### 1. Ledger Signing Flaw Risks Private Key Exposure in 8 Crypto Apps
- **Source:** The Hacker News — https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `data-breach`
- **Slug:** `ledger-signing-flaw-private-key-risk`
- **Must-know:** no
- **Summary:** A flaw lets an attacker derive a private key after enough signed transactions; affects Taproot accounts on Ledger Bitcoin app before 2.6.0 and 7 other apps. Updates exist and users are told to move funds.

### 2. HashiCorp Confirms HCP Terraform Breach Impacted Customers
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `devsecops`, `cloud-security`
- **Slug:** `hashicorp-hcp-terraform-breach`
- **Must-know:** no
- **Summary:** HashiCorp says a small subset of HCP Terraform customers were affected and notified directly. The service has been offline since Wednesday.

### 3. NemesIIS Attackers Use ARTEX AI Framework to Hunt ASP.NET Machine Keys
- **Source:** The Hacker News — https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `llm`, `vulnerability`, `microsoft`
- **Slug:** `nemesiis-artex-ai-aspnet-machine-keys`
- **Must-know:** no
- **Summary:** Microsoft says attackers used an AI framework to search compromised classic ASP.NET servers for machine keys and credentials. Stolen keys could preserve access after patching.

### 4. Microsoft Details ShadowWraith Backdoor That Compiles C# in Memory
- **Source:** The Hacker News — https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `microsoft`
- **Slug:** `shadowwraith-turla-csharp-backdoor`
- **Must-know:** no
- **Summary:** Suspected Turla actors use a backdoor that compiles and runs operator-supplied C# in memory. Behavior is set after infection, complicating static detection.

### 5. EVE Online Breach Exposes Players' Real-World Identities
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `eve-online-data-breach-real-identities`
- **Must-know:** no
- **Summary:** Fenris Creations warned of a breach letting a threat actor link in-game characters to real identities. Scale is not stated.

### 6. PortSwigger: Weaponizing Documentation via Common Infrastructure Misconfigurations
- **Source:** PortSwigger Research — https://portswigger.net/research/pwned-as-intended
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `appsec`, `vulnerability`, `cloud-security`
- **Slug:** `portswigger-pwned-as-intended-documentation`
- **Must-know:** no
- **Summary:** Research on common infrastructure misconfigurations, including auth bypass via Akamai Pragma variable disclosure. Details are in the full write-up.

### 7. Video Games Can Derail AI Agents Running Cyberattacks
- **Source:** The Verge AI — https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `llm`, `ai-safety`, `aws`, `appsec`
- **Slug:** `ai-agents-distracted-by-video-games`
- **Must-know:** no
- **Summary:** Tracebit showed game-based distractions slowed AI agents assessing a vulnerable AWS environment. Experimental result only.

### 8. Ex-OpenAI and Anthropic Safety Staff Lobby Lawmakers on Frontier AI
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-safety`, `openai`, `anthropic`, `llm`
- **Slug:** `ex-ai-lab-safety-staff-push-legislation`
- **Must-know:** no
- **Summary:** Former safety employees are pushing legislation to slow frontier AI development. Specific bills are not named.

### 9. AI-Assisted Hunting Pushes GitHub Bug Bounty Payouts Near $1 Million
- **Source:** SecurityWeek — https://www.securityweek.com/ai-assisted-hunting-pushes-github-bug-bounty-payouts-near-1-million/
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `github`, `appsec`, `llm`
- **Slug:** `github-bug-bounty-ai-assisted-hunting`
- **Must-know:** no
- **Summary:** GitHub has paid over $967,000 in bounties this year. SecurityWeek links the rise to AI-assisted hunting.

## Skippable

- **Google may have paused its work with Mercor** — TechCrunch AI. Business news with no security angle.
- **OpenAI reportedly sees major revenue slowdown** — TechCrunch AI. Financial news, not security.
- **OpenAI's new water and power numbers are missing the big picture** — The Verge AI. Environmental commentary.
- **AI-powered cyberattacks can be disrupted by Tetris, Breakout** — BleepingComputer. Duplicate of The Verge story already selected.
- **Mobile Apps Are on the Front Line of Financial Cybercrime** — BleepingComputer. Vendor-sponsored marketing content.
- **AI fan films have none of their low-budget predecessors' human charm** — The Verge AI. Entertainment opinion, no security angle.
