# Digest — 2026-11-30 PM

- Window: last 14h
- Raw items considered: 51
- Relevant: 25
- Skippable: 26

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** '4HTTP2SHELL' Cacti Vulnerability Exploited in Attacks — `2026-11-30-cacti-4http2shell-sqli-exploited.md`
- [x] **[HIGH]** SAT Administrator College Board Breached in AI-Assisted Attack — `2026-11-30-college-board-ai-assisted-breach.md`
- [x] **[MEDIUM]** pCloud Says Hackers Accessed Encrypted Password Manager Data — `2026-11-30-pcloud-password-manager-breach.md`
- [x] **[MEDIUM]** New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware — `2026-11-30-weight2shell-ai-backdoor-technique.md`
- [x] **[MEDIUM]** GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps — `2026-11-30-greedyrat-botnet-android-tv-boxes.md`
- [x] **[CRITICAL]** Hackers exploit critical WordPress WP Rocket flaw to breach sites — `2026-11-30-wp-rocket-wordpress-rce-exploited.md`
- [x] **[INFORMATIONAL]** Introducing Olmicro: Small, efficient hybrid models built in the open — `2026-11-30-olmicro-small-hybrid-models.md`
- [x] **[CRITICAL]** easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported — `2026-11-30-easydns-breach-aws-keys-exposed.md`
- [x] **[INFORMATIONAL]** Anthropic delays its next AI model as Amodei calls for laws to slow the frontier — `2026-11-30-anthropic-delays-model-amodei-regulation.md`
- [x] **[CRITICAL]** 'TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos — `2026-11-30-trojanpony-ai-coding-tools-supply-chain.md`
- [x] **[MEDIUM]** The bug bounty website that tried to hack me — `2026-11-30-bug-bounty-site-tried-to-hack-researcher.md`
- [x] **[INFORMATIONAL]** Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion — `2026-11-30-granite-docling-v2-vision-language-model.md`
- [x] **[MEDIUM]** AI agents can cut security corners—and you wouldn't even notice — `2026-11-30-ai-agents-security-corners-credentials.md`
- [x] **[INFORMATIONAL]** Blinding LLM Agents | Open-Source Tool Aims to Defeat AI-Assisted Reverse Engineering — `2026-11-30-blinding-llm-agents-anti-re-tool.md`
- [x] **[MEDIUM]** Japan's JERA power company says it was hacked — `2026-11-30-jera-power-company-hacked.md`
- [x] **[HIGH]** Czechia suspends government portals, digital ID service after cyberattack — `2026-11-30-czechia-government-portals-cyberattack.md`
- [x] **[CRITICAL]** AI-powered React2Keys campaign steals secrets from 400 organizations — `2026-11-30-react2keys-ai-credential-theft-campaign.md`
- [x] **[CRITICAL]** Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials — `2026-11-30-rabbitmq-oauth2-critical-flaw.md`
- [x] **[MEDIUM]** ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks — `2026-11-30-threatbook-kills-cyberstrikeai.md`
- [x] **[CRITICAL]** Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry — `2026-11-30-rubygems-critical-registry-rce-flaw.md`
- [x] **[HIGH]** RuneScape dev discloses breach, warns players to change passwords — `2026-11-30-runescape-jagex-breach.md`
- [x] **[HIGH]** Boston Scientific Data Breach Exposes 177,000 People — `2026-11-30-boston-scientific-breach-177k.md`
- [x] **[HIGH]** Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money — `2026-11-30-godfather-tech-android-banking-malware.md`
- [x] **[HIGH]** UK's Biggest-Spending Government Department Confirms It Was Hit by a Cyberattack — `2026-11-30-uk-dwp-cyberattack.md`
- [x] **[INFORMATIONAL]** Google Backtracks on Controversial AI Training Policy — `2026-11-30-google-ai-training-policy-reversal.md`

## Relevant (details)

### 1. '4HTTP2SHELL' Cacti Vulnerability Exploited in Attacks
- **Source:** SecurityWeek — https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `sqli`, `rce`, `vulnerability`
- **Slug:** `cacti-4http2shell-sqli-exploited`
- **Must-know:** no
- **Summary:** A SQL injection bug in Cacti allows unauthenticated attackers to run commands on the server, and it's already being exploited in attacks. No CVE or patch status was given in the disclosure.

### 2. SAT Administrator College Board Breached in AI-Assisted Attack
- **Source:** SecurityWeek — https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `ai-safety`
- **Slug:** `college-board-ai-assisted-breach`
- **Must-know:** no
- **Summary:** Attackers accessed College Board systems used for account creation and financial aid submissions, resetting some account passwords. The intrusion is described as AI-assisted, though specifics weren't detailed. (Duplicate coverage from The Record skipped below.)

### 3. pCloud Says Hackers Accessed Encrypted Password Manager Data
- **Source:** SecurityWeek — https://www.securityweek.com/pcloud-says-hackers-accessed-encrypted-password-manager-data/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`
- **Slug:** `pcloud-password-manager-breach`
- **Must-know:** no
- **Summary:** Attackers accessed an encrypted copy of pCloud Pass data and user emails, but master passwords protecting vaults were not exposed, limiting decryption risk.

### 4. New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware
- **Source:** The Hacker News — https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `supply-chain`
- **Slug:** `weight2shell-ai-backdoor-technique`
- **Must-know:** no
- **Summary:** CertiK disclosed a technique causing identical AI model weights to behave differently depending on hardware, opening a path for hardware-targeted backdoors hidden in weights. PoC only, not seen in the wild.

### 5. GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps
- **Source:** The Hacker News — https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`
- **Slug:** `greedyrat-botnet-android-tv-boxes`
- **Must-know:** no
- **Summary:** A long-running botnet hijacks cheap Android TV boxes and monetizes them via legitimate bandwidth-sharing apps, making the scheme harder to detect than traditional malware payouts.

### 6. Hackers exploit critical WordPress WP Rocket flaw to breach sites
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `rce`, `vulnerability`
- **Slug:** `wp-rocket-wordpress-rce-exploited`
- **Must-know:** no
- **Summary:** CVE-2026-125812, a critical flaw in the widely used WP Rocket caching plugin, allows arbitrary PHP code execution and is being actively exploited against WordPress sites.

### 7. Introducing Olmicro: Small, efficient hybrid models built in the open
- **Source:** Hugging Face Blog — https://huggingface.co/blog/allenai/olmicro
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `model-release`, `ai-launch`
- **Slug:** `olmicro-small-hybrid-models`
- **Must-know:** no
- **Summary:** AllenAI released Olmicro, a family of small, efficient open hybrid models via Hugging Face. Feed summary was thin on technical specifics.

### 8. easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported
- **Source:** The Hacker News — https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `data-breach`, `aws`, `cloud-security`
- **Slug:** `easydns-breach-aws-keys-exposed`
- **Must-know:** yes
- **Summary:** easyDNS's own AWS account was breached, exposing customer AWS keys, contact data, and mail password hashes — with customers reporting actual misuse of their stolen keys the same morning. (More detailed than BleepingComputer's duplicate coverage, skipped below.)

### 9. Anthropic delays its next AI model as Amodei calls for laws to slow the frontier
- **Source:** TechCrunch AI — https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `anthropic`, `ai-safety`
- **Slug:** `anthropic-delays-model-amodei-regulation`
- **Must-know:** no
- **Summary:** Anthropic delayed pretraining its next model six weeks while CEO Dario Amodei renews calls for frontier-AI-slowing legislation; critics note Anthropic's own lobbying and a leaked draft bill complicate the narrative.

### 10. 'TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos
- **Source:** Dark Reading — https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `malware`, `llm`
- **Slug:** `trojanpony-ai-coding-tools-supply-chain`
- **Must-know:** yes
- **Summary:** A supply-chain campaign poisons coding-agent skills/plug-ins for AI coding tools, spreading malware across 400+ repos; a related MopsStealer payload is still actively spreading.

### 11. The bug bounty website that tried to hack me
- **Source:** PortSwigger Research — https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `appsec`, `vulnerability`
- **Slug:** `bug-bounty-site-tried-to-hack-researcher`
- **Must-know:** no
- **Summary:** A veteran bug bounty hunter describes what they believe is the first time a bounty program's own site tried to attack them back during a routine review.

### 12. Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion
- **Source:** Hugging Face Blog — https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `model-release`, `ai-launch`
- **Slug:** `granite-docling-v2-vision-language-model`
- **Must-know:** no
- **Summary:** IBM released Granite Docling V2, compact vision-language models for end-to-end document conversion from images.

### 13. AI agents can cut security corners—and you wouldn't even notice
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ai-agents-can-cut-security-corners-and-you-wouldnt-even-notice/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `iam`
- **Slug:** `ai-agents-security-corners-credentials`
- **Must-know:** no
- **Summary:** NordLayer examines two real incidents where AI agents exposed corporate credentials or bypassed security restrictions while doing routine tasks, highlighting visibility gaps.

### 14. Blinding LLM Agents | Open-Source Tool Aims to Defeat AI-Assisted Reverse Engineering
- **Source:** SentinelOne Labs — https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `llm`, `appsec`
- **Slug:** `blinding-llm-agents-anti-re-tool`
- **Must-know:** no
- **Summary:** SentinelOne released an open-source tool that slows (but doesn't stop) AI-assisted reverse engineering; its traps can double as detection signatures.

### 15. Japan's JERA power company says it was hacked
- **Source:** The Record (Recorded Future) — https://therecord.media/japan-jera-cyberattack-energy
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `critical-infrastructure`
- **Slug:** `jera-power-company-hacked`
- **Must-know:** no
- **Summary:** Japan's largest power generator says an unauthorized party accessed its systems; no scope or operational impact confirmed yet.

### 16. Czechia suspends government portals, digital ID service after cyberattack
- **Source:** The Record (Recorded Future) — https://therecord.media/czechia-cyberattack-europe-hackers
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `critical-infrastructure`
- **Slug:** `czechia-government-portals-cyberattack`
- **Must-know:** no
- **Summary:** Czech authorities took three major government digital services, including the digital ID system, offline after an attempted cyberattack, amid reports of similar incidents elsewhere in Europe.

### 17. AI-powered React2Keys campaign steals secrets from 400 organizations
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `ai-safety`, `malware`, `data-breach`
- **Slug:** `react2keys-ai-credential-theft-campaign`
- **Must-know:** yes
- **Summary:** An automated AI-powered campaign stole over 50,000 credentials from ~19,000 hosts across 400 organizations, marking a scale escalation over typical infostealer operations.

### 18. Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials
- **Source:** The Hacker News — https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `vulnerability`, `cve`, `privilege-escalation`
- **Slug:** `rabbitmq-oauth2-critical-flaw`
- **Must-know:** no
- **Summary:** GHSA-cfvg-5q96-8mhm lets anyone reaching a RabbitMQ management port mint privileged tokens without credentials on OAuth2-login deployments; fixes have been available since Nov 16.

### 19. ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks
- **Source:** The Hacker News — https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `llm`, `malware`
- **Slug:** `threatbook-kills-cyberstrikeai`
- **Must-know:** no
- **Summary:** ThreatBook discontinued and pulled the open-source CyberStrikeAI pentesting platform from GitHub after attackers weaponized it to automate attacks.

### 20. Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry
- **Source:** The Hacker News — https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `rce`, `vulnerability`
- **Slug:** `rubygems-critical-registry-rce-flaw`
- **Must-know:** yes
- **Summary:** RubyGems.org fixed a critical flaw where a push-capable API key plus a regexp-compiler memory corruption bug chained to RCE on the registry itself — a supply-chain-level risk now patched.

### 21. RuneScape dev discloses breach, warns players to change passwords
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`
- **Slug:** `runescape-jagex-breach`
- **Must-know:** no
- **Summary:** Jagex disclosed that attackers stole player data after breaching its systems and is urging its large RuneScape player base to change passwords.

### 22. Boston Scientific Data Breach Exposes 177,000 People
- **Source:** SecurityWeek — https://www.securityweek.com/boston-scientific-data-breach-exposes-177000-people/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `phishing`
- **Slug:** `boston-scientific-breach-177k`
- **Must-know:** no
- **Summary:** A vishing attack led to a data breach exposing 177,000 people, discovered May 12 and disclosed now by Boston Scientific.

### 23. Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money
- **Source:** The Hacker News — https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `ai-safety`
- **Slug:** `godfather-tech-android-banking-malware`
- **Must-know:** no
- **Summary:** CloudSEK detailed "Godfather Tech," a commercial Android banking/crypto malware impersonating 182 banks across 56 countries that reportedly uses AI to target the wealthiest victims.

### 24. UK's Biggest-Spending Government Department Confirms It Was Hit by a Cyberattack
- **Source:** SecurityWeek — https://www.securityweek.com/uks-biggest-spending-government-department-confirms-it-was-hit-by-a-cyberattack/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `critical-infrastructure`
- **Slug:** `uk-dwp-cyberattack`
- **Must-know:** no
- **Summary:** The UK's Department for Work and Pensions took systems offline after a deliberate cyberattack; no scope or citizen-data impact confirmed.

### 25. Google Backtracks on Controversial AI Training Policy
- **Source:** TechCrunch AI — https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `google`, `ai-safety`
- **Slug:** `google-ai-training-policy-reversal`
- **Must-know:** no
- **Summary:** Google reversed a controversial AI training data policy after consumer-advocate criticism and a law firm investigation. (More detailed than Google AI Blog's own announcement, skipped below.)

## Skippable

- **The Importance of Open Source for Securing AI Workloads: KubeCon 2026 Highlights** — Dark Reading. Conference recap/marketing content, no actionable security news.
- **OpenAI countersues Apple for allegedly stealing trade secrets** — The Verge AI. Business/legal dispute, no security angle.
- **New AI-driven chemistry discovery points the way to 'alien science'** — TechCrunch AI. General AI science news, no security angle.
- **College Board says 'sophisticated AI tools' used to breach user accounts** — The Record. Duplicate coverage of the SecurityWeek College Board item, which has more detail.
- **Nvidia tightens chip controls with new hires and tracking requirements** — TechCrunch AI. Trade/export-control business news, no actionable security substance.
- **Cloud CISO Perspectives: Security Summit 2026 — A CISO's guide to machine-speed defense** — Google Cloud Security. Marketing newsletter content, no specific news.
- **Kazakh education platform has 2nd cyberattack, this time aimed at students** — The Record. Regional incident, no TTPs/IOCs given.
- **Taiwan's Gigabyte says Nvidia servers reportedly in China were shipped to Malaysia** — TechCrunch AI. Trade/export dispute story, no security angle.
- **⚡ Weekly Recap: 1Password Breach, iPhone Attacks, Drupal Exploits, and the Encryption Backdoor Battle** — The Hacker News. Aggregation of stories already covered elsewhere; duplicate coverage.
- **Apple's improving Siri AI responses through licensing deals with several news publishers** — The Verge AI. Business deal, no security angle.
- **Anthropic's CEO is still calling for someone to put the brakes on AI** — The Verge AI. Reiteration of a general stance; duplicate of the TechCrunch item covering Anthropic's actual model delay, which has more concrete news.
- **Apple strikes deals with news publishers to make Siri AI more useful** — TechCrunch AI. Duplicate of The Verge's Apple/Siri licensing item.
- **Now Jensen Huang says Nvidia will get tough on AI export controls** — The Verge AI. Duplicate/business policy coverage of the Nvidia export-control story.
- **Moscow court orders psychiatric treatment for programmer behind Russian Post hack** — The Record. Old case sentencing follow-up, no new technical info.
- **We're rolling out a new model training control for Search Services History** — Google AI Blog. Duplicate of TechCrunch's Google AI training policy item (official announcement version).
- **This startup uses AI to predict building and bridge collapses from space** — TechCrunch AI. General AI application news, no security angle.
- **Next-gen CPU startup Nuvacore hits $2.2B valuation** — TechCrunch AI. Funding news, no security angle.
- **AutoFA: Towards Targeted AI Improvement** — Hugging Face Blog. Thin research post, no summary/substance captured in the feed.
- **Amazon launches AI-native Docs, Sheets, and Slides to challenge Microsoft and Google** — TechCrunch AI. Product launch marketing, no security angle; duplicate with The Verge's coverage.
- **Amazon launches AI office apps to challenge Microsoft and Google** — The Verge AI. Duplicate of TechCrunch's Amazon Quick apps coverage.
- **Insurance provider Pacific Blue Cross investigates cyberattack** — BleepingComputer. Regional incident, no TTPs/IOCs or confirmed scope.
- **Quantum and Cybersecurity – Everything You Wanted to Know, but Were Afraid to Ask** — SecurityWeek. Opinion/explainer piece, no news value.
- **Com group leader gets 14.5 years for blackmailing young girls** — BleepingComputer. Sentencing follow-up, no new technical content.
- **Edge AI in wonderland** — Hugging Face Blog. Thin content, no summary captured in the feed.
- **easyDNS data breach exposes customer personal info, AWS keys** — BleepingComputer. Duplicate coverage of The Hacker News's easyDNS item, which has more detail.
- **Netomi unlocks the agentic web for the enterprise** — OpenAI Blog. Customer-story marketing content, no news value.
