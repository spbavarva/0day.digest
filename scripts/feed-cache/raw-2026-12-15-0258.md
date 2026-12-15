# Raw feed pull — 2026-12-15 02:58 UTC

- Window: last 14h
- Feeds: 26 (26 ok, 0 empty, 0 error)
- Items kept after dedup: 46 (seen-skipped: 0, near-dup-skipped: 0)

## Feed health

- [OK] The Hacker News (5 items)
- [OK] BleepingComputer (6 items)
- [OK] Krebs on Security (0 items)
- [OK] Dark Reading (3 items)
- [OK] The Record (Recorded Future) (5 items)
- [OK] SecurityWeek (3 items)
- [OK] SentinelOne Labs (0 items)
- [OK] Cisco Talos (0 items)
- [OK] Unit 42 (Palo Alto) (1 items)
- [OK] Flashpoint (1 items)
- [OK] PortSwigger Research (0 items)
- [OK] Trail of Bits (0 items)
- [OK] Google Project Zero (0 items)
- [OK] Securelist (Kaspersky GReAT) (0 items)
- [OK] OpenAI Blog (3 items)
- [OK] Google DeepMind (0 items)
- [OK] Google AI Blog (0 items)
- [OK] Hugging Face Blog (1 items)
- [OK] TechCrunch AI (6 items)
- [OK] Simon Willison (3 items)
- [OK] Lilian Weng (OpenAI) (0 items)
- [OK] The Verge AI (7 items)
- [OK] AWS Security Blog (1 items)
- [OK] AWS News Blog (1 items)
- [OK] Google Cloud Security (0 items)
- [OK] CISA Alerts (0 items)

## Items

### 1. Oracle thumbs its nose at AI bears, says it’s ‘fully funded’ through 2030 for its AI build out
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai-build-out/
- Published: 2026-12-15T00:46:47+00:00
- Summary: Still, Oracle's remaining performance obligations illustrate the gap between capital expenditures and revenue.

### 2. Refactoring tables in Datasette with "extract columns" (Datasette Advent Day 14)
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/14/refactoring-tables/
- Published: 2026-12-14T23:52:55+00:00
- Summary: Refactoring tables in Datasette with &quot;extract columns&quot; (Datasette Advent Day 14)
Today's demo is a feature that I just landed but have not yet released in an alpha - "extract columns" (PR here), which adds a UI to Datasette for refactoring a denormalized table by extracting one or several columns into a separate foreign key relationship table.
I'm evolving Datasette to add more features for cleaning data. This one is a UI over the sqlite-utils extract mechanism, which is becoming a bit of a trend for Datasette features.
 


    Tags: youtube, datasette, sqlite-utils

### 3. Quoting Sarah Drasner
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/14/sarah-drasner/
- Published: 2026-12-14T23:01:10+00:00
- Summary: AI has changed things: it absorbs a lot of the toolchain and FFI/binding friction that kept teams away from targeting WASM, while creating a massive new need for fast, portable sandboxes. [...]
You don't need a Google-sized platform team to care anymore. If you're building plugin systems, edge compute, multi-client shared logic, or sandboxes for agent-generated code, the math on WASM has changed. Worth a fresh look if you wrote it off a couple years ago.
&mdash; Sarah Drasner, Recalculating How We Use WebAssembly

    Tags: sandboxing, webassembly

### 4. Booba Project: A New Extortion Group Targeting Healthcare
- Section: Cybersecurity — Research & Threat Intel
- Source: Unit 42 (Palo Alto)
- URL: https://unit42.paloaltonetworks.com/booba-project-extortion/
- Published: 2026-12-14T23:00:26+00:00
- Summary: Unit 42 analyzes  a rising extortion threat hitting medical groups. Discover why reactive recovery fails and how to protect patient data.
The post Booba Project: A New Extortion Group Targeting Healthcare appeared first on Unit 42.

### 5. sqlite-utils 4.4
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/14/sqlite-utils/
- Published: 2026-12-14T22:41:58+00:00
- Summary: Release: sqlite-utils 4.4
        
table.transform() and table.extract() now accept a before_swap= callback. You can use this to inspect or modify the replacement table after the rows have been copied but before it takes the place of the original. (#1064)

That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of column extraction for Datasette.
    
    
        Tags: sqlite-utils, annotated-release-notes

### 6. US Government Agencies Hit by AI-Driven NemesIIS Attacks
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyberattacks-data-breaches/us-government-agencies-hit-nemesiis-attacks
- Published: 2026-12-14T22:32:08+00:00
- Summary: The campaign, powered by the Artex penetration-testing framework, is one of several that have targeted the critical Microsoft vulnerability in recent days.

### 7. Hackers poison Popup Maker plugin feed to backdoor WordPress websites
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/
- Published: 2026-12-14T21:56:54+00:00
- Summary: Hackers abused the official notification feed for the Popup Maker WordPress plugin in a supply-chain attack to distribute malicious JavaScript. [...]

### 8. Programmatic Inference: Compiling Requests into Self-Verifying Programs
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/ibm-research/programmatic-inference
- Published: 2026-12-14T21:49:44+00:00

### 9. Official Windows Mailbird installer compromised to push malware
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/official-windows-mailbird-installer-compromised-to-push-malware/
- Published: 2026-12-14T20:59:49+00:00
- Summary: An official installer and update packages for the Mailbird email client were modified in a supply-chain attack to deliver malware that provided attackers with access to Windows systems. [...]

### 10. StormBamboo Uses Nepali Disaster to Phish Tibetans
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyberattacks-data-breaches/stormbamboo-nepali-disaster-phish-tibetans
- Published: 2026-12-14T20:49:59+00:00
- Summary: The China-linked group exploited the deadly Nepal-Tibet floods in spear-phishing emails, deploying a malware chain that delivers the Sliver C2 implant to Tibetan targets.

### 11. Perplexity raises at $35B valuation with participation from Nvidia
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/
- Published: 2026-12-14T20:41:52+00:00
- Summary: Perplexity's pivot to enterprise AI is working.

### 12. Extend AWS sign-in duration up to 90 days for AWS CLI, SDK, and MCP
- Section: Cloud Security & Infrastructure
- Source: AWS Security Blog
- URL: https://aws.amazon.com/blogs/security/extend-aws-sign-in-duration-up-to-90-days-for-aws-cli-sdk-and-mcp/
- Published: 2026-12-14T20:05:50+00:00
- Summary: You can now stay signed in to the AWS Command Line Interface (AWS CLI) with aws login, or to OAuth-enabled applications such as the AWS Model Context Protocol (MCP) server, for up to 90 days before re-authenticating. Alongside this new capability, you can also manage how long your users stay signed in and control the […]

### 13. Kazu ransomware suspect arrested in Morocco after US, New Zealand take down infrastructure
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/ransomware-kazu-morocco-arrest
- Published: 2026-12-14T20:00:00+00:00
- Summary: An alleged key operator behind the Kazu ransomware gang was arrested in Morocco after several law enforcement agencies partnered to dismantle the group’s operation this weekend.

### 14. OpenAI and NORAD bring more holiday magic to “NORAD Tracks Santa”
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/norad-tracks-santa-2026
- Published: 2026-12-14T20:00:00+00:00
- Summary: Explore three holiday activities from OpenAI and NORAD in the Holiday Workshop. Dress up an elf, design your own toy, or put your own spin on a classic holiday story.

### 15. OpenAI’s Skydive offers high-speed voice-controlled computer use
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/
- Published: 2026-12-14T19:38:11+00:00
- Summary: Skydive allows you to control your computer by speaking to OpenAI's models directly.

### 16. Apple says Siri Recap and Live Rewind won’t ship with its latest software update
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/
- Published: 2026-12-14T19:32:28+00:00
- Summary: Apple says it’s continuing to refine its Audio Intelligence features while rolling out new Siri AI tools across its apps and devices.

### 17. Critical Python fastcore flaw unpatched 5 months after disclosure
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/critical-python-fastcore-flaw-unpatched-5-months-after-disclosure/
- Published: 2026-12-14T19:32:22+00:00
- Summary: A critical vulnerability in the widely used Python library fastcore remains unpatched months after it was responsibly disclosed to the maintainer and proof-of-concept exploit code became available. [...]

### 18. OpenAI claims ChatGPT will use your computer faster than you can with Skydive
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use
- Published: 2026-12-14T19:00:00+00:00
- Summary: OpenAI is rolling out a big upgrade to ChatGPT's macOS desktop app, saying it can now control your computer to get things done "in a fraction of the time it would take a human." It's calling the speedier interface Skydive, and it operates using OpenAI's new GPT-6.1 Terra model, allowing it to click through apps, [&#8230;]

### 19. Apple’s iOS 27.3 update expands Siri AI
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1055610/apple-ios-27-3-update-availability
- Published: 2026-12-14T18:32:19+00:00
- Summary: Apple has just released iOS 27.3, introducing expanded capabilities for Siri AI alongside additional updates to the Safari, Health, and Apple TV apps on iPhones. It's another big software update since Apple launched its long-awaited Siri AI overhaul with iOS 27 in September, with Bloomberg reporting that even bigger multitasking-focused updates are expected for iOS [&#8230;]

### 20. Lowering the Bar: How Public Research, Tools, and Communities Fuel Prompt Injection and AI Attacks
- Section: Cybersecurity — Research & Threat Intel
- Source: Flashpoint
- URL: https://flashpoint.io/blog/how-public-research-tools-and-communities-fuel-prompt-injection-and-ai-attacks/
- Published: 2026-12-14T18:27:08+00:00
- Summary: Flashpoint intelligence reveals how publicly available research, open-source tools, and online communities are reducing the technical expertise and resources needed to attack AI systems, as mentions of prompt injection more than double in 2026.
The post Lowering the Bar: How Public Research, Tools, and Communities Fuel Prompt Injection and AI Attacks appeared first on Flashpoint.

### 21. Apple is delaying Siri Recap and Live Rewind
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/news/1055729/apple-is-delaying-siri-recap-and-live-rewind
- Published: 2026-12-14T18:16:12+00:00
- Summary: Apple is delaying Siri Recap and Live Rewind, two features that would've let users turn the Apple Watch Series 12 and Ultra 4 into always-listening devices. "We are delaying the public release of Siri Recap and Live Rewind while we continue to refine them and address feedback from customers and the broader community," Apple spokesperson [&#8230;]

### 22. Meet Skydive
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/meet-skydive
- Published: 2026-12-14T18:00:00+00:00
- Summary: Skydive lets ChatGPT see and operate your Mac in real time. Give it typed or voice instructions and guide it while it works.

### 23. Is insurance the answer?
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/is-insurance-the-answer
- Published: 2026-12-14T18:00:00+00:00
- Summary: Dean Ball explores how insurers could use independent assessments to price the risk of losing control of frontier AI agents inside research labs.

### 24. Apple CEO John Ternus says he uses AI ‘many times a day,’ and not just Siri
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1055800/john-ternus-omr-podcast-apple-ai-interview
- Published: 2026-12-14T17:37:01+00:00
- Summary: If you ask John Ternus, Apple isn't "passive" on AI - it just doesn't want to "ship technology for technology's sake." Apple's sluggish roll-out of its AI features was one of the biggest problems facing Apple's new CEO when he took over for Tim Cook earlier this year, as the company continues to lag behind [&#8230;]

### 25. International law enforcement maneuver takes down Akira ransomware gang
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/akira-ransomware-takedown
- Published: 2026-12-14T17:09:00+00:00
- Summary: A three-year operation by multiple countries disrupted the Akira ransomware gang, one of the most effective cybercrime groups since emerging in 2023.

### 26. Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html
- Published: 2026-12-14T17:01:55+00:00
- Summary: Attackers impersonated over 100 trusted brands, including GitHub, Cisco, Accenture, Hilton, American Airlines, and UBS, in an active malicious campaign that abused Microsoft 365 to bypass email authentication checks and land on users' inboxes.

The campaign, which started in October 2026, has been codenamed SoftSeal by Guardio. The activity is estimated to have sent tens of millions of fully

### 27. Kara raises $8.2M to cool AI chips with lab-grown diamonds
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/
- Published: 2026-12-14T17:00:00+00:00
- Summary: Cooling AI chips has become one of the industry’s most stubborn and expensive bottlenecks.

### 28. Google’s new Gemini agent takes on Muse and Instinct
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/
- Published: 2026-12-14T17:00:00+00:00
- Summary: Google is making the new Gemini agent available to users in the U.S., Canada, Australia, and South Korea.

### 29. Gemini AI is getting a Muse-like agentic makeover
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1055733/google-gemini-ai-agent
- Published: 2026-12-14T17:00:00+00:00
- Summary: Google is giving Gemini a big revamp that makes it look and work more similarly to buzzy AI agents like Meta's Muse. Google is playing a little catch-up here. While Google arguably beat Meta to AI agents with the impressive Gemini Spark earlier this year, that was initially gated behind Google's AI Ultra plan, and [&#8230;]

### 30. Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html
- Published: 2026-12-14T16:52:05+00:00
- Summary: An international law enforcement operation dubbed Dystopia has announced the takedown of infrastructure operated by Akira, a notorious ransomware group responsible for hundreds of victims globally and hundreds of millions of dollars in extorted funds.

The effort, carried out on December 9, 2026, also led to the arrest of a 25-year-old Ukrainian citizen in Romania in connection with operating a

### 31. Akira ransomware disrupted in global takedown of 300 servers, domains
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/
- Published: 2026-12-14T16:36:17+00:00
- Summary: An international law enforcement operation targeting the Akira ransomware gang has led to the arrest of a suspected member in Romania, the seizure or disruption of more than 300 servers and domains, and the seizure of more than €3 million in cryptocurrency and fiat currency. [...]

### 32. AWS Ops Agent for FinOps (preview): Analyze costs across your organization in AWS Organizations and ask cost questions from AWS Ops Agent
- Section: Cloud Security & Infrastructure
- Source: AWS News Blog
- URL: https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/
- Published: 2026-12-14T16:30:02+00:00
- Summary: Analyze costs across AWS Organizations, ask natural language questions about resource-level cost data in Billing and Cost Management Data Hub, and let engineers check costs from AWS Ops Agent.

### 33. ⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html
- Published: 2026-12-14T15:37:39+00:00
- Summary: A lot of security advice boils down to checking who sent you something. This week, that wouldn't have helped much.

Attackers used a plugin’s own notice board to spread malicious code. A cloud service asked an AI assistant to send over private data from a user’s computer. Some hardware wallets had been tampered with before buyers even opened the box. And attackers used a company’s own bots to

### 34. Shai-Hulud Returns, This Time Targeting AI Agents
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents
- Published: 2026-12-14T15:33:19+00:00
- Summary: A variant of the supply chain worm has surfaced that targets AI coding agent configuration files, with more than 400 repositories across 50 GitHub accounts affected so far.

### 35. Publishers say Meta planned book-scanning operation to train AI on millions of titles
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning
- Published: 2026-12-14T15:27:04+00:00
- Summary: Meta aimed to avoid book piracy concerns when training its AI models by purchasing millions of physical copies and running them through industrial scanners - potentially destroying them in the process, according to a report from Politico. Internal documents revealed as part of copyright lawsuits against Meta lay out "Project Vellum," an operation that at [&#8230;]

### 36. Backup is now a security control: Building the 2027 MSP stack
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/backup-is-now-a-security-control-building-the-2027-msp-stack/
- Published: 2026-12-14T15:01:11+00:00
- Summary: Ransomware attackers are targeting backup infrastructure to destroy recovery options before encrypting systems. Kaseya explains why MSPs must treat backups as a core security control and how integrating prevention, detection, and recovery can improve client resilience in 2027. [...]

### 37. Stack Overflow’s boss insists it isn’t dying
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/podcast/1049447/stack-overflow-ceo-prashanth-chandrasekar-ai-coding-agents-claude-code-codex
- Published: 2026-12-14T15:00:00+00:00
- Summary: Today, I&#8217;m talking with Stack Overflow CEO Prashanth Chandrasekar. It’s Prasanth’s third time on the show, and it’s fair to say our conversations about what Stack Overflow is and who it’s for have been radically different every time. That’s because of AI, of course; agents are now writing an enormous amount of code, and Stack [&#8230;]

### 38. Moscow film school suspends instructor after hackers expose sexual harassment allegations
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/moscow-film-school-suspens-instructor-hack-sexual-harassment
- Published: 2026-12-14T14:45:00+00:00
- Summary: The incident unfolded on Saturday evening when unidentified hackers replaced the university’s homepage with a list of demands, accusing the instructor of using his position to pursue sexual relationships with first-year female students, pressuring them to send intimate photographs and sending them explicit images of himself.

### 39. EU sanctions Iranian cyber unit over fridge sabotage attacks in France
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/iran-cyberattacks-france-eu
- Published: 2026-12-14T14:30:00+00:00
- Summary: The European Union sanctioned a military cyber unit of Iran’s Islamic Revolutionary Guard Corps and three of its officers over attacks that disrupted refrigeration systems at about 700 French supermarkets.

### 40. Suspected Kazu Ransomware Operator Arrested in Morocco
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/suspected-kazu-ransomware-operator-arrested-in-morocco/
- Published: 2026-12-14T14:27:10+00:00
- Summary: Active since mid-2025, the gang has hit at least 42 organizations across multiple sectors, including healthcare and government.
The post Suspected Kazu Ransomware Operator Arrested in Morocco appeared first on SecurityWeek.

### 41. Social Security Administration cuts links to state systems
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/social-security-cuts-links-to-state-systems-unemployment
- Published: 2026-12-14T14:24:00+00:00
- Summary: The SSA said it was “temporarily suspending connections with state unemployment insurance systems to ensure that no cyber incident can penetrate beyond its origination.”

### 42. Medical Imaging Giant RadNet Discloses Multiple Cybersecurity Incidents
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/medical-imaging-giant-radnet-discloses-multiple-cybersecurity-incidents/
- Published: 2026-12-14T14:20:20+00:00
- Summary: The company has observed an increase in AI-assisted intrusion attempts but has not specifically attributed the incidents to AI.
The post Medical Imaging Giant RadNet Discloses Multiple Cybersecurity Incidents appeared first on SecurityWeek.

### 43. Microsoft 365 flaw let hackers spoof 100+ brands in phishing emails
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/microsoft-365-flaw-let-hackers-spoof-100-plus-brands-in-phishing-emails/
- Published: 2026-12-14T14:04:56+00:00
- Summary: Attackers sent more than 10 million phishing emails impersonating well-known brands that passed Microsoft 365 email authentication checks by exploiting a flaw in the service dubbed SoftSeal. [...]

### 44. Critical Vite Vulnerability Exploited Before CVE Publication
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/critical-vite-vulnerability-exploited-before-cve-publication/
- Published: 2026-12-14T13:30:05+00:00
- Summary: Tracked as CVE-2026-140097, the flaw allows unauthenticated attackers to achieve remote code execution.
The post Critical Vite Vulnerability Exploited Before CVE Publication appeared first on SecurityWeek.

### 45. Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html
- Published: 2026-12-14T13:16:33+00:00
- Summary: Kryptos Logic, a U.S. security company, supplied the zero-day exploits that Intellexa's Predator spyware used to break into phones from at least 2021 to 2024, Amnesty International's Security Lab and the investigative newsroom Lighthouse Reports reported today.

The company confirms it worked with Intellexa and says it stopped after learning of U.S. Treasury sanctions on Intellexa, the first of

### 46. Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html
- Published: 2026-12-14T13:16:08+00:00
- Summary: Threat actors compromised "zotero-mcp-server," a Python package used for connecting artificial intelligence (AI) assistants to Zotero, to deliver a malware loader targeting Windows and macOS systems.

"Zotero-mcp-server" is a Python package that allows AI assistants to directly interact with Zotero, a reference management application designed for collecting, organizing, and citing research
