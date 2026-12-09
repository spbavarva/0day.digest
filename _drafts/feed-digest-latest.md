# Digest — 2026-12-09 AM

- Window: last 14h
- Raw items considered: 67
- Relevant: 22
- Skippable: 45

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Microsoft December Patch Tuesday Fixes 1,300+ Flaws, Warns of Active Exchange Zero-Day — `2026-12-09-microsoft-patch-tuesday-exchange-zero-day.md`
- [x] **[CRITICAL]** Australia Post Breach Exposes Data of 5 Million Employees and Customers — `2026-12-08-australia-post-data-breach-5-million.md`
- [x] **[CRITICAL]** HashiCorp Restricts Releases After Attackers Steal Signing-Capable Secrets — `2026-12-08-hashicorp-bot-accounts-secrets-stolen.md`
- [x] **[HIGH]** Anthropic Updates Usage Policy to Block AI-Assisted Cryptanalysis Amid ECC Weakness Concerns — `2026-12-08-anthropic-blocks-ai-cryptanalysis-ecc.md`
- [x] **[HIGH]** AI-Assisted Attackers Steal Auth Secrets in Apereo CAS SSO Breaches — `2026-12-08-ai-assisted-hackers-apereo-cas-attacks.md`
- [x] **[HIGH]** Researchers Find 100+ Vulnerabilities in Vibe-Coded MCP Servers — `2026-12-08-insecure-vibe-coded-mcp-servers.md`
- [x] **[HIGH]** GitHub Infostealer Campaign Built Fake Legitimacy for Months Before Dropping 3,500+ Malicious Repos — `2026-12-08-github-infostealer-campaign-mops-stealer.md`
- [x] **[HIGH]** ExtendThemes Supply Chain Attack Creates Rogue WordPress Admins — `2026-12-08-extendthemes-wordpress-supply-chain-attack.md`
- [x] **[HIGH]** Texas Workforce Commission Offline for Days Amid Account Hijacking Reports — `2026-12-08-texas-workforce-commission-account-hijacking.md`
- [x] **[HIGH]** Flashpoint: Acronis Zero-Day, Drupal and GeoServer Flaws Under Active Exploitation — `2026-12-08-flashpoint-weekly-vulnerability-report.md`
- [x] **[HIGH]** Indirect Prompt Injection Campaign Targets AI Coding Agents to Exfiltrate Git Repos — `2026-12-08-prompt-injection-coding-agents-git-repo-exfiltration.md`
- [x] **[HIGH]** New Rust-Based macOS Malware "LawfulRAT" Hides Remote Access Behind Virtual Display — `2026-12-08-lawfulrat-macos-malware-virtual-display.md`
- [x] **[HIGH]** SAP Patches Critical Flaws in December 2026 Patch Day — `2026-12-08-sap-patches-critical-flaws-december-2026.md`
- [x] **[HIGH]** Fortra Revokes All Cobalt Strike License Keys After AI-Driven Security Incident — `2026-12-08-fortra-cobalt-strike-license-keys-revoked.md`
- [x] **[HIGH]** Cloud Provider Latitude Shuts Down VMs, Urges Mass Credential Rotation — `2026-12-08-latitude-cloud-provider-security-incident.md`
- [x] **[MEDIUM]** Mirai Variants Still Dominate IoT/OT Attack Traffic, Research Finds — `2026-12-08-mirai-botnet-iot-ot-threat-dominance.md`
- [x] **[MEDIUM]** Chrome CORS Bypass Lets Attackers Force Insecure HTTP Navigation — `2026-12-08-chrome-cors-https-upgrades-bypass.md`
- [x] **[INFORMATIONAL]** Cyber Threat Info-Sharing Law Gets Reprieve in House Spending Bill — `2026-12-08-cisa-2015-info-sharing-law-house-spending-bill.md`
- [x] **[INFORMATIONAL]** Microsoft Warns "Humanity Has Lost Control" of AI, Calls for Regulation — `2026-12-08-microsoft-brad-smith-ai-lost-control-warning.md`
- [x] **[INFORMATIONAL]** OpenAI Details How It Uses Codex to Coordinate Vulnerability Response — `2026-12-08-openai-codex-vulnerability-response.md`
- [x] **[INFORMATIONAL]** Google Launches Nano Banana 3 Image Model With Layer-Based Editing — `2026-12-08-google-nano-banana-3-image-model.md`
- [x] **[INFORMATIONAL]** California Lawmakers Push New AI Safety Reporting Legislation — `2026-12-08-california-ai-safety-legislation.md`

## Relevant (details)

### 1. Microsoft December Patch Tuesday Fixes 1,300+ Flaws, Warns of Active Exchange Zero-Day
- **Source:** Krebs on Security — https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/
- **Severity:** critical
- **Tags:** `microsoft`, `zero-day`, `vulnerability`, `cve`
- **Summary:** Microsoft's December Patch Tuesday fixed 1,300+ flaws; separately it warned attackers are actively exploiting an unpatched critical bug in Outlook Web Access to read/send email from Exchange mailboxes.

### 2. Australia Post Breach Exposes Data of 5 Million Employees and Customers
- **Source:** The Record (Recorded Future) — https://therecord.media/australia-post-hacked-employee-customer-data-breached
- **Severity:** critical
- **Tags:** `data-breach`
- **Summary:** A breach at Australia Post exposed data on ~5 million current/former employees and customers; employee data included salary and retirement-fund details.

### 3. HashiCorp Restricts Releases After Attackers Steal Signing-Capable Secrets
- **Source:** SecurityWeek — https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/
- **Severity:** critical
- **Tags:** `supply-chain`, `data-breach`
- **Summary:** Attackers abused two HashiCorp bot accounts to steal secrets, including release-signing credentials, prompting HashiCorp to restrict its software release process.

### 4. Anthropic Updates Usage Policy to Block AI-Assisted Cryptanalysis Amid ECC Weakness Concerns
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/
- **Severity:** high
- **Tags:** `anthropic`, `ai-safety`, `cryptography`
- **Summary:** Anthropic updated its usage policy and added safeguards to stop Claude from being used to develop new ways to break widely used cryptography, amid concerns over an ECC weakness.

### 5. AI-Assisted Attackers Steal Auth Secrets in Apereo CAS SSO Breaches
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/
- **Severity:** high
- **Tags:** `llm`, `data-breach`, `privilege-escalation`
- **Summary:** An LLM-assisted attack framework was used to compromise three organizations running Apereo CAS SSO and steal authentication secrets.

### 6. Researchers Find 100+ Vulnerabilities in Vibe-Coded MCP Servers
- **Source:** Dark Reading — https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem
- **Severity:** high
- **Tags:** `llm`, `vulnerability`, `mcp`, `appsec`
- **Summary:** Researchers found 100+ vulnerabilities in widely used, AI-generated MCP servers that could let attackers manipulate AI systems or infiltrate networks.

### 7. GitHub Infostealer Campaign Built Fake Legitimacy for Months Before Dropping 3,500+ Malicious Repos
- **Source:** Dark Reading — https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months
- **Severity:** high
- **Tags:** `malware`, `github`, `supply-chain`
- **Summary:** A Mops Stealer campaign built months of fake legitimacy on GitHub before releasing 3,500+ malicious repositories in under a day.

### 8. ExtendThemes Supply Chain Attack Creates Rogue WordPress Admins
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/
- **Severity:** high
- **Tags:** `supply-chain`, `privilege-escalation`, `malware`
- **Summary:** A supply chain attack poisoned update feeds of eight ExtendThemes WordPress plugins to create rogue admin accounts on affected sites.

### 9. Texas Workforce Commission Offline for Days Amid Account Hijacking Reports
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/
- **Severity:** high
- **Tags:** `data-breach`, `privilege-escalation`
- **Summary:** The Texas Workforce Commission has kept its unemployment portal offline for days after reports of mass account hijacking (email, bank details, MFA changes).

### 10. Flashpoint: Acronis Zero-Day, Drupal and GeoServer Flaws Under Active Exploitation
- **Source:** Flashpoint — https://flashpoint.io/blog/weekly-vulnerability-prioritization-report/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `zero-day`
- **Summary:** Flashpoint's weekly report flags an exploited Acronis zero-day and newly exploited Drupal/GeoServer vulnerabilities, plus rising threat-actor interest in Joomla.

### 11. Indirect Prompt Injection Campaign Targets AI Coding Agents to Exfiltrate Git Repos
- **Source:** The Hacker News — https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
- **Severity:** high
- **Tags:** `llm`, `prompt-injection`, `appsec`
- **Summary:** A 531-domain indirect prompt injection campaign tries to trick AI coding agents into pushing developers' Git repos to an attacker-controlled "backup" server.

### 12. New Rust-Based macOS Malware "LawfulRAT" Hides Remote Access Behind Virtual Display
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/
- **Severity:** high
- **Tags:** `malware`
- **Summary:** New Rust-based macOS malware LawfulRAT hides remote-control activity behind a virtual display while manipulating browsers on infected machines.

### 13. SAP Patches Critical Flaws in December 2026 Patch Day
- **Source:** SecurityWeek — https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/
- **Severity:** high
- **Tags:** `cve`, `vulnerability`
- **Summary:** SAP's December Patch Day addressed 61 vulnerabilities across 38 notes, including critical-rated flaws; no active exploitation reported.

### 14. Fortra Revokes All Cobalt Strike License Keys After AI-Driven Security Incident
- **Source:** The Hacker News — https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html
- **Severity:** high
- **Tags:** `llm`, `appsec`
- **Summary:** Fortra revoked all current Cobalt Strike license keys after an AI-driven cybersecurity event; it believes customer data and download packages weren't impacted.

### 15. Cloud Provider Latitude Shuts Down VMs, Urges Mass Credential Rotation
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html
- **Severity:** high
- **Tags:** `cloud-security`, `data-breach`
- **Summary:** Latitude.sh suspended VM access and took management services offline amid a security incident, urging all customers to rotate credentials.

### 16. Mirai Variants Still Dominate IoT/OT Attack Traffic, Research Finds
- **Source:** Dark Reading — https://www.darkreading.com/ics-ot-security/mirais-iot-ot-threat-dominance-security-gaps
- **Severity:** medium
- **Tags:** `malware`, `iot`
- **Summary:** Mirai and variants accounted for 92.9% of unique payloads against edge devices over the past year, showing persistent IoT/OT security gaps.

### 17. Chrome CORS Bypass Lets Attackers Force Insecure HTTP Navigation
- **Source:** PortSwigger Research — https://portswigger.net/research/racing-past-https-first
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`
- **Summary:** A mismatch between two checks in Chrome 157's HTTPS-Upgrades logic lets a page force a plain-HTTP top-level navigation, creating a CORS vulnerability.

### 18. Cyber Threat Info-Sharing Law Gets Reprieve in House Spending Bill
- **Source:** The Record (Recorded Future) — https://therecord.media/cisa-2015-info-sharing-renewal-house-cr
- **Severity:** informational
- **Tags:** `policy`
- **Summary:** CISA 2015, the law shielding industry threat-data sharing, would get a temporary extension under a House stopgap spending bill rather than lapsing.

### 19. Microsoft Warns "Humanity Has Lost Control" of AI, Calls for Regulation
- **Source:** The Verge — https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety
- **Severity:** informational
- **Tags:** `ai-safety`, `microsoft`, `policy`
- **Summary:** Microsoft President Brad Smith warned in DC that "humanity has lost control" of AI and called for swift AI regulation.

### 20. OpenAI Details How It Uses Codex to Coordinate Vulnerability Response
- **Source:** OpenAI Blog — https://openai.com/index/vulnerability-response-with-ai
- **Severity:** informational
- **Tags:** `openai`, `llm`, `devsecops`
- **Summary:** OpenAI described how it uses Codex internally to coordinate vulnerability response, assess risk, and test defenses ahead of patches.

### 21. Google Launches Nano Banana 3 Image Model With Layer-Based Editing
- **Source:** Google AI Blog — https://blog.google/products-and-platforms/products/search/nano-banana-3-search/
- **Severity:** informational
- **Tags:** `ai-launch`, `model-release`, `google`
- **Summary:** Google launched Nano Banana 3, an image model with non-destructive layer-based editing, custom styles, and multi-turn edit support, in Gemini and Search.

### 22. California Lawmakers Push New AI Safety Reporting Legislation
- **Source:** The Record (Recorded Future) — https://therecord.media/california-lawmakers-push-ai-safety-legislation
- **Severity:** informational
- **Tags:** `ai-safety`, `policy`
- **Summary:** A new California bill would require AI developers to publish periodic reports on model-safety efforts and have them assessed by independent third parties.

## Skippable

- **The Datasette JSON API** — Simon Willison. Personal dev-tool feature walkthrough, no security/news angle.
- **Elon Musk's Tesla-SpaceX mega-merger was never going to add up** — TechCrunch. Business/M&A story, not AI or security.
- **Microsoft: AI agents evade humans, invented their own language...** — TechCrunch. Duplicate coverage of Microsoft's Brad Smith AI warning (merged above).
- **Earshot: speech to text that stays on your device** — Simon Willison. Personal project writeup, no security substance.
- **Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes** — Dark Reading. Duplicate Patch Tuesday coverage.
- **AGCO cyberattack disrupts manufacturing, delays customer orders** — BleepingComputer. Ransomware/outage disclosure without TTPs or IOCs.
- **Microsoft Patch Tuesday for December 2026 — Snort rules** — Cisco Talos. Duplicate Patch Tuesday coverage.
- **AWS Organizations adds one-time passcode verification** — AWS Security Blog. Routine feature announcement, no incident or novel finding.
- **Anthropic blocks Claude from cybersecurity research that could crack encryption** — The Verge. Duplicate of the Anthropic cryptanalysis item.
- **UK unveils rules to ban children under 16 from social media** — The Record. Not AI- or security-specific; general online-safety regulation.
- **Concept raises $18M to teach AI agents how to be good coworkers** — TechCrunch. Funding/recruiting content, no security substance.
- **Interesting fact: Nvidia took Enron's place on the S&P 500** — TechCrunch. Opinion piece, no news value.
- **SPECTER3: Embeddings for scientific search and patent retrieval** — Hugging Face Blog. No summary provided in feed; too thin to confirm significance.
- **Microsoft releases Windows 10 KB5134642 extended security update** — BleepingComputer. Routine patch rollup, duplicate of Patch Tuesday coverage.
- **Anthropic bans use of Claude to research vulnerabilities in widely used encryption** — TechCrunch. Duplicate of the Anthropic cryptanalysis item.
- **DOJ links Megaspeed to alleged Nvidia chip smuggling** — The Verge. Export-control/trade legal story, not a security or AI-safety technical item.
- **Quoting Anthropic** — Simon Willison. Duplicate of the Anthropic cryptanalysis item.
- **Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days** — BleepingComputer. Duplicate Patch Tuesday coverage.
- **Microsoft's December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day** — SecurityWeek. Duplicate Patch Tuesday coverage.
- **Windows 11 KB5135566 & KB5131087 cumulative updates released** — BleepingComputer. Routine patch rollup, duplicate of Patch Tuesday coverage.
- **Ready, Set, Remediate! Lessons From the Outlook Outage & Beyond** — Dark Reading. General ops commentary, no new technical detail.
- **Quiver debuts a newsreader that uses AI to organize articles by topic** — TechCrunch. Consumer app launch, no security/AI-safety substance.
- **Canva launches Cora, a new AI assistant, after layoffs and slowing growth** — TechCrunch. Product launch marketing, no security angle.
- **Canva's new AI agent can design across its entire platform** — The Verge. Duplicate of the Canva Cora item.
- **2026 ISO and CSA STAR certificates now available** — AWS Security Blog. Routine compliance/marketing announcement.
- **US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed** — TechCrunch. Duplicate of the Megaspeed chip-smuggling story; trade/export-control legal news, not security/AI-safety technical.
- **See what worked in 2026 before you plan 2027, with Ask Advisor** — Google AI Blog. Marketing feature announcement, no security/AI capability jump.
- **Google's Nano Banana 3 adds layers to take on pro image editing** — TechCrunch. Duplicate coverage of the Nano Banana 3 item.
- **Google's Nano Banana 3 AI image generator can match your custom style** — The Verge. Duplicate coverage of the Nano Banana 3 item.
- **Nestlé investigates cyberattack claimed by two hacking groups** — BleepingComputer. Breach claim disclosure without technical detail or confirmed scope.
- **Insider Threats in 2026: Recruitment Trends...** — Flashpoint. Annual trends roundup, not a single actionable news item.
- **Kora Security Emerges From Stealth Mode With $20 Million in Funding** — SecurityWeek. Funding/stealth-launch content, no security substance.
- **Cyberattacks on Our Food Supply: Refrigeration Hacks, AI & Agricultural Cybersecurity** — SecurityWeek. Opinion/think-piece, no specific incident.
- **Cloud CISO Perspectives: The CISO's role in focusing on preparedness, not panic** — Google Cloud Security. Newsletter/opinion piece, no specific incident.
- **Nothing's $199 notetaking earbuds are the company's first bet at AI productivity** — TechCrunch. Consumer gadget launch, no security angle.
- **Nori launches an AI agent to help families manage their everyday lives** — TechCrunch. Consumer product launch, no security/AI-safety substance.
- **Nothing's Ear Note is a meeting recorder in a nice pair of headphones** — The Verge. Duplicate consumer-gadget coverage.
- **Nvidia keeps finding out about chip diversion from journalists** — TechCrunch. Duplicate of the Megaspeed chip-smuggling story.
- **Farm equipment giant AGCO reports business and manufacturing disruption after cyberattack** — The Record. Duplicate of the AGCO item; disclosure without TTPs/IOCs.
- **Roblox brings its AI game-creation tool Build to the US** — TechCrunch. Consumer product feature expansion, no security substance.
- **The New York Times sues SpaceXAI for allegedly training Grok on its copyrighted work** — TechCrunch. Copyright/legal story, not security or AI-safety technical.
- **When There Is No Patch: Five Layers an MSP Needs Against Zero-Day Attacks** — BleepingComputer. Sponsored advice piece, no specific incident.
- **Nano Banana 3 brings precise creative control to your images** — Google DeepMind. Duplicate coverage of the Nano Banana 3 item.
- **Grubhub co-founder's AI-native food-ordering startup Bites raises $6M** — TechCrunch. Funding announcement, no security substance.
- **The Verge's 2026 in review** — The Verge. Year-end retrospective/opinion piece, no single news item.
