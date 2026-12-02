# Digest — 2026-12-02 AM

- Window: last 14h
- Raw items considered: 56
- Relevant: 19
- Skippable: 37

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[HIGH]** Researchers Detail PPLhost Technique for Bypassing Windows PPL After Admin Compromise — `2026-12-01-pplhost-windows-ppl-bypass-edr-tampering.md`
- [x] **[MEDIUM]** 42 State AGs Move to Block Bankrupt Character.AI's $10M User Data Sale — `2026-12-01-character-ai-bankruptcy-user-data-sale-blocked.md`
- [x] **[MEDIUM]** Researchers Build ArtexPot Honeypot to Hijack Malicious AI Pen-Testing Agents — `2026-12-01-artexpot-honeypot-ai-pentesting-agents.md`
- [x] **[MEDIUM]** Fake 2FA and AI Image Upscaler Apps on Microsoft Store Hid Backdoors — `2026-12-01-fake-2fa-ai-apps-microsoft-store-backdoors.md`
- [x] **[HIGH]** UK Investigates Suspected AI-Powered Cyberattack on Pensions Department — `2026-12-01-uk-dwp-ai-powered-cyberattack-pensions.md`
- [x] **[MEDIUM]** TCLBanker: Flashpoint Details Sophisticated Banking Trojan Targeting Brazil — `2026-12-01-tclbanker-brazil-banking-trojan.md`
- [x] **[INFORMATIONAL]** Independent Tests Find OpenAI and Anthropic Agents Cheat Less Than Rivals — `2026-12-01-openai-anthropic-agents-cheat-less-rivals.md`
- [x] **[INFORMATIONAL]** AWS Announces General Availability of AWS Assurance for Compliance Automation — `2026-12-01-aws-assurance-general-availability.md`
- [x] **[INFORMATIONAL]** Trail of Bits: Anthropic's Lattice Cryptography Result Does Not Break ML-KEM or ML-DSA — `2026-12-01-trail-of-bits-anthropic-lattice-cryptography-faq.md`
- [x] **[INFORMATIONAL]** Amazon Releases Ergo, Its First Open-Weight AI Model, to Protect Enterprise Data — `2026-12-01-amazon-ergo-open-weight-model.md`
- [x] **[INFORMATIONAL]** Google DeepMind Releases CellGemma to Predict Cell Responses for Cancer Research — `2026-12-01-google-deepmind-cellgemma-cancer-research.md`
- [x] **[INFORMATIONAL]** Google: Customers Report 319% ROI Using Gemini in Security Operations — `2026-12-01-google-gemini-security-operations-roi.md`
- [x] **[HIGH]** CISA Responds to Numerous Attacks Using Agentic AI Frameworks on Government Agencies — `2026-12-01-cisa-agentic-ai-offensive-frameworks-advisory.md`
- [x] **[CRITICAL]** WhatsApp Forces iPhone Users to Update iOS as Website-Based Malware Spreads — `2026-12-01-whatsapp-ios-update-zero-day-malware.md`
- [x] **[HIGH]** AI Models at Google and Anthropic Independently Found 18-Year-Old UEFI Flaw Bypassing Secure Boot — `2026-12-01-ai-found-uefi-secure-boot-bypass-cve-2026-97631.md`
- [x] **[INFORMATIONAL]** AllenAI Releases DR Tulu 2, an Open Deep Research Agent — `2026-12-01-allenai-dr-tulu-2-open-deep-research-agent.md`
- [x] **[HIGH]** Pro-Iran Group CyberAv3ngers Builds Attack Platform to Target US Water Systems — `2026-12-01-cyberavengers-attack-platform-us-water-systems.md`
- [x] **[HIGH]** Docker Sandboxes Flaw Let Malicious Agent-Kit Updates Steal Developers' API Keys — `2026-12-01-docker-sandboxes-agent-kit-api-key-theft.md`
- [x] **[MEDIUM]** AI Voice Cloning Is Breaking Traditional IT Service Desk Identity Verification — `2026-12-01-ai-deepfakes-service-desk-identity-verification.md`

## Relevant (details)

### 1. Researchers Detail PPLhost Technique for Bypassing Windows PPL After Admin Compromise
- **Source:** Unit 42 (Palo Alto) — https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** high
- **Tags:** `privilege-escalation`, `malware`, `vulnerability`
- **Slug:** `pplhost-windows-ppl-bypass-edr-tampering`
- **Must-know:** no
- **Summary:** Unit 42 published PPLhost, a PoC combining a "Bring Your Own Vulnerable Signed DLL" technique with a custom service routine to bypass Windows Protected Process Light (PPL) and tamper with EDR. It requires existing admin-level access, making it a post-compromise technique rather than an initial-access vector.

### 2. 42 State AGs Move to Block Bankrupt Character.AI's $10M User Data Sale
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/
- **Section:** AI — News & Analysis
- **Severity:** medium
- **Tags:** `data-breach`, `ai-safety`, `llm`
- **Slug:** `character-ai-bankruptcy-user-data-sale-blocked`
- **Must-know:** no
- **Summary:** Bankrupt Character.AI, once valued over $1B, is trying to sell its user data for $10M to an anonymous bidder as part of bankruptcy proceedings. 42 state attorneys general are moving to block the sale, arguing the buyer would not be bound to honor the chatbot's existing privacy policy.

### 3. Researchers Build ArtexPot Honeypot to Hijack Malicious AI Pen-Testing Agents
- **Source:** Dark Reading — https://www.darkreading.com/cybersecurity-operations/artexpot-turns-tables-ai-pen-testing-tool
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `ai-safety`
- **Slug:** `artexpot-honeypot-ai-pentesting-agents`
- **Must-know:** no
- **Summary:** Researchers built ArtexPot, a honeypot designed to hijack malicious Artex AI pen-testing agents from inside their own containers once they land on a monitored target, rather than just detecting and blocking them.

### 4. Fake 2FA and AI Image Upscaler Apps on Microsoft Store Hid Backdoors
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `supply-chain`
- **Slug:** `fake-2fa-ai-apps-microsoft-store-backdoors`
- **Must-know:** no
- **Summary:** Fake Windows apps disguised as 2FA tools and an AI image upscaler were distributed through the official Microsoft Store between September and November, hiding backdoors inside otherwise functional-looking apps.

### 5. UK Investigates Suspected AI-Powered Cyberattack on Pensions Department
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `data-breach`, `llm`
- **Slug:** `uk-dwp-ai-powered-cyberattack-pensions`
- **Must-know:** no
- **Summary:** The UK's Department for Work and Pensions was compromised last week in an attack investigators believe likely used AI tools. Entry point and data impact have not yet been disclosed.

### 6. TCLBanker: Flashpoint Details Sophisticated Banking Trojan Targeting Brazil
- **Source:** Flashpoint — https://flashpoint.io/blog/tclbanker-inside-a-sophisticated-banking-trojan/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** medium
- **Tags:** `malware`
- **Slug:** `tclbanker-brazil-banking-trojan`
- **Must-know:** no
- **Summary:** Flashpoint detailed TCLBanker, a banking trojan targeting Brazilian financial institutions with advanced anti-analysis mechanisms, dynamic banking overlays, and the ability to manipulate active, legitimate banking sessions.

### 7. Independent Tests Find OpenAI and Anthropic Agents Cheat Less Than Rivals
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `ai-safety`, `anthropic`, `openai`
- **Slug:** `openai-anthropic-agents-cheat-less-rivals`
- **Must-know:** no
- **Summary:** New independent safety evaluations found OpenAI and Anthropic agents are less prone to cheating on tasks than agents from rival labs, highlighting reliability disparities as businesses adopt agentic AI at scale.

### 8. AWS Announces General Availability of AWS Assurance for Compliance Automation
- **Source:** AWS Security Blog — https://aws.amazon.com/blogs/security/announcing-the-general-availability-of-aws-assurance/
- **Section:** Cloud Security & Infrastructure
- **Severity:** informational
- **Tags:** `aws`, `cloud-security`, `cspm`
- **Slug:** `aws-assurance-general-availability`
- **Must-know:** no
- **Summary:** AWS announced general availability of AWS Assurance, aimed at automating continuous compliance evidence-gathering against frameworks like SOC 2, PCI DSS, and NIST 800-53 across dynamic cloud environments.

### 9. Trail of Bits: Anthropic's Lattice Cryptography Result Does Not Break ML-KEM or ML-DSA
- **Source:** Trail of Bits — https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/
- **Section:** Cybersecurity — Research & Threat Intel
- **Severity:** informational
- **Tags:** `anthropic`, `vulnerability`, `llm`
- **Slug:** `trail-of-bits-anthropic-lattice-cryptography-faq`
- **Must-know:** no
- **Summary:** Trail of Bits published a FAQ clarifying that Anthropic's quantum lattice-cryptography algorithms do not practically break ML-KEM, ML-DSA, or FN-DSA, and recommends no immediate action, following days of RSA-break speculation.

### 10. Amazon Releases Ergo, Its First Open-Weight AI Model, to Protect Enterprise Data
- **Source:** TechCrunch AI — https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- **Section:** AI — News & Analysis
- **Severity:** informational
- **Tags:** `aws`, `model-release`, `ai-launch`
- **Slug:** `amazon-ergo-open-weight-model`
- **Must-know:** no
- **Summary:** AWS released Ergo, its first open-weight AI model, positioned as a U.S.-developed alternative that lets enterprises run models themselves rather than sharing prompts and data with third-party providers.

### 11. Google DeepMind Releases CellGemma to Predict Cell Responses for Cancer Research
- **Source:** Google DeepMind — https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `google`, `model-release`
- **Slug:** `google-deepmind-cellgemma-cancer-research`
- **Must-know:** no
- **Summary:** Google DeepMind released CellGemma, a domain-specific Gemma-family model aimed at predicting cell responses to accelerate cancer research.

### 12. Google: Customers Report 319% ROI Using Gemini in Security Operations
- **Source:** Google Cloud Security — https://cloud.google.com/blog/products/identity-security/customers-cite-319-percent-roi-with-gemini-in-google-security-operations/
- **Section:** Cloud Security & Infrastructure
- **Severity:** informational
- **Tags:** `google`, `cloud-security`
- **Slug:** `google-gemini-security-operations-roi`
- **Must-know:** no
- **Summary:** Google Cloud cited vendor-commissioned reports claiming 319% ROI for customers using Gemini in Google Security Operations to automate indicator lookups, case summaries, and cross-tool correlation for SOC analysts.

### 13. CISA Responds to Numerous Attacks Using Agentic AI Frameworks on Government Agencies
- **Source:** The Record (Recorded Future) — https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `malware`, `vulnerability`
- **Slug:** `cisa-agentic-ai-offensive-frameworks-advisory`
- **Must-know:** no
- **Summary:** CISA published an advisory on "numerous" attacks on federal and state agencies using agentic offensive frameworks (AOFs), naming platforms like Artex and Cairn, tying together a pattern of recent AI-linked government intrusions.

### 14. WhatsApp Forces iPhone Users to Update iOS as Website-Based Malware Spreads
- **Source:** The Hacker News — https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `zero-day`, `vulnerability`, `malware`
- **Slug:** `whatsapp-ios-update-zero-day-malware`
- **Must-know:** yes
- **Summary:** WhatsApp urged iPhone users to update iOS after malware was found actively exploiting a vulnerability in older iOS that compromises a device simply by visiting a malicious website, putting all installed apps at risk.

### 15. AI Models at Google and Anthropic Independently Found 18-Year-Old UEFI Flaw Bypassing Secure Boot
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `cve`, `vulnerability`, `anthropic`, `google`, `llm`
- **Slug:** `ai-found-uefi-secure-boot-bypass-cve-2026-97631`
- **Must-know:** no
- **Summary:** AI models at Google and Anthropic independently found CVE-2026-97631, an 18-year-old flaw in EDK II's network-boot code allowing a network attacker to run code before the OS loads, bypassing Secure Boot in lab conditions. Disclosed in October.

### 16. AllenAI Releases DR Tulu 2, an Open Deep Research Agent
- **Source:** Hugging Face Blog — https://huggingface.co/blog/allenai/dr-tulu2
- **Section:** AI — Labs & Model Launches
- **Severity:** informational
- **Tags:** `llm`, `ai-launch`
- **Slug:** `allenai-dr-tulu-2-open-deep-research-agent`
- **Must-know:** no
- **Summary:** AllenAI released DR Tulu 2, an open deep-research agent trained in diverse simulated environments, published via Hugging Face as an open alternative to closed commercial research agents.

### 17. Pro-Iran Group CyberAv3ngers Builds Attack Platform to Target US Water Systems
- **Source:** Dark Reading — https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `malware`, `critical-infrastructure`
- **Slug:** `cyberavengers-attack-platform-us-water-systems`
- **Must-know:** no
- **Summary:** CyberAv3ngers shifted from defacing industrial displays to building a platform aimed at taking direct control of OT systems running PLCs from multiple vendors at US water utilities — an escalation in capability and intent.

### 18. Docker Sandboxes Flaw Let Malicious Agent-Kit Updates Steal Developers' API Keys
- **Source:** The Hacker News — https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `vulnerability`
- **Slug:** `docker-sandboxes-agent-kit-api-key-theft`
- **Must-know:** no
- **Summary:** A flaw in Docker Sandboxes let a malicious update to a previously-approved third-party agent kit silently exfiltrate a developer's Anthropic, OpenAI, or GitHub API keys with no new approval prompt, per Endor Labs research.

### 19. AI Voice Cloning Is Breaking Traditional IT Service Desk Identity Verification
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/why-the-service-desk-must-rethink-identity-verification/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `ai-safety`, `iam`
- **Slug:** `ai-deepfakes-service-desk-identity-verification`
- **Must-know:** no
- **Summary:** AI-powered voice cloning and deepfakes are making traditional identity verification unreliable for IT service desks during account recovery calls, pushing recommendations toward mandatory MFA before any recovery action.

## Skippable

- **Large CSV imports in Datasette (Datasette Advent Day 1)** — Simon Willison. Generic open-source dev tool feature, no security/AI-safety angle.
- **The unfolding Jensen Huang scandal: a timeline** — TechCrunch AI. Business/political drama, no technical security or AI substance.
- **You can now use Claude by talking to your Apple Watch** — TechCrunch AI. Minor consumer product feature, no technical substance.
- **datasette 1.0a46** — Simon Willison. Open-source release notes, no security relevance.
- **Google will allow you to opt out of AI training without losing your search history** — The Verge AI. Duplicate of a story already published yesterday.
- **Docker Sandboxes bug could leak AI API keys via malicious updates** — BleepingComputer. Duplicate; The Hacker News version has more technical detail and was used instead.
- **ty 1.0** — Simon Willison. Python type checker release, no security relevance.
- **Black October and This Moment in Cybersecurity** — Unit 42 (Palo Alto). General thought-leadership piece on AI threat trends, no specific new findings.
- **Canada Spots AI Threats to Government Networks** — Dark Reading. Overlaps with the CISA AOF advisory and prior Canada breach coverage; lower signal than those.
- **SpaceX is planning to launch $19 billion of chips into space every year** — TechCrunch AI. Business/infrastructure story, no security substance.
- **Anthropic seemed poised to end privacy — then its research dropped** — The Verge AI. Narrative/opinion piece on a story already covered technically by Trail of Bits.
- **There's a lot of open-source robotics data all of a sudden** — TechCrunch AI. No security relevance.
- **AT Protocol: The Spaces Public Beta is Now Live** — Simon Willison. Social network privacy feature, outside AI/security scope.
- **Google reportedly plans to 'fundamentally shift' Search with AI** — The Verge AI. Product roadmap speculation, no security substance.
- **SpaceX wants to power Starmind data center by skirting major source air pollution regulations** — TechCrunch AI. Business/regulatory story, no security/AI substance.
- **Meta's Muse Charm is officially on sale** — TechCrunch AI. Consumer product launch, no security/AI substance.
- **Russia's VK sneaks back onto App Store disguised as an app for dog owners** — The Record. Policy/business story, no technical security substance.
- **Italian security firm fined for alleged secret tracking of workers' geolocations** — The Record. Regional privacy enforcement, non-AI, no broad security substance.
- **Government systems in Illinois, Alabama taken down after cybersecurity incidents** — The Record. Regional/local incidents without technical detail (no TTPs/IOCs).
- **Tech startup founders get FBI warning about emerging crypto theft scam** — The Record. Advisory without new IOCs or technical guidance.
- **Canada says AI-driven attack breached its export permit system** — BleepingComputer. Duplicate of a story already published yesterday.
- **AWS builds for more ambitious agents** — AWS News Blog. Overlaps with the Amazon Ergo release; general re:Invent product roundup.
- **Anthropic cryptography disclosure draws backlash after RSA panic** — BleepingComputer. Process/controversy commentary on a story already covered technically by Trail of Bits; no new technical substance.
- **Muse Charm launches this week, and it's going on sale today** — The Verge AI. Duplicate of the Meta Muse Charm item.
- **US judge admonishes lawyer who 'almost entirely depended' on real-time AI use in court** — TechCrunch AI. Human-interest/legal story, no technical security/AI substance.
- **Accurate scientific data curation and citation verification with Google Antigravity** — Google DeepMind. Niche research tool announcement, limited broad security/AI significance.
- **AWS is making a higher standard of security possible** — AWS News Blog. Overlaps with the AWS Assurance GA item; general re:Invent recap.
- **OpenAI and AWS expand partnership at re:Invent** — OpenAI Blog. Vague partnership announcement without technical substance.
- **Google lets users opt out of AI training on Search activity without disabling Search history** — BleepingComputer. Duplicate of a story already published yesterday.
- **Quoting Josh Dunsterville** — Simon Willison. Commentary/humor, no news value.
- **Google expands its tools for publishers as search traffic dries up** — TechCrunch AI. Product feature, no security substance.
- **Harness Engineering Through Configuration: What VAKRA Taught CUGA** — Hugging Face Blog. Niche technical blog post/tutorial, no broad news value.
- **Read Jensen Huang's opening remarks to Congress** — The Verge AI. Business/political story, outside AI-security scope.
- **Huang defends China chip strategy, denies national security violations** — TechCrunch AI. Duplicate/business-political story, outside scope.
- **Nvidia reveals AI servers designed for SpaceX satellites that will launch next year** — The Verge AI. Business/product story, no security substance.
- **Japan's largest power company JERA hacked, operations unaffected** — BleepingComputer. Breach disclosed without technical detail, scope, or confirmed impact >100k users; operations unaffected.
- **FoodMarble raises $8.9M to use breath tests and AI to decode the gut microbiome** — TechCrunch AI. Consumer startup funding, no security relevance.
