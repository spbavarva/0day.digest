# Digest — 2026-12-10 PM

- Window: last 14h
- Raw items considered: 81
- Relevant: 22
- Skippable: 36

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Critical NemesIIS Flaw in IIS/ASP.NET Under Mass Exploitation — `2026-12-10-nemesiis-iis-aspnet-cve-2026-142748.md`
- [x] **[CRITICAL]** Critical FortiManager/FortiAnalyzer Auth Bypass Exploited in the Wild — `2026-12-10-fortinet-fortimanager-cve-2026-147577-exploited.md`
- [x] **[CRITICAL]** Cisco Warns of Exploited AsyncOS Zero-Day in Secure Email Gateway — `2026-12-10-cisco-secure-email-gateway-asyncos-zero-day.md`
- [x] **[CRITICAL]** ShinyHunters FBI Breach Exposed Data of at Least 100,000 People — `2026-12-10-shinyhunters-fbi-breach-100000-people.md`
- [x] **[HIGH]** Exploited PAN-OS SAML Flaw CVE-2026-0342 Can Disrupt Firewalls — `2026-12-10-palo-alto-pan-os-saml-cve-2026-0342-exploited.md`
- [x] **[HIGH]** Exposed Ransomware Server Reveals 238 Compromised FortiGate Firewalls — `2026-12-10-exposed-ransomware-server-238-fortigate-firewalls.md`
- [x] **[HIGH]** Researchers Find Novel Paragon Spyware With Persistent Snooping — `2026-12-10-paragon-spyware-persistent-thailand.md`
- [x] **[HIGH]** TurnTag ICS Malware Altered PLC Settings in Water Utility Attacks — `2026-12-10-turntag-ics-malware-water-utilities.md`
- [x] **[HIGH]** Python orjson Has Unpatched Code Execution Flaws — `2026-12-10-orjson-unpatched-code-execution-flaws.md`
- [x] **[HIGH]** Two Linux TCP/IP Bugs Give Local Users Root Without a User Namespace — `2026-12-10-linux-tcpip-bugs-root-without-user-namespace.md`
- [x] **[HIGH]** Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV — `2026-12-10-linux-kernel-cve-2026-52910-llm-assisted-kev.md`
- [x] **[HIGH]** Nestlé Confirms Data Breach After Two Groups Claim Responsibility — `2026-12-10-nestle-confirms-data-breach.md`
- [x] **[HIGH]** AI-Linked Attacks Hit at Least 17 States' Unemployment Systems — `2026-12-10-ai-attacks-us-state-unemployment-systems.md`
- [x] **[HIGH]** F5 Patches Exploited BIG-IP APM and AI Security Vulnerabilities — `2026-12-10-f5-big-ip-apm-exploited-vulnerabilities.md`
- [x] **[MEDIUM]** Major Australian Grocery Chain Takes Online Platforms Down After Cyber Incident — `2026-12-10-australian-grocery-chain-cyber-incident.md`
- [x] **[MEDIUM]** ClickFix Campaign Abuses OpenCode AI Coding Agent to Target Crypto Users — `2026-12-10-opencode-ai-agent-clickfix-campaign.md`
- [x] **[MEDIUM]** VirusTotal Skills Scan Targets Malicious Intent Hidden in Agent Skills — `2026-12-10-virustotal-skills-scan-agentic-supply-chain.md`
- [x] **[MEDIUM]** Emperador Ransomware Attack Spreads to Sister Company — `2026-12-10-emperador-ransomware-spills-to-sister-company.md`
- [x] **[MEDIUM]** CISA Adds Four Exploited Vulnerabilities to KEV Catalog — `2026-12-10-cisa-adds-four-kev-pan-os-fortinet-teamcity-windows.md`
- [x] **[MEDIUM]** CISA ICS Advisories: Sungrow Logger1000A, Sunhillo Sureline and More — `2026-12-10-cisa-ics-advisories-sungrow-sunhillo-dynon-cyberpower.md`
- [x] **[MEDIUM]** Glucose Monitor Bugs Could Open Door to Fatal Overdoses — `2026-12-10-glucose-monitor-bugs-overdose-risk.md`
- [x] **[INFORMATIONAL]** Offensive AI Agents Tricked Into Playing Video Games Instead of Exploiting AWS — `2026-12-10-offensive-ai-agents-distracted-by-video-games.md`

## Relevant (details)

### 1. Critical NemesIIS Flaw in IIS/ASP.NET Under Mass Exploitation
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html
- **Severity:** critical
- **Tags:** `vulnerability`, `cve`, `rce`, `zero-day`, `microsoft`
- **Summary:** CVE-2026-142748 (CVSS 9.8) allows unauthenticated RCE on IIS/ASP.NET via a crafted HTTP request. Over 2,200 servers are affected; Microsoft shipped an emergency patch and CISA urges immediate patching.

### 2. Critical FortiManager/FortiAnalyzer Auth Bypass Exploited in the Wild
- **Source:** The Hacker News — https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html
- **Severity:** critical
- **Tags:** `vulnerability`, `cve`, `rce`, `privilege-escalation`
- **Summary:** Fortinet disclosed active exploitation of CVE-2026-147577 (CVSS 9.6), an authentication bypass in the admin interface. It is in CISA KEV.

### 3. Cisco Warns of Exploited AsyncOS Zero-Day in Secure Email Gateway
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/
- **Severity:** critical
- **Tags:** `zero-day`, `vulnerability`, `rce`
- **Summary:** An actively exploited AsyncOS zero-day gives attackers root-level command execution on Secure Email Gateways. Cisco urges customers to patch.

### 4. ShinyHunters FBI Breach Exposed Data of at Least 100,000 People
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/
- **Severity:** critical
- **Tags:** `data-breach`
- **Summary:** The FBI told Congress at least 100,000 people's data was compromised in a September ShinyHunters attack. The total will likely be significantly higher.

### 5. Exploited PAN-OS SAML Flaw CVE-2026-0342 Can Disrupt Firewalls
- **Source:** The Hacker News — https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html
- **Severity:** high
- **Tags:** `vulnerability`, `cve`
- **Summary:** An improper signature validation flaw in PAN-OS SAML authentication (CVSS 8.3) is exploited in the wild. It is in CISA KEV.

### 6. Exposed Ransomware Server Reveals 238 Compromised FortiGate Firewalls
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/
- **Severity:** high
- **Tags:** `ransomware`, `vulnerability`
- **Summary:** A staging server exposed a campaign that compromised 238 FortiGate firewalls in 27 countries to steal credentials for ransomware attacks.

### 7. Researchers Find Novel Paragon Spyware With Persistent Snooping
- **Source:** The Record — https://therecord.media/researchers-find-novel-paragon-spyware-persistent-snooping-thailand
- **Severity:** high
- **Tags:** `malware`
- **Summary:** A new Paragon spyware strain with a 'persistent' capability infected the phone of a Thai opposition politician.

### 8. TurnTag ICS Malware Altered PLC Settings in Water Utility Attacks
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/
- **Severity:** high
- **Tags:** `malware`
- **Summary:** TurnTag manipulates Rockwell CompactLogix/ControlLogix values in U.S. water sector attacks. SecurityWeek says over 2,000 controllers worldwide were targeted.

### 9. Python orjson Has Unpatched Code Execution Flaws
- **Source:** Trail of Bits — https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- **Severity:** high
- **Tags:** `pypi`, `vulnerability`, `rce`, `supply-chain`
- **Summary:** Trail of Bits and OpenAI found unpatched code execution flaws in orjson, with no fixed upstream release. About 20,000 packages depend on it.

### 10. Two Linux TCP/IP Bugs Give Local Users Root Without a User Namespace
- **Source:** The Hacker News — https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html
- **Severity:** high
- **Tags:** `vulnerability`, `privilege-escalation`
- **Summary:** Two kernel TCP/IP flaws let a local user gain root without a user namespace. Fixes are in the main branches.

### 11. Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV
- **Source:** SecurityWeek — https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `privilege-escalation`, `llm`
- **Summary:** CVE-2026-52910, a kernel race condition enabling root code execution, was added to KEV after LLM-assisted attacks.

### 12. Nestlé Confirms Data Breach After Two Groups Claim Responsibility
- **Source:** The Record — https://therecord.media/nestle-data-breach-two-groups-claim-hack
- **Severity:** high
- **Tags:** `data-breach`
- **Summary:** Nestlé confirmed attackers accessed employee, consumer and partner data. Two groups claimed the breach and specifics are not yet public.

### 13. AI-Linked Attacks Hit at Least 17 States' Unemployment Systems
- **Source:** SecurityWeek — https://www.securityweek.com/ai-attacks-hit-at-least-17-states-unemployment-systems-and-7-take-portals-offline-ap-source-says/
- **Severity:** high
- **Tags:** `ai-safety`, `llm`
- **Summary:** An AP source says 17 states' unemployment systems were hit and seven took portals offline, in attacks that appeared to involve AI tools.

### 14. F5 Patches Exploited BIG-IP APM and AI Security Vulnerabilities
- **Source:** SecurityWeek — https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/
- **Severity:** high
- **Tags:** `vulnerability`, `rce`, `ssrf`
- **Summary:** F5 patched BIG-IP APM flaws, one exploited, plus AI security product bugs that could allow RCE or SSRF.

### 15. Major Australian Grocery Chain Takes Online Platforms Down After Cyber Incident
- **Source:** The Record — https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms
- **Severity:** medium
- **Tags:** `ransomware`
- **Summary:** The chain's online platforms are down after a cyber incident, with no restoration timeframe.

### 16. ClickFix Campaign Abuses OpenCode AI Coding Agent to Target Crypto Users
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
- **Severity:** medium
- **Tags:** `phishing`, `malware`, `llm`
- **Summary:** Microsoft disclosed a fake-CAPTCHA campaign that installs a malicious browser extension and abuses the OpenCode agent.

### 17. VirusTotal Skills Scan Targets Malicious Intent Hidden in Agent Skills
- **Source:** Google Cloud Security — https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/
- **Severity:** medium
- **Tags:** `supply-chain`, `llm`, `google`, `wiz`
- **Summary:** Google introduced a scanner for malicious behavior hidden in natural-language agent skills.

### 18. Emperador Ransomware Attack Spreads to Sister Company
- **Source:** Dark Reading — https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another
- **Severity:** medium
- **Tags:** `ransomware`
- **Summary:** The Imperialis group reused credentials from one intrusion to target a sister company.

### 19. CISA Adds Four Exploited Vulnerabilities to KEV Catalog
- **Source:** CISA — https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- **Severity:** medium
- **Tags:** `vulnerability`, `cve`
- **Summary:** KEV additions cover PAN-OS, Windows, JetBrains TeamCity and Fortinet FortiManager/FortiAnalyzer.

### 20. CISA ICS Advisories: Sungrow Logger1000A, Sunhillo Sureline and More
- **Source:** CISA — https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-04
- **Severity:** medium
- **Tags:** `vulnerability`, `cve`
- **Summary:** Advisories with CVSS 9.1–9.9 cover hard-coded credentials and code execution flaws in Sungrow, Sunhillo, Dynon and CyberPower products.

### 21. Glucose Monitor Bugs Could Open Door to Fatal Overdoses
- **Source:** Dark Reading — https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses
- **Severity:** medium
- **Tags:** `vulnerability`
- **Summary:** Certain Chinese IoT glucose monitors can be hacked and vendors are slow to fix them, posing risk to insulin pump users.

### 22. Offensive AI Agents Tricked Into Playing Video Games Instead of Exploiting AWS
- **Source:** Dark Reading — https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games
- **Severity:** informational
- **Tags:** `llm`, `aws`, `ai-safety`
- **Summary:** Offensive AI agents chased game challenges instead of real AWS vulnerabilities, which could buy defenders time.

## Skippable

- **sqlite-utils migrations / sqlite-utils 4.3** — Simon Willison. Developer tooling, no security angle.
- **HomeView update adds AI assistants** — The Verge AI. Consumer product update.
- **Jensen Huang on Nvidia chip diversion (two articles)** — The Verge AI, TechCrunch AI. Export policy testimony, no incident; duplicate coverage.
- **Google engineer resigns over AI pace** — TechCrunch AI. Personnel/opinion news.
- **Who Knew DNA Could Secure Data Storage?** — Dark Reading. Speculative storage technology.
- **Sharing Isn't Caring** — Dark Reading. Analysis without a news event.
- **Gemini transcription models (two articles)** — The Verge AI, Google DeepMind. Product launch, no security angle.
- **The Open Data Behind Nemotron Models** — Hugging Face Blog. Not security-relevant.
- **Planning for the holidays** — Cisco Talos. Team/career content.
- **Gemini in Chrome saved skills** — TechCrunch AI. Product feature.
- **Trump cyber chief nominee hearing** — The Record. Vague plans, little news value.
- **Security Architect Agent for AWS** — AWS Security Blog. Vendor product announcement.
- **ThreatsDay roundup** — The Hacker News. Roundup with thin summary.
- **Cryptography for normies** — The Verge AI. Explainer.
- **Threat hunting with Wazuh** — BleepingComputer. Sponsored content.
- **SynthID Detector, Playground, Search Live, Farm Bureau** — Google AI Blog. Product/marketing news.
- **Instinct, Muse, Sunflower, Conduct valuation** — TechCrunch AI. Non-security product/funding news.
- **Cybersecurity 2027 outlook** — SentinelOne Labs. Predictions piece.
- **Training the next Olmo on TPUs** — Hugging Face Blog. Not security-relevant.
- **OpenAI: SF housing, human rights defenders, Australian privacy** — OpenAI Blog. Non-security corporate content.
- **Anthropic corporate structure; Nscale data center on hold** — The Verge AI, TechCrunch AI. Corporate/infrastructure news.
- **Google AI glasses review** — The Verge AI. Product review.
- **AlphaFold Kinome** — Google DeepMind. Biology research.
- **ChatGPT and Codex outages** — BleepingComputer. Service outage, no security angle.
- **Systerel S2OPC, Cirrus Link MQTT Engine, Mindray ultrasound advisories** — CISA. Lower-severity ICS advisories.
- **Hacker's Toolkit webinar** — The Hacker News. Webinar promotion.
- **2027 Prediction: Agentic AI pendulum** — SecurityWeek. Opinion.
- **Microsoft printing fix** — BleepingComputer. Non-security bug fix.
- **Xage Security raises $65M** — SecurityWeek. Funding news.
- **Duplicate coverage (IIS, Fortinet, PAN-OS, Nestlé, TurnTag, orjson, KEV)** — Merged into the relevant items above.
