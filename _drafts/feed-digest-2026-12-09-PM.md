# Digest — 2026-12-09 PM

- Window: last 14h
- Raw items considered: 59
- Relevant: 22
- Skippable: 37

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Critical NemesIIS Flaw in IIS/ASP.NET Exploited Within Hours of Disclosure — `2026-12-09-nemesiis-critical-iis-aspnet-flaw.md`
- [x] **[CRITICAL]** Ivanti Patches Max-Severity ITSM RCE Flaw as Attackers Move Within a Day — `2026-12-09-ivanti-itsm-max-severity-rce-flaw.md`
- [x] **[CRITICAL]** Researchers Chain Four gVisor Flaws to Escape Container Sandbox, Gain Host Root — `2026-12-09-gvisor-container-sandbox-escape-host-root.md`
- [x] **[CRITICAL]** Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts — `2026-12-09-wordpress-plugin-notification-feed-poisoning.md`
- [x] **[HIGH]** Fortra Confirms Cyberattack Behind Cobalt Strike License Revocation — `2026-12-09-fortra-cobalt-strike-cyberattack.md`
- [x] **[HIGH]** Latitude.sh Breach Led to Customer Server Hacks — `2026-12-09-latitude-sh-breach-customer-server-hacks.md`
- [x] **[HIGH]** ClickFix Campaign Abuses OpenCode AI Agent to Steal Crypto User Data — `2026-12-09-clickfix-opencode-ai-agent-data-theft.md`
- [x] **[HIGH]** Russia-Linked 'Caspian Raven' Hackers Target 36 Entities in Espionage Campaign — `2026-12-09-caspian-raven-russia-linked-espionage-campaign.md`
- [x] **[HIGH]** 'Dolos' Attack Hides Malicious Instructions Inside Images to Hijack AI Agents — `2026-12-09-dolos-ai-attack-images-prompt-injection.md`
- [x] **[HIGH]** IIS2Bleed Flaw Lets Attackers Steal ASP.NET Keys, Enables RCE — `2026-12-09-iis2bleed-aspnet-keys-rce.md`
- [x] **[HIGH]** Linux Bug Enables Sandbox Escape in Claude Cowork — `2026-12-09-linux-sandbox-escape-claude-cowork.md`
- [x] **[HIGH]** 26-Year-Old glibc Flaw Lets Local Attackers Escalate Privileges on Ubuntu, Debian — `2026-12-09-glibc-26-year-old-privilege-escalation-flaw.md`
- [x] **[HIGH]** New TURNTAG Malware Targets Internet-Exposed Rockwell PLCs — `2026-12-09-turntag-malware-rockwell-plcs.md`
- [x] **[HIGH]** Australia Post Data Breach Impacts 5.3 Million People — `2026-12-09-australia-post-data-breach-5-3-million.md`
- [x] **[HIGH]** Emperador Ransomware Deploys Microsoft-Signed 'SystemKiller' Tool to Disable Security Software — `2026-12-09-emperador-ransomware-systemkiller-tool.md`
- [x] **[HIGH]** Cyberattacks Hit Several Munich Re Group Companies — `2026-12-09-munich-re-group-cyberattacks.md`
- [x] **[HIGH]** SAP Patches Max-Severity Flaws in Commerce Cloud, API Gateway — `2026-12-09-sap-patches-max-severity-commerce-cloud-api-gateway.md`
- [x] **[MEDIUM]** Chinese Open-Weight AI Model Matches Anthropic's Mythos at Autonomous Hacking, UK Tests Find — `2026-12-09-chinese-open-weight-model-matches-mythos-hacking.md`
- [x] **[INFORMATIONAL]** Unit 42: Agentic AI Is Reshaping Healthcare Cyberthreats — `2026-12-09-agentic-ai-healthcare-cyberthreat-landscape.md`
- [x] **[INFORMATIONAL]** Flashpoint: Ransomware Attacks on Financial Sector Rose 51% in 2026 — `2026-12-09-flashpoint-financial-sector-ransomware-2026.md`
- [x] **[INFORMATIONAL]** NSA Urges Immediate Acceleration of Post-Quantum Cryptography Transition — `2026-12-09-post-quantum-cryptography-transition-urgent.md`
- [x] **[INFORMATIONAL]** Google Rolls Out Gemini AI Agent Globally for Workspace — `2026-12-09-google-gemini-agent-global-rollout.md`

## Relevant (details)

### 1. Critical NemesIIS Flaw in IIS/ASP.NET Exploited Within Hours of Disclosure
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `rce`, `vulnerability`
- **Slug:** `nemesiis-critical-iis-aspnet-flaw`
- **Must-know:** no
- **Summary:** A newly patched critical flaw in classic ASP.NET/IIS (CVE-2026-142748, CVSS 9.8) is already seeing active exploitation attempts less than 24 hours after disclosure. It allows unauthenticated RCE and reportedly affects Exchange, RD Web Access, and Citrix portals built on the same stack.

### 2. Ivanti Patches Max-Severity ITSM RCE Flaw as Attackers Move Within a Day
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `rce`, `vulnerability`
- **Slug:** `ivanti-itsm-max-severity-rce-flaw`
- **Must-know:** no
- **Summary:** Ivanti patched a maximum-severity RCE flaw in its ITSM platform that can be exploited on unpatched systems. A honeypot captured exploitation attempts roughly a day after disclosure, though the exact bug targeted in those attempts is unconfirmed.

### 3. Researchers Chain Four gVisor Flaws to Escape Container Sandbox, Gain Host Root
- **Source:** The Hacker News — https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `container-security`, `privilege-escalation`, `vulnerability`
- **Slug:** `gvisor-container-sandbox-escape-host-root`
- **Must-know:** no
- **Summary:** Four chained flaws in Google's gVisor container sandbox let a malicious container image escape and gain root on the host, working against gVisor's default configuration. A fix for the last flaw shipped only last week.

### 4. Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `xss`
- **Slug:** `wordpress-plugin-notification-feed-poisoning`
- **Must-know:** yes
- **Summary:** A supply chain attack against the ExtendThemes ecosystem poisons the remote notification feeds of eight WordPress plugins (not the plugin source code itself) to run malicious JavaScript and create rogue admin accounts on affected sites.

### 5. Fortra Confirms Cyberattack Behind Cobalt Strike License Revocation
- **Source:** Dark Reading — https://www.darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `ai-assisted-attack`
- **Slug:** `fortra-cobalt-strike-cyberattack`
- **Must-know:** no
- **Summary:** Fortra confirmed that the incident behind its revocation of all Cobalt Strike licenses and the shutdown of its download server was a cyberattack with an AI-assisted component. Email security and brand protection services were also taken offline.

### 6. Latitude.sh Breach Led to Customer Server Hacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cloud-security`, `data-breach`
- **Slug:** `latitude-sh-breach-customer-server-hacks`
- **Must-know:** no
- **Summary:** Bare-metal hosting provider Latitude.sh suffered a cyberattack that disrupted its management platform and virtual machines, and the breach extended to compromises of customer servers hosted on the platform.

### 7. ClickFix Campaign Abuses OpenCode AI Agent to Steal Crypto User Data
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `phishing`, `malware`
- **Slug:** `clickfix-opencode-ai-agent-data-theft`
- **Must-know:** no
- **Summary:** A ClickFix campaign targeting cryptocurrency users abuses the legitimate OpenCode AI agent app, delivering malicious instructions to the agent via scripts run on compromised Windows systems to steal victim data.

### 8. Russia-Linked 'Caspian Raven' Hackers Target 36 Entities in Espionage Campaign
- **Source:** The Hacker News — https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `espionage`
- **Slug:** `caspian-raven-russia-linked-espionage-campaign`
- **Must-know:** no
- **Summary:** Check Point Research disclosed Caspian Raven, a Russia state-aligned espionage campaign targeting 36 energy, defense, government, and aviation entities across Kazakhstan, Uzbekistan, Armenia, Azerbaijan, Georgia, and Türkiye.

### 9. 'Dolos' Attack Hides Malicious Instructions Inside Images to Hijack AI Agents
- **Source:** Dark Reading — https://www.darkreading.com/cyberattacks-data-breaches/dolos-ai-attack-malicious-instructions-images
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `prompt-injection`, `ai-safety`
- **Slug:** `dolos-ai-attack-images-prompt-injection`
- **Must-know:** no
- **Summary:** Researchers disclosed 'Dolos,' a steganographic attack that hides malicious instructions inside images to hijack AI agents, described as the next, more obfuscated phase of prompt-injection-style attacks.

### 10. IIS2Bleed Flaw Lets Attackers Steal ASP.NET Keys, Enables RCE
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `rce`, `vulnerability`
- **Slug:** `iis2bleed-aspnet-keys-rce`
- **Must-know:** no
- **Summary:** IIS2Bleed (CVE-2026-145705) lets unauthenticated remote attackers read Windows IIS server memory and steal ASP.NET keys, potentially leading to RCE under certain IIS/ASP.NET configurations. Distinct from the separately disclosed NemesIIS flaw.

### 11. Linux Bug Enables Sandbox Escape in Claude Cowork
- **Source:** Dark Reading — https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `privilege-escalation`, `anthropic`
- **Slug:** `linux-sandbox-escape-claude-cowork`
- **Must-know:** no
- **Summary:** A Linux-specific bug allows a sandbox escape in Claude Cowork, letting an attacker quietly run code on the host machine via an AI agent session that should otherwise be contained.

### 12. 26-Year-Old glibc Flaw Lets Local Attackers Escalate Privileges on Ubuntu, Debian
- **Source:** The Hacker News — https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `privilege-escalation`, `vulnerability`
- **Slug:** `glibc-26-year-old-privilege-escalation-flaw`
- **Must-know:** no
- **Summary:** A glibc flaw dating to November 2000 (CVE-2026-136270, CVSS 7.8) lets a local attacker escalate privileges through setuid programs. Fixed packages are already out for Ubuntu and Debian.

### 13. New TURNTAG Malware Targets Internet-Exposed Rockwell PLCs
- **Source:** The Hacker News — https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `ics`
- **Slug:** `turntag-malware-rockwell-plcs`
- **Must-know:** no
- **Summary:** Dragos disclosed TURNTAG, the tenth identified ICS-focused malware targeting internet-exposed Rockwell Automation PLCs, altering alarm and safety settings at water, wastewater, oil and gas, and manufacturing sites.

### 14. Australia Post Data Breach Impacts 5.3 Million People
- **Source:** SecurityWeek — https://www.securityweek.com/australia-post-data-breach-impacts-5-3-million-people/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `australia-post-data-breach-5-3-million`
- **Must-know:** no
- **Summary:** Hackers accessed personal, contact, and employment information for 5.3 million Australia Post customers. No banking or credit card details were exposed.

### 15. Emperador Ransomware Deploys Microsoft-Signed 'SystemKiller' Tool to Disable Security Software
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `ransomware`, `malware`
- **Slug:** `emperador-ransomware-systemkiller-tool`
- **Must-know:** no
- **Summary:** Ransomware group Emperador is using SystemKiller, a Microsoft-signed custom tool that can disable security products from roughly 30 vendors before it encrypts files.

### 16. Cyberattacks Hit Several Munich Re Group Companies
- **Source:** SecurityWeek — https://www.securityweek.com/cyberattacks-hit-several-munich-re-group-companies/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `munich-re-group-cyberattacks`
- **Must-know:** no
- **Summary:** Reinsurance giant Munich Re took internet-facing systems offline worldwide across several group companies after cyberattacks, and is investigating whether customer data was compromised.

### 17. SAP Patches Max-Severity Flaws in Commerce Cloud, API Gateway
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`
- **Slug:** `sap-patches-max-severity-commerce-cloud-api-gateway`
- **Must-know:** no
- **Summary:** SAP's December updates patch 24 vulnerabilities, including two maximum-severity flaws in Commerce Cloud and the Kyma API Gateway. No in-the-wild exploitation has been reported.

### 18. Chinese Open-Weight AI Model Matches Anthropic's Mythos at Autonomous Hacking, UK Tests Find
- **Source:** The Record (Recorded Future) — https://therecord.media/china-anthropic-mythos-kimi
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `anthropic`
- **Slug:** `chinese-open-weight-model-matches-mythos-hacking`
- **Must-know:** no
- **Summary:** The UK AI Security Institute found that a downloadable Chinese open-weight AI model performed on par with Anthropic's Mythos in tests of hacking simulated corporate networks, suggesting offensive AI capability is no longer confined to frontier closed-weight models.

### 19. Unit 42: Agentic AI Is Reshaping Healthcare Cyberthreats
- **Source:** Unit 42 (Palo Alto) — https://unit42.paloaltonetworks.com/agentic-ai-healthcare-landscape/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `llm`, `appsec`
- **Slug:** `agentic-ai-healthcare-cyberthreat-landscape`
- **Must-know:** no
- **Summary:** Unit 42 research examines how adversaries are using agentic AI to target healthcare at machine speed, focused on defending clinical AI systems and patient data. No specific incident or IOC was disclosed.

### 20. Flashpoint: Ransomware Attacks on Financial Sector Rose 51% in 2026
- **Source:** Flashpoint — https://flashpoint.io/blog/financial-sector-threat-landscape-ransomware-attacks-rise-51-in-2026/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `ransomware`, `data-breach`
- **Slug:** `flashpoint-financial-sector-ransomware-2026`
- **Must-know:** no
- **Summary:** Flashpoint's year-end review found ransomware attacks against financial institutions rose 51% in 2026, also covering AI-enabled fraud, third-party compromise, and mobile banking malware trends.

### 21. NSA Urges Immediate Acceleration of Post-Quantum Cryptography Transition
- **Source:** The Verge — https://www.theverge.com/ai-artificial-intelligence/1052977/the-transition-to-post-quantum-cryptography-is-urgent-but-confusing
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `vulnerability`, `cryptography`
- **Slug:** `post-quantum-cryptography-transition-urgent`
- **Must-know:** no
- **Summary:** The NSA is urging organizations to immediately accelerate the transition to post-quantum cryptography, following unspecified AI-assisted research findings about weaknesses in some cryptographic assumptions. The transition path remains confusing for many organizations.

### 22. Google Rolls Out Gemini AI Agent Globally for Workspace
- **Source:** The Verge — https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-launch`, `google`
- **Slug:** `google-gemini-agent-global-rollout`
- **Must-know:** no
- **Summary:** Google is globally rolling out its Gemini AI agent for work across Workspace and connected services like Slack, and introducing "Minis" — smaller specialized AI assistants for individual or team use.

## Skippable

- **Nvidia has reduced CEO Jensen Huang's salary to $1** — TechCrunch AI. Executive compensation news, no security angle.
- **1988 VHS rental privacy law can apply to online video consumers, high court rules** — The Record. Legal/privacy ruling on targeted advertising, no technical security substance.
- **World Mechanics launches with $30 million to peer inside the AI that powers robots** — TechCrunch AI. Startup funding news, no security angle.
- **Senator Hawley introduces a data center moratorium bill, the first from a Republican** — TechCrunch AI. Political/policy news, no AI deployment security substance.
- **AI's Jevons paradox may be losing steam** — TechCrunch AI. Market/economics analysis, no security angle.
- **Defenders warn of 'NemesIIS' as Microsoft breaks another Patch Tuesday record** — The Record. Duplicate coverage of the NemesIIS flaw, already covered via The Hacker News.
- **What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX** — Hugging Face Blog. Marketing/hackathon content, no security angle.
- **Claude's new explore page will let you find artifacts created by your colleagues** — TechCrunch AI. Minor UI feature update, not a significant capability or security story.
- **Matthew Prince's security warning has turned X into crypto vs. Cloudflare** — The Verge AI. Social media drama/opinion piece without new technical substance.
- **OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm** — OpenAI Blog. Safety feature announcement, no incident or technical detail.
- **As Google launches its AI agent 'minis,' Meta's Muse comes to Messenger** — TechCrunch AI. Duplicate coverage of the Gemini agent/minis rollout, already covered via The Verge.
- **ChatGPT is once again Apple's most downloaded free iPhone app in the US** — TechCrunch AI. App-store ranking news, no security angle.
- **International Bank of Commerce says hackers stole customer data before extortion threat** — The Record. Breach disclosure without a confirmed user count or technical detail.
- **Agents That Wake Up: How CUGA Listens, Acts and Reports Back** — Hugging Face Blog. Vendor blog post on an agent framework, marketing-oriented, limited broader significance.
- **We're co-designing an AI research assistant for policymakers** — Google AI Blog. Policy-tool announcement, no security angle.
- **Founder who sold Fig to Amazon raises $41M to bring vibe coding to businesses** — TechCrunch AI. Startup funding news, no security angle.
- **Billionaire investor Chamath Palihapitiya is betting Arizona will be the next AI data center hotspot** — TechCrunch AI. Investment/real-estate news, no security angle.
- **How Mazda and OpenAI are rethinking automotive design with Astra** — OpenAI Blog. Product collaboration announcement, no security angle.
- **AgentPhone raises $4.5M to give AI agents their own phone numbers** — TechCrunch AI. Startup funding news, no security angle.
- **What Social Engineering Attacks in 2026 Taught Us About Identity Security** — BleepingComputer. Generic lessons-learned opinion piece, no specific incident or new TTPs.
- **Scaling the Gemini agent for every business** — Google Cloud Security. Duplicate coverage of the Gemini agent rollout, already covered via The Verge.
- **Google launches Gemini minis, cute assistants like Dots and Muse meant to help you with work** — TechCrunch AI. Duplicate coverage of the Gemini agent/minis rollout, already covered via The Verge.
- **Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light** — SecurityWeek. Duplicate coverage of the Ivanti ITSM flaw, already covered via BleepingComputer.
- **This tiny pink gadget from Amazon listened to my conversations for four days, and everyone else's, too** — TechCrunch AI. Personal product review/opinion piece, no hard security substance.
- **Japanese opposition party discloses data breach affecting hundreds of members** — The Record. Small-scale regional breach (under 1,000 affected).
- **ICS Patch Tuesday: Siemens, Schneider Close Out the Year** — SecurityWeek. Routine ICS Patch Tuesday roundup, no single critical+exploited CVE called out.
- **Cobalt Strike Licenses Revoked After Mysterious Fortra Security Incident** — SecurityWeek. Duplicate coverage of the Fortra/Cobalt Strike incident, already covered via Dark Reading.
- **Reflection Robotics' new model aims to one-shot electronics manufacturing** — TechCrunch AI. Startup/funding news, no security angle.
- **New York governor says she made 'over 500' reforms with the help of AI** — The Verge AI. Government policy announcement, no security angle.
- **Microsoft resolves SQL Server issues caused by Windows updates** — BleepingComputer. Routine bug-fix notice, no security vulnerability.
- **Microsoft 'NemesIIS' Vulnerability Exploited Within Hours of Disclosure** — SecurityWeek. Duplicate coverage of the NemesIIS flaw, already covered via The Hacker News.
- **Chrome, Firefox Updates Patch 387 Vulnerabilities** — SecurityWeek. Routine browser patch release; none of the fixed flaws are exploited in the wild.
- **The Top 5 Predictions for AI Penetration Testing in 2027** — The Hacker News. Predictions/opinion piece, no news value.
- **Microsoft fixes boot issues caused by recent Windows updates** — BleepingComputer. Routine bug-fix notice, no security vulnerability.
- **Enterprise Patch Tuesday: Adobe, Fortra, Ivanti, Nvidia Fix Vulnerabilities** — SecurityWeek. Routine omnibus Patch Tuesday roundup; the notable Ivanti flaw is already covered in its own post.
- **NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks** — BleepingComputer. Duplicate coverage of the NemesIIS flaw, already covered via The Hacker News.
- **How much water and electricity does AI use?** — OpenAI Blog. Sustainability/PR research piece, no security angle.
