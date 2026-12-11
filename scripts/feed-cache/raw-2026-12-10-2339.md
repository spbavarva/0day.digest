# Raw feed pull — 2026-12-10 23:39 UTC

- Window: last 14h
- Feeds: 26 (26 ok, 0 empty, 0 error)
- Items kept after dedup: 81 (seen-skipped: 0, near-dup-skipped: 0)

## Feed health

- [OK] The Hacker News (8 items)
- [OK] BleepingComputer (11 items)
- [OK] Krebs on Security (0 items)
- [OK] Dark Reading (5 items)
- [OK] The Record (Recorded Future) (5 items)
- [OK] SecurityWeek (9 items)
- [OK] SentinelOne Labs (1 items)
- [OK] Cisco Talos (1 items)
- [OK] Unit 42 (Palo Alto) (1 items)
- [OK] Flashpoint (0 items)
- [OK] PortSwigger Research (0 items)
- [OK] Trail of Bits (1 items)
- [OK] Google Project Zero (0 items)
- [OK] Securelist (Kaspersky GReAT) (1 items)
- [OK] OpenAI Blog (3 items)
- [OK] Google DeepMind (2 items)
- [OK] Google AI Blog (4 items)
- [OK] Hugging Face Blog (2 items)
- [OK] TechCrunch AI (8 items)
- [OK] Simon Willison (2 items)
- [OK] Lilian Weng (OpenAI) (0 items)
- [OK] The Verge AI (6 items)
- [OK] AWS Security Blog (1 items)
- [OK] AWS News Blog (0 items)
- [OK] Google Cloud Security (1 items)
- [OK] CISA Alerts (9 items)

## Items

### 1. sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/
- Published: 2026-12-10T23:29:13+00:00
- Summary: sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)
I added database migrations to sqlite-utils in version 4 in July, then today I extended them to add CLI commands for creating new migrations in version 4.3. Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a migrations.py file that can then be applied to other copies of the same database. 
 


    Tags: schema-migrations, sqlite, sqlite-utils

### 2. sqlite-utils 4.3
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/10/sqlite-utils/
- Published: 2026-12-10T23:17:18+00:00
- Summary: Release: sqlite-utils 4.3
        As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI. Here's an example:
sqlite-utils create-table creatures.db \
  creatures id integer name text --pk id -R
sqlite-utils add-column creatures.db \
  creatures weight float --record

-R is short for --record - in both cases it means that instead of applying the specified change to the database that change should instead be written to a migrations.py file.
Having con

### 3. Exposed ransomware server reveals 238 compromised FortiGate firewalls
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/
- Published: 2026-12-10T23:15:51+00:00
- Summary: An exposed ransomware staging server has revealed a threat actor's compromise of 238 Fortinet FortiGate firewalls across 27 countries as part of a campaign to steal credentials and breach corporate networks in ransomware attacks. [...]

### 4. New Palo Alto Networks PAN-OS flaw actively targeted in attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/
- Published: 2026-12-10T22:37:40+00:00
- Summary: Palo Alto Networks is warning that threat actors are trying to exploit a high-severity vulnerability in its PAN-OS software for firewall appliances. [...]

### 5. Researchers find novel Paragon spyware allowing unique ‘persistent’ snooping
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/researchers-find-novel-paragon-spyware-persistent-snooping-thailand
- Published: 2026-12-10T22:01:00+00:00
- Summary: Researchers said the phone of Thai opposition politician Natthaphong Ruengpanyawut was infected with a dangerous new spyware strain.

### 6. The HomeView&#8217;s first big update lets you chat with AI assistants like ChatGPT and Claude
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1054113/apple-homeview-software-version-27-3-update-ai-assistants
- Published: 2026-12-10T21:59:56+00:00
- Summary: Apple now lets HomeView users talk with third-party AI chatbots like ChatGPT, Gemini, and Claude thanks to HomeView Software Version 27.3, which launched today as the first major software update for the recently-released smart display, as reported by 9to5Mac. As part of the update, "Supported third-party voice-based conversation apps automatically appear on HomeView when connected [&#8230;]

### 7. Researchers Trick Offensive AI Agents Into Playing Video Games
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games
- Published: 2026-12-10T21:43:49+00:00
- Summary: The agents chased Tetris, NetHack, and Frogger challenges instead of exploiting real AWS vulnerabilities, showing how games can buy defenders time to respond.

### 8. New TurnTag ICS malware changed settings in attacks on water utilities
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/
- Published: 2026-12-10T21:38:10+00:00
- Summary: A new industrial control systems (ICS) malware called TurnTag has been used in attacks targeting the U.S. water sector, where it manipulates values in Rockwell Automation CompactLogix and ControlLogix controllers. [...]

### 9. Jensen Huang says Nvidia will ‘retain ownership’ of AI cloud systems to combat chip smuggling
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing
- Published: 2026-12-10T21:28:16+00:00
- Summary: Nvidia CEO Jensen Huang says the company will adopt a new compliance policy in response to concerns about chip smuggling. In remarks prepared for a closed-door hearing before the US House Intelligence Committee, Huang says Nvidia will "retain ownership" of the computer systems it supplies to regional cloud providers, as reported earlier by Bloomberg. "Had [&#8230;]

### 10. Here is Jensen Huang’s plan to stop Nvidia chip diversion
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/
- Published: 2026-12-10T21:20:03+00:00
- Summary: The embattled Nvidia CEO testified in Congress for the third time this month.

### 11. Google engineer resigns over ‘reckless pace of AI development’
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/
- Published: 2026-12-10T21:14:59+00:00
- Summary: After 14 years at Google, engineer Jeff Klingner has publicly resigned over the firm's break with its stance on building AI weapons and its "reckless pace of AI development."

### 12. Who Knew DNA Could Secure Data Storage?
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/endpoint-security/who-knew-dna-good-secure-data-storage
- Published: 2026-12-10T20:38:29+00:00
- Summary: New futuristic technology can replace hard drives and tapes with blocks of DNA to cope with artificial intelligence-driven data growth and heightened security concerns.

### 13. Microsoft releases emergency patch for new IIS zero-day exploited in attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/
- Published: 2026-12-10T20:18:19+00:00
- Summary: Microsoft has released emergency out-of-band security updates to patch a new critical Internet Information Services (IIS) vulnerability that attackers exploited in zero-day attacks. [...]

### 14. ShinyHunters FBI breach exposed sensitive data of at least 100,000 people
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/
- Published: 2026-12-10T19:39:59+00:00
- Summary: The FBI informed Congress that the personal information of at least 100,000 people was compromised in a September cyberattack by the ShinyHunters extortion gang, warning that the total number of affected individuals will likely be significantly higher. [...]

### 15. Sharing Isn't Caring: Break One System, Chill a Whole Industry
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyber-risk/sector-shared-systems-driving-risk
- Published: 2026-12-10T19:38:50+00:00
- Summary: Entire industries are increasingly relying on the same operational technology and software supply chains, which is driving up the economic impact of cyberattacks, experts warn.

### 16. Google’s new Gemini transcription models are built right into the app
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/news/1053977/google-gemini-transcribe-live-1-ai-audio-model
- Published: 2026-12-10T19:29:32+00:00
- Summary: Google is launching two new AI models for audio transcription, and they'll be available to use inside the Gemini app, the company says. The models, Gemini Transcribe Live 1 and Gemini Transcribe 1, "deliver higher accuracy" and let users add as many as 1,000 custom terms, according to Google. Here's how Google describes the new [&#8230;]

### 17. The Open Data Behind Nemotron Models
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models
- Published: 2026-12-10T19:15:09+00:00

### 18. Planning for the holidays, and your next cybersecurity event
- Section: Cybersecurity — Research & Threat Intel
- Source: Cisco Talos
- URL: https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/
- Published: 2026-12-10T19:00:00+00:00
- Summary: Pierre offers tips on staying ahead of new security threats while making sure to acknowledge your team's hard work during this busy season.

### 19. Gemini in Chrome can now automatically apply saved AI skills
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/
- Published: 2026-12-10T18:49:39+00:00
- Summary: You can now have Chrome automatically apply skills, chat with Gemini to create a skill, and add reference files alongside your instructions.

### 20. Trump cyber chief nominee vows to address escalating threats, dodges questions about 2020 election
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/national-cyber-director-trump
- Published: 2026-12-10T18:45:00+00:00
- Summary: President Donald Trump’s nominee to be the next White House cyber czar offered vague plans on how to address the rise of AI-enabled hacks and restore the hollowed-out federal cyber workforce.

### 21. Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html
- Published: 2026-12-10T18:44:25+00:00
- Summary: A critical vulnerability impacting Fortinet FortiManager and FortiAnalyzer has come under active exploitation in the wild, the company has disclosed.

Tracked as CVE-2026-147577 (CVSS score: 9.6), the flaw refers to a case of authentication bypass in the administrative interface.

"An improper authentication [CWE-287] vulnerability in FortiManager and FortiAnalyzer may allow an unauthenticated

### 22. Introducing Security Architect Agent for AWS: An MCP server for AWS SRA alignment
- Section: Cloud Security & Infrastructure
- Source: AWS Security Blog
- URL: https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/
- Published: 2026-12-10T18:30:33+00:00
- Summary: Amazon Web Services (AWS) is architected to be a secure global cloud infrastructure on which to build, migrate, and manage applications and workloads. Built to the exacting standards of the most security conscious customers around the world, we continually invest in capabilities that allow customers to achieve and maintain a high level of security when […]

### 23. Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html
- Published: 2026-12-10T18:18:28+00:00
- Summary: Palo Alto Networks has disclosed details of a critical security flaw in PAN-OS software that has come under active exploitation in the wild.

The vulnerability, tracked as CVE-2026-0342 (CVSS score: 8.3), has been described as an improper signature validation flaw.

"An improper validation vulnerability in the SAML authentication feature of Palo Alto Networks PAN-OS software allows an

### 24. NemesIIS: Critical Unauthenticated Vulnerability in Microsoft IIS ASP.NET Actively Exploited
- Section: Cybersecurity — Research & Threat Intel
- Source: Unit 42 (Palo Alto)
- URL: https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
- Published: 2026-12-10T18:07:29+00:00
- Summary: Analysis of CVE-2026-142748 (NemesIIS), a critical unauthenticated RCE flaw in Microsoft IIS .NET Framework. Read the analysis and patching guidance.
The post NemesIIS: Critical Unauthenticated Vulnerability in Microsoft IIS ASP.NET Actively Exploited appeared first on Unit 42.

### 25. ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html
- Published: 2026-12-10T18:07:02+00:00
- Summary: How much of a cyber attack can happen without anything looking out of place? Quite a bit, judging by this week's stories. Even a genuine website, a routine software update, or a tool meant to stop malware can end up helping the wrong people.

There’s also a strange gap between what attackers are already doing with AI and what researchers are still trying to understand about it. Meanwhile, some

### 26. Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
- Published: 2026-12-10T17:43:18+00:00
- Summary: Unpatched flaws in orjson, a widely used JSON library for Python, can let attackers run their own code and change what applications read from the JSON they parse, the security firm Trail of Bits and OpenAI said today.

The attacks work when an application serializes or parses data that an attacker can influence, and both teams demonstrated them in testing. No fixed orjson release exists, and the

### 27. Cryptography for normies
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1053594/explainer-cryptography-terms-elliptic-curve-post-quantum-ai
- Published: 2026-12-10T17:37:01+00:00
- Summary: Last week, the federal government said that AI companies had found weaknesses in some of the cryptography that protects the internet. Details have been spotty. With a seemingly never-ending slew of government announcements, press releases, news stories, and social media rumors and speculation, it's hard to avoid feeling anxious about the possibility of AI breaking [&#8230;]

### 28. Threat hunting with Wazuh: Finding threats that evade detection
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/threat-hunting-with-wazuh-finding-threats-that-evade-detection/
- Published: 2026-12-10T17:28:06+00:00
- Summary: Attackers increasingly use stolen credentials, legitimate system tools, and cloud services to evade automated security detection. Wazuh explains how proactive threat hunting can uncover compromised AWS access keys, eBPF-based Linux attacks, and Windows persistence techniques. [...]

### 29. Fortinet warns of critical FortiManager flaw exploited in attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/
- Published: 2026-12-10T17:14:11+00:00
- Summary: Fortinet is warning customers that hackers are exploiting a critical authentication bypass vulnerability (CVE-2026-147577) in FortiManager and FortiAnalyzer. [...]

### 30. Raskin demands answers from FBI director over hacks that compromised sensitive data
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/raskin-demands-answers-from-fbi-patel-over-data-breaches
- Published: 2026-12-10T17:09:00+00:00
- Summary: In a letter addressed to Patel on Wednesday, Rep. Jamie Raskin of Maryland asked him to appear before the committee by the end of the year.

### 31. Accurate, robust transcription for real-world audio
- Section: AI — Labs & Model Launches
- Source: Google DeepMind
- URL: https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/
- Published: 2026-12-10T17:06:40+00:00

### 32. Securing the agentic supply chain with VirusTotal and Wiz
- Section: Cloud Security & Infrastructure
- Source: Google Cloud Security
- URL: https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz/
- Published: 2026-12-10T17:00:00+00:00
- Summary: As agents perform more autonomous tasks, their instructions and skills can create an unmonitored blind spot in software supply chains. These natural language instructions may look clean, but they can still harbor hidden, malicious behaviors.
Traditional security tools scan code for known malware signatures, but they struggle to catch cognitive threats such as prompt injection, credential theft, and unauthorized system access. To detect malicious intent hidden inside agent skills, we’re introducing VirusTotal Skills Scan, the first of several security scanners included in Google Threat Intellig

### 33. New updates to SynthID Detector
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/
- Published: 2026-12-10T17:00:00+00:00
- Summary: Google updates SynthID Detector to check C2PA Content Credentials and launches the Verify AI API. See what's new.

### 34. Playground is expanding to more countries and languages around the world.
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/innovation-and-ai/technology/ai/playground-expansion/
- Published: 2026-12-10T17:00:00+00:00
- Summary: Google Playground expands to 30+ new countries and 40+ languages. Build and share browser games without writing code. See what's new.

### 35. Search Live adds new visual responses for your voice conversations.
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/
- Published: 2026-12-10T17:00:00+00:00
- Summary: Google Search Live now delivers visual responses to support voice conversations. Get the details.

### 36. Instinct brings its AI agent to Google Messages with RCS support
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/
- Published: 2026-12-10T16:39:55+00:00
- Summary: The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download.

### 37. Emperador Ransomware Attack Spills From One Company to Another
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another
- Published: 2026-12-10T16:33:02+00:00
- Summary: The Imperialis threat group used credentials obtained from one intrusion to target a sister company in a coordinated attack.

### 38. Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html
- Published: 2026-12-10T16:23:21+00:00
- Summary: Two flaws in the Linux kernel's TCP/IP code can let an ordinary local user gain root on an unpatched machine, security researcher Hyunwoo Kim reported yesterday.

His exploits did not need a user namespace, a kernel feature that defenders often restrict to make this kind of attack harder. Fixes for both are already in the main Linux branches.

The flaws sit in how the kernel handles network

### 39. Our work with the Farm Bureau to support U.S. farmers
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/american-farm-bureau-federation-partnership/
- Published: 2026-12-10T16:00:00+00:00
- Summary: A barn in a grass field

### 40. Muse now integrates with Adobe, HubSpot, and more business platforms
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/
- Published: 2026-12-10T16:00:00+00:00
- Summary: Muse already works with dozens of other popular business apps like Shopify and Slack, and will now also connect to Adobe, Airtable, Gusto, Hootsuite, HubSpot, Xero, and Zendesk.

### 41. Cybersecurity 2027 | The Year Ahead in Agents, Trust and Resilience
- Section: Cybersecurity — Research & Threat Intel
- Source: SentinelOne Labs
- URL: https://www.sentinelone.com/blog/cybersecurity-2027-the-year-ahead-in-agents-trust-and-resilience/
- Published: 2026-12-10T15:37:56+00:00
- Summary: SentinelLABS predicts what 2027 holds for cybersecurity, from agentic intrusions and hijacked AI agents to contested attribution and stalled recoveries.

### 42. Exploitation of NemesIIS .NET Framework Flaw Surges
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/exploitation-of-nemesiis-net-framework-flaw-surges/
- Published: 2026-12-10T15:31:31+00:00
- Summary: More than 2,200 servers across over 2,000 organizations have been affected as attackers diversify their payloads.
The post Exploitation of NemesIIS .NET Framework Flaw Surges appeared first on SecurityWeek.

### 43. Sunflower’s AI email app is designed to make your inbox a calmer place
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/
- Published: 2026-12-10T15:20:13+00:00
- Summary: With $4.2 million in seed funding, Sunflower uses AI to personalize your inbox, reduce clutter, and help you respond to emails in your own voice.

### 44. Training the next Olmo with Google Cloud TPUs
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/allenai/google-cloud-neurips
- Published: 2026-12-10T15:05:52+00:00

### 45. Investing in San Francisco
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/investing-in-san-francisco-housing
- Published: 2026-12-10T15:00:00+00:00
- Summary: OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing projects in San Francisco break ground.

### 46. Meet the man who designed Anthropic’s wild corporate structure
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei
- Published: 2026-12-10T15:00:00+00:00
- Summary: Today, I&#8217;m talking with Noah Feldman, the Harvard Law professor who helped design Anthropic&#8217;s extremely unusual corporate structure, which features a Long-Term Benefit Trust (LTBT) that can hire and fire the majority of the board, a single share of stock owned by the seven founders in an LLC, and a failsafe mechanism that allows the [&#8230;]

### 47. Nscale’s Anthropic data center on hold as Nvidia’s austerity bites
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/
- Published: 2026-12-10T14:58:02+00:00
- Summary: Nvidia's austerity era appears to be hitting Nscale, which says it's halting construction at a data center being built for Anthropic.

### 48. Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/
- Published: 2026-12-10T14:28:05+00:00
- Summary: The race condition flaw, tracked as CVE-2026-52910, could lead to arbitrary code execution with root privileges.
The post Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV appeared first on SecurityWeek.

### 49. Nestlé confirms data breach after two hacking groups claim responsibility
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/nestle-data-breach-two-groups-claim-hack
- Published: 2026-12-10T14:21:00+00:00
- Summary: Two cybercrime groups claimed data breaches of food and beverage giant Nestlé. The Swiss company confirmed a data breach but did not offer more specifics.

### 50. Major Australian grocery chain takes down online platforms following cyber incident
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms
- Published: 2026-12-10T14:10:00+00:00
- Summary: The company’s CEO said at a press conference that there is no timeframe for when systems will be restored.

### 51. Nestlé confirms cyberattack impacting customer, partner data
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/nestl-confirms-cyberattack-impacting-customer-partner-data/
- Published: 2026-12-10T14:04:41+00:00
- Summary: Nestlé has confirmed that attackers breached its systems and accessed information belonging to employees, consumers, and business partners. [...]

### 52. Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html
- Published: 2026-12-10T14:00:57+00:00
- Summary: A newly patched critical ASP.NET vulnerability codenamed NemesIIS is proving to be quite the cyber nemesis as it comes under widespread exploitation following public disclosure.

The vulnerability, tracked as CVE-2026-142748 (CVSS score: 9.8), was discovered by Searchlight Cyber researcher Adam Kues in the ASP.NET Framework and Microsoft's Internet Information Services (IIS) web server. It was

### 53. Critical RCE vulnerability in Microsoft IIS ASP.NET (CVE-2026-142748)
- Section: Cybersecurity — Research & Threat Intel
- Source: Securelist (Kaspersky GReAT)
- URL: https://securelist.com/tr/cve-2026-142748-nemesiis/122238/
- Published: 2026-12-10T14:00:31+00:00
- Summary: Analysis of the critical NemesIIS RCE vulnerability (CVE-2026-142748, CVSS 9.8) in .NET Framework-based ASP.NET: affected IIS and Windows Server versions, attack mechanics, and detection methods.

### 54. Honoring human rights defenders
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/honoring-human-rights-defenders
- Published: 2026-12-10T14:00:00+00:00
- Summary: On Human Rights Day, OpenAI shares resources for human rights defenders who use AI. Learn how to secure your account, manage data, and report concerns.

### 55. I wore Google’s trendy new AI glasses for a week
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1053553/warby-parker-gentle-monster-google-android-xr-smart-glasses-hands-on
- Published: 2026-12-10T14:00:00+00:00
- Summary: Earlier this week, I stood outside of the New York Public Library, yelling over the blare of taxis to chat with Gemini. The AI assistant, listening in through a pair of Android XR glasses on my head, recommended a few nearby coffee shops that served light bites and would look cool in photos. Its top [&#8230;]

### 56. AlphaFold Kinome: Mapping the internal wiring of the cell
- Section: AI — Labs & Model Launches
- Source: Google DeepMind
- URL: https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
- Published: 2026-12-10T13:59:25+00:00
- Summary: AlphaFold Kinome uses 3D protein structure to map how cells send signals across six species.

### 57. Nestle Confirms Hackers Accessed Employee and Consumer Data
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/nestle-confirms-hackers-accessed-employee-and-consumer-data/
- Published: 2026-12-10T13:25:16+00:00
- Summary: The food and beverage giant is notifying affected individuals and authorities after confirming unauthorized access to company data.
The post Nestle Confirms Hackers Accessed Employee and Consumer Data appeared first on SecurityWeek.

### 58. Palantir alums hit $1.35B valuation betting on what AI coding tools miss
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/
- Published: 2026-12-10T13:00:00+00:00
- Summary: Conduct's valuation has jumped 4.5-fold in less than six months as investors double down on AI-driven software modernization for enterprises.

### 59. AI Attacks Hit at Least 17 States’ Unemployment Systems and 7 Take Portals Offline, AP Source Says
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/ai-attacks-hit-at-least-17-states-unemployment-systems-and-7-take-portals-offline-ap-source-says/
- Published: 2026-12-10T12:29:25+00:00
- Summary: The outages follow several high-profile cyberattacks that appeared to involve artificial intelligence tools, which have grown dramatically in capability.
The post AI Attacks Hit at Least 17 States&#8217; Unemployment Systems and 7 Take Portals Offline, AP Source Says appeared first on SecurityWeek.

### 60. ChatGPT web and Codex are experiencing outages, OpenAI is rolling out a fix
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/artificial-intelligence/chatgpt-web-and-codex-are-experiencing-outages-openai-is-rolling-out-a-fix/
- Published: 2026-12-10T12:15:11+00:00
- Summary: ChatGPT is experiencing elevated errors on the web, with users reporting difficulties loading conversations, accessing Projects, GPTs, and other features. OpenAI has also confirmed problems affecting Codex Web. [...]

### 61. 10th Known ICS Malware ‘Turntag’ Hit Hundreds of PLCs
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/10th-known-ics-malware-turntag-hit-hundreds-of-plcs/
- Published: 2026-12-10T12:14:25+00:00
- Summary: The newly documented Turntag malware was used in a campaign that targeted over 2,000 industrial controllers worldwide.
The post 10th Known ICS Malware &#8216;Turntag&#8217; Hit Hundreds of PLCs appeared first on SecurityWeek.

### 62. Unpatched critical vulnerabilities in orjson
- Section: Cybersecurity — Research & Threat Intel
- Source: Trail of Bits
- URL: https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- Published: 2026-12-10T12:00:00+00:00
- Summary: Unpatched vulnerabilities in orjson, a Python library for working with JSON, can allow arbitrary code execution when serializing untrusted data and allow attackers to alter what an application reads when parsing untrusted JSON. Trail of Bits and OpenAI independently found vulnerabilities in the library, and both teams demonstrated code execution in their tests. We consider these vulnerabilities to be a severe risk, as about 3,000 packages depend on orjson directly and 17,000 depend on it indirectly; the library is downloaded around eight million times per day.
There is no patched upstream rele

### 63. Additional privacy information for Australian users
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/policies/au-privacy-information
- Published: 2026-12-10T12:00:00+00:00
- Summary: Learn what personal information OpenAI’s computer programs may use to manage accounts and personalise services for Australian users.

### 64. CISA Adds Four Known Exploited Vulnerabilities to Catalog
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- Published: 2026-12-10T12:00:00+00:00
- Summary: CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation.

CVE-2026-0342 Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability&nbsp;
CVE-2026-105519 Microsoft Windows Improper Resolution of Path Equivalence Vulnerability&nbsp;
CVE-2026-136858 JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability&nbsp;
CVE-2026-147577 Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability&nbsp;

These types of vulnerabilities are a frequent attack vector for 

### 65. Systerel S2OPC
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-06
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of this vulnerability may allow an attacker to forge a discovery entry.
The following versions of Systerel S2OPC are affected:

S2OPC &gt;=1.0.0|&lt;1.7.4 (CVE-2026-142466)





CVSS
Vendor
Equipment




v3 6.5
Systerel
S2OPC






1 Vulnerability




Missing Authentication for Critical Function




Background

Critical Infrastructure Sectors: Critical Manufacturing, Energy, Transportation Systems
Countries/Areas Deployed: Europe, North America
Company Headquarters Location: France


Vulnerabilities

CVE-2026-142466
When S2OPC runs as a Discovery Serve

### 66. Sunhillo Sureline
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-05
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could result in unauthenticated access, execution of arbitrary commands, and data exfiltration on the target device.
The following versions of Sunhillo Sureline are affected:

Sureline &lt;9.1.5 (CVE-2026-105819, CVE-2026-112350, CVE-2026-112351, CVE-2026-112352, CVE-2026-119676, CVE-2026-91031)





CVSS
Vendor
Equipment




v3 9.8
Sunhillo
Sureline






5 Vulnerabilities




Use of Hard-coded Credentials, Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal'), Improper Neutralization of Special Elemen

### 67. Cirrus Link Solutions, LLC. MQTT Engine module for Inductive Automation Ignition
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-01
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could allow an attacker to cause a denial-of-service condition.
The following versions of Cirrus Link Solutions, LLC. MQTT Engine module for Inductive Automation Ignition are affected:

AWS Injector (Kinesis / DynamoDB) &gt;=4.0.17|&lt;=4.0.36, &gt;=5.0.0|&lt;=5.0.4 (CVE-2026-129747, CVE-2026-134908, CVE-2026-129747, CVE-2026-134908)
Azure Injector (IoT Hub / IoT Central / IoT Edge Hub / Event Hub) &gt;=4.0.17|&lt;=4.0.36, &gt;=5.0.0|&lt;=5.0.4 (CVE-2026-129747, CVE-2026-134908, CVE-2026-129747, CVE-2026-134908)
Google Cloud In

### 68. Dynon SkyView HDX EFIS
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-03
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could allow an attacker to execute unauthorized commands, which would impact the confidentiality, integrity, and availability of the product.
The following versions of Dynon SkyView HDX EFIS are affected:

SkyView HDX SV-HDX1100 &lt;=16.7.2.12073 (CVE-2026-126927, CVE-2026-126928, CVE-2026-126929, CVE-2026-126930)
SkyView HDX SV-HDX800 &lt;=16.7.2.12073 (CVE-2026-126927, CVE-2026-126928, CVE-2026-126929, CVE-2026-126930)





CVSS
Vendor
Equipment




v3 9.3
Dynon
SkyView HDX SV-HDX1100






2 Vulnerabilities




Missing Authe

### 69. Sungrow Logger1000A
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-04
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could allow for an attacker to execute arbitrary code, gain unauthorized access to privileged accounts, or access hard-coded credentials.
The following versions of Sungrow Logger1000A are affected:

Logger1000A





CVSS
Vendor
Equipment




v3 9.9
Sungrow
Logger1000A






4 Vulnerabilities




Use of Hard-coded Credentials, Hidden Functionality, Improper Verification of Cryptographic Signature, Use of Hard-coded Cryptographic Key




Background

Critical Infrastructure Sectors: Energy
Countries/Areas Deployed: Worldwide
Compa

### 70. CyberPower Systems PowerPanel Business Edition (PPBE)
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-02
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could allow an attacker to upload and execute arbitrary code.
The following versions of CyberPower Systems PowerPanel Business Edition (PPBE) are affected:

PowerPanel Business 4.12.4 (CVE-2026-120992, CVE-2026-123004)





CVSS
Vendor
Equipment




v3 9.1
CyberPower
PowerPanel Business






2 Vulnerabilities




Unrestricted Upload of File with Dangerous Type, Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal')




Background

Critical Infrastructure Sectors: Energy, Water and Wastewater Systems, He

### 71. Mindray TE5, TE7, TE7 Max Ultrasound Machines
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-344-01
- Published: 2026-12-10T12:00:00+00:00
- Summary: View CSAF
Summary
Successful exploitation of these vulnerabilities could allow an attacker to utilize an insecure update mechanism, obtain sensitive information, and use hard-coded credentials.
The following versions of Mindray TE5, TE7, TE7 Max Ultrasound Machines are affected:

TE7 Max &lt;=5.9.0, &gt;=5.0.0|&lt;=5.9.0 (CVE-2026-130827, CVE-2026-130825, CVE-2026-130826)
TE5 &lt;=5.9.0, &gt;=5.0.0|&lt;=5.9.0 (CVE-2026-130827, CVE-2026-130825, CVE-2026-130826)
TE7 &lt;=5.9.0, &gt;=5.0.0|&lt;=5.9.0 (CVE-2026-130827, CVE-2026-130825, CVE-2026-130826)





CVSS
Vendor
Equipment




v3 7.5
Mindray

### 72. Critical Vulnerability Impacting ASP.NET and .NET Framework Requires Immediate Patching
- Section: Government / Advisory
- Source: CISA Alerts
- URL: https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- Published: 2026-12-10T12:00:00+00:00
- Summary: Purpose
CISA strongly urges organizations to patch a critical vulnerability affecting ASP.NET on Microsoft .NET Framework hosted on Internet Information Services (IIS). CVE-2026-142748, known as “NemesIIS,” is a code-injection vulnerability that can allow unauthenticated remote code execution by sending a specially crafted HTTP request to an affected IIS/ASP.NET server, including default applications. Successful exploitation of this vulnerability could result in cyber threat actors stealing data and causing disruptions to online services. This vulnerability is present in the following .NET Fra

### 73. Fortinet Warns of Exploited FortiManager Vulnerability
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/
- Published: 2026-12-10T11:32:54+00:00
- Summary: Tracked as CVE-2026-147577, the critical-severity improper authentication flaw can be exploited via crafted HTTP or HTTPS requests.
The post Fortinet Warns of Exploited FortiManager Vulnerability appeared first on SecurityWeek.

### 74. Glucose Monitor Bugs Could Open Door to Fatal Overdoses
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses
- Published: 2026-12-10T11:20:00+00:00
- Summary: Diabetes monitors can be hacked, but certain Chinese IoT vendors aren't rushing to fix them. This poses a real, if not likely, risk to diabetes patients, especially those using automatic insulin pumps.

### 75. The Hacker's Toolkit Is Already on Your Endpoints — This Webinar Shows How to Spot It
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/the-hackers-toolkit-is-already-on-your.html
- Published: 2026-12-10T11:19:29+00:00
- Summary: Your security team sees PowerShell running on an endpoint. It's a legitimate Windows utility, used every day by IT administrators.

But this time, it could be an attacker.

How would your team tell the difference?

In Bitdefender's 2025 analysis of 700,000 incidents, living-off-the-land (LOTL) binaries appeared in 84% of attacks. Yet malicious activity represents only a tiny fraction of everyday

### 76. 2027 Prediction: The Agentic AI Pendulum Swings Back Toward Human Control
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/2027-prediction-the-agentic-ai-pendulum-swings-back-toward-human-control/
- Published: 2026-12-10T11:00:00+00:00
- Summary: Organizations will increasingly recognize that maximizing autonomy without establishing appropriate safeguards introduces a level of risk that can outweigh the anticipated productivity gains. 
The post 2027 Prediction: The Agentic AI Pendulum Swings Back Toward Human Control appeared first on SecurityWeek.

### 77. Microsoft fixes printing issues triggered by security updates
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-printing-issues-caused-by-november-windows-security-updates/
- Published: 2026-12-10T10:52:26+00:00
- Summary: Microsoft has fixed a known issue that breaks printing for documents with complex formatting after installing the November 2026 Windows security updates. [...]

### 78. F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/
- Published: 2026-12-10T10:47:11+00:00
- Summary: The security defects could lead to remote code execution (RCE) or server-side request forgery (SSRF) attacks.
The post F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities appeared first on SecurityWeek.

### 79. Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
- Published: 2026-12-10T10:45:54+00:00
- Summary: Microsoft haș disclosed details of a ClickFix campaign targeting cryptocurrency users to install a malicious browser extension and abuse a legitimate artificial intelligence (AI) coding agent.

"The campaign uses a fake CAPTCHA to instruct targets to paste a PowerShell command into the Windows Run dialog box," the tech giant said. "The command downloads an installer that adds a malicious PDF

### 80. Xage Security Raises $65 Million to Expand Zero Trust Platform
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/xage-security-raises-65-million-to-expand-zero-trust-platform/
- Published: 2026-12-10T10:00:00+00:00
- Summary: The critical infrastructure security company extends its access controls to enterprise AI agents.
The post Xage Security Raises $65 Million to Expand Zero Trust Platform appeared first on SecurityWeek.

### 81. Cisco warns of new Secure Email Gateway zero-day exploited in attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/
- Published: 2026-12-10T09:44:22+00:00
- Summary: Cisco warned customers to patch an actively exploited AsyncOS zero-day flaw that lets attackers gain root-level command execution on Secure Email Gateways. [...]
