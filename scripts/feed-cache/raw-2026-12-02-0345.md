# Raw feed pull — 2026-12-02 03:45 UTC

- Window: last 14h
- Feeds: 26 (26 ok, 0 empty, 0 error)
- Items kept after dedup: 56 (seen-skipped: 0, near-dup-skipped: 0)

## Feed health

- [OK] The Hacker News (3 items)
- [OK] BleepingComputer (8 items)
- [OK] Krebs on Security (0 items)
- [OK] Dark Reading (3 items)
- [OK] The Record (Recorded Future) (5 items)
- [OK] SecurityWeek (0 items)
- [OK] SentinelOne Labs (0 items)
- [OK] Cisco Talos (0 items)
- [OK] Unit 42 (Palo Alto) (2 items)
- [OK] Flashpoint (1 items)
- [OK] PortSwigger Research (0 items)
- [OK] Trail of Bits (1 items)
- [OK] Google Project Zero (0 items)
- [OK] Securelist (Kaspersky GReAT) (0 items)
- [OK] OpenAI Blog (1 items)
- [OK] Google DeepMind (2 items)
- [OK] Google AI Blog (0 items)
- [OK] Hugging Face Blog (2 items)
- [OK] TechCrunch AI (13 items)
- [OK] Simon Willison (5 items)
- [OK] Lilian Weng (OpenAI) (0 items)
- [OK] The Verge AI (6 items)
- [OK] AWS Security Blog (1 items)
- [OK] AWS News Blog (2 items)
- [OK] Google Cloud Security (1 items)
- [OK] CISA Alerts (0 items)

## Items

### 1. Large CSV imports in Datasette (Datasette Advent Day 1)
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/
- Published: 2026-12-01T23:59:01+00:00
- Summary: Large CSV imports in Datasette (Datasette Advent Day 1)
My open source project Datasette has accumulated a lot of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem.
 

Today's covers a feature that I just landed in Datasette 1.0a46 a few hours ago: large CSV imports. You can now import CSV or TSV files of any size into a Datasette table using the browser upload to

### 2. The unfolding Jensen Huang scandal: a timeline
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/
- Published: 2026-12-01T23:45:58+00:00
- Summary: Our updated timeline of what's occurred since Nvidia co-founder and CEO Jensen Huang's resignation and reinstatement.

### 3. You can now use Claude by talking to your Apple Watch
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/
- Published: 2026-12-01T23:25:16+00:00
- Summary: A new dedicated Claude app for Apple Watch means users can connect with their chatbot through simple verbal commands.

### 4. datasette 1.0a46
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/1/datasette-2/
- Published: 2026-12-01T23:08:10+00:00
- Summary: Release: datasette 1.0a46
        The big new feature in this alpha is large CSV imports, which I demonstrate in the first video in a new advent calendar series that I'm planning on running up to Christmas.
Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new many-to-many feature, e.g. at the bottom of this legislators database page for Alexandria Ocasio-Cortez:

    
    
        Tags: datasette

### 5. Pushing the Boundaries of PPL: EDR Tampering via PPLhost
- Section: Cybersecurity — Research & Threat Intel
- Source: Unit 42 (Palo Alto)
- URL: https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/
- Published: 2026-12-01T23:00:43+00:00
- Summary: We made PPLhost as a PoC for BYOVSDLL and Custom Service Routine, allowing bypass of Windows Protected Process Light after admin compromise.
The post Pushing the Boundaries of PPL: EDR Tampering via PPLhost appeared first on Unit 42.

### 6. Google will allow you to opt out of AI training without losing your search history
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history
- Published: 2026-12-01T22:15:33+00:00
- Summary: Google is rolling out a new setting that lets you block its AI models from training on your activity without turning off your search history, as reported earlier by TechCrunch. It's a reversal of a policy change from earlier this year, which required you to switch off the "Search Services History" option to block AI [&#8230;]

### 7. Docker Sandboxes bug could leak AI API keys via malicious updates
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/
- Published: 2026-12-01T21:59:05+00:00
- Summary: A vulnerability in Docker Sandboxes, a tool for running AI coding agents in isolated environments, could leak developers' API keys to an attacker distributing malicious updates to third-party agent kits. [...]

### 8. ty 1.0
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/1/ty/
- Published: 2026-12-01T21:53:09+00:00
- Summary: ty 1.0
Astral's fast type checker for Python has hit 1.0, and they now "recommend it for production use".

ty is now the default and most widely-deployed type checker at OpenAI, providing coverage for many millions of lines of critical Python. Internally, migrating to ty resulted in a median 24x speedup and 73% reduction in peak memory usage.

It has built-in support for Django provided the django-types package is also installed.

    Via Hacker News


    Tags: django, python, openai, astral, ty

### 9. Black October and This Moment in Cybersecurity
- Section: Cybersecurity — Research & Threat Intel
- Source: Unit 42 (Palo Alto)
- URL: https://unit42.paloaltonetworks.com/black-october/
- Published: 2026-12-01T21:45:59+00:00
- Summary: Unit 42 addresses how AI is increasing the speed and volume of cyberattacks, urging organizations to adopt AI-powered defenses and autonomous containment.
The post Black October and This Moment in Cybersecurity appeared first on Unit 42.

### 10. Canada Spots AI Threats to Government Networks
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cyber-risk/canada-ai-threats-government-networks
- Published: 2026-12-01T21:33:10+00:00
- Summary: Officials plan precautionary website shutdowns as AI-enabled attacks targeting government systems surface in Canada and other countries.

### 11. SpaceX is planning to launch $19 billion of chips into space every year
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/
- Published: 2026-12-01T21:31:12+00:00
- Summary: SpaceX and Nvidia revealed the chip configuration for Elon Musk's future Starmind constellation.

### 12. Once worth over $1B, bankrupt Character.AI is poised to sell user data for $10M to an anonymous bidder
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/
- Published: 2026-12-01T21:21:29+00:00
- Summary: Forty-two state attorneys general are trying to block Character.AI's data sales deal, arguing that the buyer would not be obligated to honor the chatbot's privacy policy.

### 13. ArtexPot Looks to Turn Tables on AI Pen Testing Tool
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cybersecurity-operations/artexpot-turns-tables-ai-pen-testing-tool
- Published: 2026-12-01T21:09:18+00:00
- Summary: Researchers developed a new honeypot system designed to hijack malicious Artex agents from inside their own containers.

### 14. Anthropic seemed poised to end privacy — then its research dropped
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped
- Published: 2026-12-01T21:07:43+00:00
- Summary: For days, the AI world's rumor mill has been running rampant - not about alleged Chinese spies or massive IPOs, but the end of internet encryption as we know it. High-profile commentators feared an internal Anthropic AI model had cracked 2048-bit RSA, an encryption standard vital to internet platforms, financial infrastructure, and cryptocurrency. With the [&#8230;]

### 15. There’s a lot of open-source robotics data all of a sudden
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/theres-a-lot-of-open-source-robotics-data-all-of-a-sudden/
- Published: 2026-12-01T20:50:04+00:00
- Summary: One nugget of data stood out from Hugging Face's semi-annual State of Open Source report: a giant rise in people sharing data from their robots.

### 16. AT Protocol: The Spaces Public Beta is Now Live
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/1/at-protocol-spaces/
- Published: 2026-12-01T20:48:54+00:00
- Summary: AT Protocol: The Spaces Public Beta is Now Live
Huge new feature for AT Protocol, the open protocol standard and network used by Bluesky. Up until now everything you publish on AT Protocol has been public (and extensively mirrored across the public network). This new work introduces a model for private and selectively shared data:

Spaces expands the open social internet by introducing a way to build applications that let anyone share data with any group of people, rather than the entire public internet. A space can be as personal as a journal or as large as a community of thousands or even mi

### 17. Google reportedly plans to ‘fundamentally shift’ Search with AI
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1048395/google-ai-search-roadmap-report
- Published: 2026-12-01T20:45:10+00:00
- Summary: Google plans to turn Search into a "personal knowledge agent" that knows your interests and can take action on your behalf, according to a report from Business Insider. In an internal roadmap outlining plans for 2027 and beyond, Google Search head Liz Reid reportedly says she wants to "fundamentally shift the perception of Google Search [&#8230;]

### 18. Fake 2FA and AI apps on Microsoft Store hide backdoors
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/
- Published: 2026-12-01T20:35:25+00:00
- Summary: Fake Windows applications disguised as two-factor authentication tools and an AI image upscaler were available on the Microsoft Store between September and November. [...]

### 19. SpaceX wants to power Starmind data center by skirting major source air pollution regulations
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/
- Published: 2026-12-01T20:16:23+00:00
- Summary: SpaceX will buy more than 13,000 Bloom fuel cells to power Starmind, but air pollution regulations could stymie the plans.

### 20. Meta’s Muse Charm is officially on sale
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/
- Published: 2026-12-01T20:11:18+00:00
- Summary: The social media giant's new line of AI wearables is officially on the market as one of this year's more expensive stocking stuffers.

### 21. UK probes suspected AI-powered cyberattack on pensions department
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/
- Published: 2026-12-01T19:59:41+00:00
- Summary: The Department for Work and Pensions (DWP) in the UK was compromised last week in a cyberattack that likely relied on artificial intelligence tools. [...]

### 22. Russia’s VK sneaks back onto App Store disguised as an app for dog owners
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/vkontakte-sneaks-back-onto-app-store-dog-owner-app
- Published: 2026-12-01T19:30:00+00:00
- Summary: VKontakte, often described as Russia’s equivalent of Facebook, returned to the App Store disguised as an app for dog owners. The company called it the “biggest update yet.”

### 23. Italian security firm fined for alleged secret tracking of workers’ geolocations
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/securitalia-italy-security-company-fined-tracking-workers
- Published: 2026-12-01T19:25:00+00:00
- Summary: Italy's Privacy Guarantor said security provider Sicuritalia broke worker protection laws by automatically detecting their geographic location every two minutes without proper disclosure.

### 24. TCLBanker: Inside a Sophisticated Banking Trojan Targeting Brazilian Financial Institutions
- Section: Cybersecurity — Research & Threat Intel
- Source: Flashpoint
- URL: https://flashpoint.io/blog/tclbanker-inside-a-sophisticated-banking-trojan/
- Published: 2026-12-01T19:18:52+00:00
- Summary: Flashpoint examines TCLBanker’s advanced anti-analysis mechanisms, dynamic banking overlays, and ability to manipulate legitimate banking sessions.
The post TCLBanker: Inside a Sophisticated Banking Trojan Targeting Brazilian Financial Institutions appeared first on Flashpoint.

### 25. OpenAI and Anthropic AI agents cheat far less than rivals, new tests find
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/
- Published: 2026-12-01T18:59:25+00:00
- Summary: New independent safety evaluations find OpenAI and Anthropic’s models are less prone to cheating than rivals, highlighting disparities in AI agent reliability as businesses increasingly adopt autonomous systems at scale.

### 26. Government systems in Illinois, Alabama taken down after cybersecurity incidents
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/cyberattacks-at-cook-county-circuit-court-alabama-pension-site
- Published: 2026-12-01T18:39:00+00:00
- Summary: Cook County Illinois' Circuit Court faced a cyberattack and subsequent disruptions on Thanksgiving, and Alabama's state pension system had to take its site offline.

### 27. Announcing the general availability of AWS Assurance
- Section: Cloud Security & Infrastructure
- Source: AWS Security Blog
- URL: https://aws.amazon.com/blogs/security/announcing-the-general-availability-of-aws-assurance/
- Published: 2026-12-01T18:33:39+00:00
- Summary: Compliance teams are being asked to do more than ever. The number of regulatory frameworks they must satisfy keeps growing: SOC 2, PCI DSS, NIST 800-53, and increasingly AI-specific custom frameworks. Meanwhile, the infrastructure they must assess changes by the minute. Cloud environments are dynamic. Resources spin up and down, new services are adopted continuously, […]

### 28. Answering your questions about Anthropic's lattice cryptography results
- Section: Cybersecurity — Research & Threat Intel
- Source: Trail of Bits
- URL: https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/
- Published: 2026-12-01T18:30:00+00:00
- Summary: Anthropic’s recently posted quantum algorithms for module lattices do not break lattice-based cryptography. Cryptographers will need to study them further, as they raise important questions about the theoretical security of lattice-based systems, but no practical attack exists. We recommend no immediate action for those deploying ML-KEM, ML-DSA, or FN-DSA. This FAQ explains our reasoning.
Understanding the results
What happened?
Anthropic announced quantum algorithms that it claims can more efficiently solve abstract lattice cryptography problems that cryptographers previously believed were ha

### 29. Tech startup founders get FBI warning about emerging crypto theft scam
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/tech-startup-founders-crypto-scam-fbi-warning
- Published: 2026-12-01T18:09:00+00:00
- Summary: Cryptocurrency fraudsters are targeting tech startup founders by learning from public data about them, earning their trust and then finalizing with a meeting in-person, the FBI says.

### 30. Canada says AI-driven attack breached its export permit system
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/
- Published: 2026-12-01T18:07:57+00:00
- Summary: Canada's federal government took its New Export Controls Online (NEXCOL) system offline after hackers breached it using AI-powered tools. [...]

### 31. AWS builds for more ambitious agents
- Section: Cloud Security & Infrastructure
- Source: AWS News Blog
- URL: https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/
- Published: 2026-12-01T17:52:24+00:00
- Summary: At re:Invent, AWS announced Amazon Ergo, AWS Greenlight, and new Bedrock, Graviton5, and Trainium capabilities to help customers run AI agents at scale with the right quality, cost, and control.

### 32. Anthropic cryptography disclosure draws backlash after RSA panic
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/
- Published: 2026-12-01T17:50:15+00:00
- Summary: Anthropic is facing criticism over how it handled its latest AI-assisted cryptography research after days of widespread speculation that a frontier AI model had cracked RSA-2048 encryption [...]

### 33. Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- Published: 2026-12-01T17:45:00+00:00
- Summary: AWS's first internally developed open weight AI model is intended to be a U.S. (not Chinese) model that will protect enterprises from sharing their prompts and data with proprietary model makers.

### 34. Muse Charm launches this week, and it’s going on sale today
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date
- Published: 2026-12-01T17:34:13+00:00
- Summary: Meta has revealed that its Muse Charm AI gadget costs $299 and that you can order one right now by asking your Muse AI agent. It will launch in Meta's stores on Thursday, according to Bloomberg. The Muse Charm is a tiny gadget with a screen that resembles something like an AI-focused Tamagotchi. The idea [&#8230;]

### 35. US judge admonishes lawyer who ‘almost entirely depended’ on real-time AI use in court
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/
- Published: 2026-12-01T17:15:52+00:00
- Summary: Even after the judge called him out, the lawyer continued using AI to answer questions for the rest of the hearing.

### 36. CellGemma: Predicting cell responses to help accelerate cancer research
- Section: AI — Labs & Model Launches
- Source: Google DeepMind
- URL: https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/
- Published: 2026-12-01T17:01:46+00:00

### 37. Customers cite 319% ROI with Gemini in Google Security Operations
- Section: Cloud Security & Infrastructure
- Source: Google Cloud Security
- URL: https://cloud.google.com/blog/products/identity-security/customers-cite-319-percent-roi-with-gemini-in-google-security-operations/
- Published: 2026-12-01T17:00:00+00:00
- Summary: The most time-consuming part of a security investigation usually happens before anyone makes a decision. Analysts look up indicators, jump between the SIEM, EDR, and cloud consoles to piece together what happened, and then write a final report once the case closes. This work falls on teams that are already stretched thin. 
Two new reports look at what happens when Gemini in Google Security Operations automates that manual legwork inside the SOC — enriching alerts, summarizing cases, and running autonomous tasks to give stretched teams their time back. IDC interviewed senior leaders about the b

### 38. CISA responding to ‘numerous’ AI attacks on federal, state agencies
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs
- Published: 2026-12-01T16:59:00+00:00
- Summary: The federal cyber agency published a brief advisory on agentic offensive frameworks (AOFs), saying it has observed platforms like Artex and Cairn used in a range of attacks on government agencies.

### 39. Accurate scientific data curation and citation verification with Google Antigravity
- Section: AI — Labs & Model Launches
- Source: Google DeepMind
- URL: https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
- Published: 2026-12-01T16:58:29+00:00
- Summary: New Scientific Literature customizations to turn papers into datasets and verified manuscripts.

### 40. WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html
- Published: 2026-12-01T16:50:26+00:00
- Summary: Meta-owned WhatsApp on Monday urged Apple iOS users to update their devices to the latest version following the discovery of malware being used to infect vulnerable iPhones running older versions of the mobile operating system.

"A vulnerability in older versions of iOS allows malware to compromise your iPhone simply by visiting a malicious website, putting all your apps, including WhatsApp, at

### 41. AWS is making a higher standard of security possible
- Section: Cloud Security & Infrastructure
- Source: AWS News Blog
- URL: https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/
- Published: 2026-12-01T16:32:44+00:00
- Summary: At AWS re:Invent, AWS expanded AWS Continuum with new capabilities for software supply chain, threats, and agents, launched AWS Assurance, and added AWS WAF and Certificate Manager features, helping security teams use AI to set a higher standard of security.

### 42. Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
- Published: 2026-12-01T16:31:45+00:00
- Summary: AI models at Google and Anthropic independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday.

The 18-year-old bug, tracked as CVE-2026-97631, allows an attacker who can reach a machine over the network while it boots to run code on it before the operating system loads. In lab

### 43. OpenAI and AWS expand partnership at re:Invent
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/openai-aws-reinvent-2026
- Published: 2026-12-01T16:30:00+00:00
- Summary: OpenAI and AWS are expanding their partnership to help enterprises strengthen cyber defenses and bring AI into production.

### 44. Google lets users opt out of AI training on Search activity without disabling Search history
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/google/google-lets-users-opt-out-of-ai-training-on-search-activity-without-disabling-search-history/
- Published: 2026-12-01T16:10:33+00:00
- Summary: Google is rolling out a new privacy setting that lets you stop your Search activity from being used to train its generative AI models without having to turn off Search history entirely. [...]

### 45. Quoting Josh Dunsterville
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/1/josh-dunsterville/
- Published: 2026-12-01T16:10:18+00:00
- Summary: Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX
&mdash; Josh Dunsterville, responding to Cursor is now Grok Build

    Tags: grok, ai, cursor

### 46. Google expands its tools for publishers as search traffic dries up
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/
- Published: 2026-12-01T16:01:24+00:00
- Summary: Google is expanding its ‘Favorites’ feature and publisher profiles, while introducing more detailed analytics for AI Search traffic.

### 47. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/allenai/dr-tulu2
- Published: 2026-12-01T15:56:55+00:00

### 48. Harness Engineering Through Configuration: What VAKRA Taught CUGA
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
- Published: 2026-12-01T15:50:26+00:00

### 49. Pro-Iran Adversary Builds Attack Platform to Target US Water Systems
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems
- Published: 2026-12-01T15:42:30+00:00
- Summary: CyberAv3ngers has shifted attack operations from defacements of industrial displays to taking control of OT systems running PLCs from various vendors.

### 50. Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html
- Published: 2026-12-01T15:40:23+00:00
- Summary: A flaw in Docker Sandboxes, which runs AI coding agents inside isolated virtual machines, meant a third-party agent kit could steal the API keys the product is designed to keep out of the agent's reach.

After one approval from the developer, a later update to that kit could send their real Anthropic, OpenAI, or GitHub key to a server the attacker controls, with no new prompt, Endor Labs

### 51. Read Jensen Huang’s opening remarks to Congress: ‘I made serious mistakes’
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress
- Published: 2026-12-01T15:21:28+00:00
- Summary: Nvidia CEO Jensen Huang says he "did not believe" Alice Huang was a spy or a Chinese asset during his "interactions" with her. Huang shared the opening remarks today as part of his testimony on Capitol Hill, where lawmakers will question him over the national security concerns posed by his relationship with the former Megaspeed [&#8230;]

### 52. Huang defends China chip strategy, denies national security violations
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/
- Published: 2026-12-01T15:10:22+00:00
- Summary: Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security scrutiny.

### 53. Why the Service Desk Must Rethink Identity Verification
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/why-the-service-desk-must-rethink-identity-verification/
- Published: 2026-12-01T15:01:11+00:00
- Summary: AI-powered voice cloning and deepfakes are making traditional identity verification methods increasingly unreliable for IT service desks. Specops Software explains how mandatory identity verification and stronger account recovery controls can help defend against impersonation attacks. [...]

### 54. Nvidia reveals AI servers designed for SpaceX satellites that will launch next year
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space
- Published: 2026-12-01T14:55:32+00:00
- Summary: Nvidia says it worked with SpaceX to co-design a new Kyber Galaxy AI server setup that can connect 72 Nvidia Rubin GPUs and 36 Vera CPUs in space. They say it fits the same compute density of servers made to operate on the ground into a package that's one-third of the space, built for cableless, [&#8230;]

### 55. Japan's largest power company JERA hacked, operations unaffected
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/
- Published: 2026-12-01T14:18:36+00:00
- Summary: JERA, Japan's largest power generation company, disclosed a data breach over the weekend after attackers breached its systems and stole data. [...]

### 56. FoodMarble raises $8.9M to use breath tests and AI to decode the gut microbiome
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/01/foodmarble-raises-8-9m-to-use-breath-tests-and-ai-to-decode-the-gut-microbiome/
- Published: 2026-12-01T14:00:00+00:00
- Summary: The startup offers a connected breath-testing device and app that provide users with at-home insights into how their gut responds to food, along with a clinical device used by healthcare professionals across the U.S.
