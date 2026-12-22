# Digest — 2026-12-22 PM

- Window: last 14h
- Raw items considered: 30
- Relevant: 12
- Skippable: 18

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Ivanti Suspends ITSM Cloud After AI-Assisted Attack and Credential Abuse — `2026-12-22-ivanti-itsm-cloud-ai-assisted-attack-storm-3429.md`
- [x] **[HIGH]** Apple Patches iOS MobileBackup Zero-Day Used in Targeted Attacks — `2026-12-22-apple-mobilebackup-zero-day-cve-2026-145459.md`
- [x] **[HIGH]** ClickDimensions Takes Platform Offline Amid Abuse of Customer App Secrets — `2026-12-22-clickdimensions-offline-app-secret-abuse.md`
- [x] **[HIGH]** OpenWrt Patches 13-Year-Old Unauthenticated Root Flaw in Router Web Interface — `2026-12-22-openwrt-uhttpd-unauthenticated-root-rce.md`
- [x] **[HIGH]** AI Agents Used in Hacking Campaign Against US and European Defense Firms — `2026-12-22-ai-agents-hacking-campaign-defense-industry.md`
- [x] **[MEDIUM]** Anthropic and OpenAI Launch Models With Stronger Offensive Cyber Capabilities — `2026-12-22-anthropic-openai-new-models-offensive-cyber.md`
- [x] **[MEDIUM]** Lean Web Editor Sandbox Flaw Let Sessions Read Each Other's IPC Messages — `2026-12-22-lean-web-editor-sandbox-escape.md`
- [x] **[MEDIUM]** US Charges Two Suspected ShinyHunters Members Over BreachForums — `2026-12-22-us-charges-shinyhunters-breachforums.md`
- [x] **[MEDIUM]** Cyberattack Takes AdvancedMD Healthcare Cloud Platform Offline — `2026-12-22-advancedmd-cyberattack-healthcare-platform.md`
- [x] **[INFORMATIONAL]** Google DeepMind Details Built-In Security Oversight Agent for AI Agents — `2026-12-22-google-deepmind-security-oversight-agent.md`
- [x] **[INFORMATIONAL]** PortSwigger Uses AI to Find New Parentheses-Free XSS Vectors — `2026-12-22-xss-golfing-with-ai-portswigger.md`
- [x] **[INFORMATIONAL]** Tophant Details MopMonk Offensive Security LLM Built on DeepSeek — `2026-12-22-tophant-mopmonk-security-llm.md`

## Relevant (details)

### 1. Ivanti Suspends ITSM Cloud After AI-Assisted Attack and Credential Abuse
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `iam`, `azure`, `data-breach`
- **Slug:** `ivanti-itsm-cloud-ai-assisted-attack-storm-3429`
- **Must-know:** yes
- **Summary:** Ivanti suspended all ITSM cloud environments after an AI-powered attack, and harvested credentials were used against customers. Microsoft tracks a suspected AI-assisted campaign, Storm-3429, targeting Ivanti service principals in Entra ID tenants.

### 2. Apple Patches iOS MobileBackup Zero-Day Used in Targeted Attacks
- **Source:** The Hacker News — https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `zero-day`, `cve`, `vulnerability`, `rce`
- **Slug:** `apple-mobilebackup-zero-day-cve-2026-145459`
- **Must-know:** no
- **Summary:** CVE-2026-145459 (CVSS 7.0) can lead to code execution via a crafted SQLite database. Rated high rather than critical because Apple says it "may have been" exploited in targeted attacks; raise it if you read that as confirmed active exploitation.

### 3. ClickDimensions Takes Platform Offline Amid Abuse of Customer App Secrets
- **Source:** The Hacker News — https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `iam`, `data-breach`
- **Slug:** `clickdimensions-offline-app-secret-abuse`
- **Must-know:** no
- **Summary:** The marketing automation platform went offline amid abuse of customer application secrets across 18 tenants. Customers should rotate secrets shared with it.

### 4. OpenWrt Patches 13-Year-Old Unauthenticated Root Flaw in Router Web Interface
- **Source:** The Hacker News — https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `rce`
- **Slug:** `openwrt-uhttpd-unauthenticated-root-rce`
- **Must-know:** no
- **Summary:** A flaw in uhttpd allows unauthenticated root command execution by anyone who can reach the web interface. It is fixed in 25.12.7.

### 5. AI Agents Used in Hacking Campaign Against US and European Defense Firms
- **Source:** The Record — https://therecord.media/ai-agents-in-hacking-campaign-targeting-defense-companies
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `ai-safety`, `llm`, `vulnerability`
- **Slug:** `ai-agents-hacking-campaign-defense-industry`
- **Must-know:** no
- **Summary:** Hunt.io found AI agents identifying victims and exploiting vulnerabilities, often without human intervention. The targets were US and European defense industries.

### 6. Anthropic and OpenAI Launch Models With Stronger Offensive Cyber Capabilities
- **Source:** The Hacker News — https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-launch`, `model-release`, `anthropic`, `openai`, `llm`
- **Slug:** `anthropic-openai-new-models-offensive-cyber`
- **Must-know:** no
- **Summary:** Anthropic unveiled Claude Opus 5.6 and Sonnet 5.6, and OpenAI released GPT-6.2 Cyber. The new models have stronger cybersecurity capabilities, including exploit building for GPT-6.2 Cyber.

### 7. Lean Web Editor Sandbox Flaw Let Sessions Read Each Other's IPC Messages
- **Source:** Trail of Bits — https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`, `container-security`
- **Slug:** `lean-web-editor-sandbox-escape`
- **Must-know:** no
- **Summary:** A missing Bubblewrap flag let one session read another's IPC messages. Lean fixed it last month with `--unshare-ipc`.

### 8. US Charges Two Suspected ShinyHunters Members Over BreachForums
- **Source:** The Hacker News — https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `us-charges-shinyhunters-breachforums`
- **Must-know:** no
- **Summary:** An unsealed indictment names two French nationals over alleged hacks of more than 60 companies. They are also alleged to have established BreachForums v2.

### 9. Cyberattack Takes AdvancedMD Healthcare Cloud Platform Offline
- **Source:** SecurityWeek — https://www.securityweek.com/cyberattack-disrupts-healthcare-platform-used-by-65000-us-practitioners/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `cloud-security`
- **Slug:** `advancedmd-cyberattack-healthcare-platform`
- **Must-know:** no
- **Summary:** AdvancedMD took its cloud platform offline after detecting unauthorized activity. The platform serves 65,000 US practitioners.

### 10. Google DeepMind Details Built-In Security Oversight Agent for AI Agents
- **Source:** Google DeepMind — https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `ai-safety`, `google`, `llm`
- **Slug:** `google-deepmind-security-oversight-agent`
- **Must-know:** no
- **Summary:** DeepMind published an early assessment of a built-in security oversight agent. It addresses real-time oversight of AI agents.

### 11. PortSwigger Uses AI to Find New Parentheses-Free XSS Vectors
- **Source:** PortSwigger Research — https://portswigger.net/research/xss-golfing-with-ai
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `xss`, `appsec`, `llm`
- **Slug:** `xss-golfing-with-ai-portswigger`
- **Must-know:** no
- **Summary:** AI helped find new ways to call functions with arguments without parentheses. This is relevant to filters that rely on blocking them.

### 12. Tophant Details MopMonk Offensive Security LLM Built on DeepSeek
- **Source:** The Hacker News — https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `model-release`, `llm`, `deepseek`
- **Slug:** `tophant-mopmonk-security-llm`
- **Must-know:** no
- **Summary:** Tophant detailed a domain-specific LLM for authorized offensive security work. It reportedly lifts DeepSeek's ExploitGym score by 58%.

## Skippable

- **Game Over: Continue?** — SecurityWeek. Commentary on vulnerability triage with no specific news.
- **Suspected cyberattack disrupts major Russian pharmacy chains** — The Record. Regional incident with no technical detail.
- **OpenAI's New GPT-6.2 Cyber Finds and Patches Flaws Without Source Code** — SecurityWeek. Merged into item 6.
- **Australia Says Criminal Groups, Not State Actors, Are Behind a Wave of Cyberattacks** — SecurityWeek. Regional attribution statement with no TTPs or IOCs.
- **Indian nonprofit asks competition regulator to block Muse on WhatsApp** — TechCrunch AI. Antitrust complaint with no regulatory action yet and no security angle.
- **Google admits AI search is making 'far fewer people' visit websites** — The Verge. Publisher traffic story with no security angle.
- **1 Million Email Addresses Exposed in Nestle Data Breach** — SecurityWeek. Already published on 2026-12-21; this version adds that the leak is a copy of Nestlé's Entra ID directory.
- **Archetyp dark web marketplace admin gets nine years in prison** — BleepingComputer. Drug marketplace sentencing with no technical substance.
- **British tax agency rejects hack 'cover-up' claims** — The Record. Political follow-up to the HMRC breach published on 2026-12-21.
- **US Charges Two Suspected ShinyHunters Hackers Held in France** — SecurityWeek. Merged into item 8.
- **Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack** — SecurityWeek. Merged into item 1.
- **Microsoft CEO Satya Nadella Takes Aim at AI Labs' Pricing for Cyber Defense** — SecurityWeek. Executive opinion.
- **Meta Muses can now talk to each other** — The Verge. Consumer agent feature with no security angle in the summary.
- **Apple patches MobileBackup zero-day flaw exploited in attacks** — BleepingComputer. Merged into item 2.
- **US charges ShinyHunters members with operating BreachForums** — BleepingComputer. Merged into item 8.
- **How I taught a fly to detect vishing emails** — Securelist. Experimental curiosity with limited practitioner value.
- **Apple Resolves iOS Zero-Day Linked to Highly Targeted Attack** — SecurityWeek. Merged into item 2.
- **Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign** — The Hacker News. Merged into item 1.
