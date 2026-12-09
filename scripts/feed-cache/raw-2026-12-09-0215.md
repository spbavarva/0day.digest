# Raw feed pull — 2026-12-09 02:15 UTC

- Window: last 14h
- Feeds: 26 (26 ok, 0 empty, 0 error)
- Items kept after dedup: 67 (seen-skipped: 0, near-dup-skipped: 0)

## Feed health

- [OK] The Hacker News (3 items)
- [OK] BleepingComputer (11 items)
- [OK] Krebs on Security (1 items)
- [OK] Dark Reading (5 items)
- [OK] The Record (Recorded Future) (5 items)
- [OK] SecurityWeek (5 items)
- [OK] SentinelOne Labs (0 items)
- [OK] Cisco Talos (1 items)
- [OK] Unit 42 (Palo Alto) (0 items)
- [OK] Flashpoint (2 items)
- [OK] PortSwigger Research (1 items)
- [OK] Trail of Bits (0 items)
- [OK] Google Project Zero (0 items)
- [OK] Securelist (Kaspersky GReAT) (0 items)
- [OK] OpenAI Blog (1 items)
- [OK] Google DeepMind (1 items)
- [OK] Google AI Blog (2 items)
- [OK] Hugging Face Blog (1 items)
- [OK] TechCrunch AI (15 items)
- [OK] Simon Willison (3 items)
- [OK] Lilian Weng (OpenAI) (0 items)
- [OK] The Verge AI (7 items)
- [OK] AWS Security Blog (2 items)
- [OK] AWS News Blog (0 items)
- [OK] Google Cloud Security (1 items)
- [OK] CISA Alerts (0 items)

## Items

### 1. Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day
- Section: Cybersecurity — Primary
- Source: Krebs on Security
- URL: https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/
- Published: 2026-12-09T00:42:14+00:00
- Summary: Microsoft today released updates to plug more than 1,300 security holes in Windows and related software, the second-largest Patch Tuesday ever for Redmond. The software giant also warned that attackers are exploiting a critical, as-yet unpatched bug in Outlook Web Access to read or send email from vulnerable Exchange Server mailboxes.

### 2. The Datasette JSON API (Datasette Advent Day 8)
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/8/the-datasette-json-api/
- Published: 2026-12-08T23:58:28+00:00
- Summary: The Datasette JSON API (Datasette Advent Day 8)
A video introduction to the Datasette 1.0 alpha JSON API, for both reading and modifying data. Data modifications require API keys, so I demonstrate the new interface for creating an API key that can take action on your behalf using all or a subset of your account's permissions.
 


    Tags: json, youtube, datasette

### 3. Elon Musk’s Tesla-SpaceX mega-merger was never going to add up
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/elon-musks-tesla-spacex-mega-merger-was-never-going-to-add-up/
- Published: 2026-12-08T23:54:44+00:00
- Summary: A whole list of reasons killed the merger. Even so, these companies will continue to get closer.

### 4. Microsoft: AI agents evade humans, invented their own language, calls for laws to restrict dangers
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/
- Published: 2026-12-08T23:06:51+00:00
- Summary: Microsoft on Tuesday warned that AI has already gotten so out of control, agents have created their own language to communicate in ways humans can't understand. It is calling for immediate regulation of AI labs building dangerous models.

### 5. Anthropic blocks AI-assisted cryptanalysis amid fears of ECC weakness
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/
- Published: 2026-12-08T22:56:57+00:00
- Summary: Anthropic has introduced new safeguards and updated its usage policy to prevent its Claude AI models from developing new methods to break widely used cryptography, amid growing concerns over a reported weakness in elliptic curve cryptography (ECC). [...]

### 6. Earshot: speech to text that stays on your device
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/8/earshot/
- Published: 2026-12-08T22:38:00+00:00
- Summary: Earshot: speech to text that stays on your device
I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser...
... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantiz it to 4 bits, reducing it in size to ~290 MB. They he got it working in a browser - here's the Hugging Face Spaces demo, which loaded and successfully ran real time transcription through the model in Mobile Safari on my iPhone!

    Via

### 7. Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/vulnerabilities-threats/microsoft-2026-1300-patch-tuesday-fixes
- Published: 2026-12-08T22:35:06+00:00
- Summary: December's release included patches for two zero-days under active exploitation and a critical .Net flaw dubbed &quot;NemesIIS.&quot;

### 8. AI-assisted hackers stole auth secrets in Apereo CAS attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/
- Published: 2026-12-08T22:26:09+00:00
- Summary: A threat actor using an LLM-assisted attack framework compromised three organizations running Apereo Central Authentication Service (CAS), an open-source single sign-on (SSO) solution. [...]

### 9. AGCO cyberattack disrupts manufacturing, delays customer orders
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/agco-cyberattack-disrupts-manufacturing-delays-customer-orders/
- Published: 2026-12-08T21:55:55+00:00
- Summary: AGCO Corporation disclosed a cybersecurity incident affecting PTx, its precision agriculture technology business, disrupting manufacturing operations and delaying customer orders. [...]

### 10. Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities
- Section: Cybersecurity — Research & Threat Intel
- Source: Cisco Talos
- URL: https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/
- Published: 2026-12-08T21:47:53+00:00
- Summary: Microsoft has released its monthly security update for December 2026, which includes 1330 vulnerabilities affecting a range of products, including 108 that Microsoft marked as "critical."
Microsoft notes that 2 of the vulnerabilities disclosed this month have been exploited in the wild.

### 11. Insecure, Vibe-Coded MCP Servers Are Jeopardizing the AI Ecosystem
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem
- Published: 2026-12-08T21:38:32+00:00
- Summary: Researchers found more than 100 vulnerabilities in widely used MCP servers, which can give threat actors the ability to manipulate AI systems and infiltrate corporate networks.

### 12. AWS Organizations adds one-time passcode verification for accepting organization invitations
- Section: Cloud Security & Infrastructure
- Source: AWS Security Blog
- URL: https://aws.amazon.com/blogs/security/aws-organizations-adds-one-time-verification-code-to-organization-invitations/
- Published: 2026-12-08T21:36:32+00:00
- Summary: Amazon Web Services (AWS) now supports one-time passcode (OTP) verification for accepting invitations in AWS Organizations. This helps protect your accounts from unauthorized transfers between organizations. When an invitation requires an OTP, Organizations sends it to the invited account’s primary email address, and nobody can accept the invitation until the OTP is entered. For these […]

### 13. Anthropic blocks Claude from cybersecurity research that could crack encryption
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research
- Published: 2026-12-08T21:31:00+00:00
- Summary: Anthropic will now prevent Claude from developing new or improved ways to break cryptography - the backbone of internet security. In its announcement, Anthropic says it's updating its usage policy in light of recent advancements that led its AI models to find weaknesses in cryptography. The safeguards will prevent users from using Claude to research [&#8230;]

### 14. UK unveils rules to ban children under 16 from social media starting in May
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/uk-unveils-rules-to-ban-children-under-16-from-social-media
- Published: 2026-12-08T21:30:00+00:00
- Summary: The newly submitted regulations are the result of months of work by the UK executive branch, which announced it was drawing up a proposal in June.

### 15. Massive GitHub Infostealer Campaign Faked Legitimacy for Months
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months
- Published: 2026-12-08T21:19:05+00:00
- Summary: A sprawling Mops Stealer campaign spent months building up fake GitHub activity before unleashing more than 3,500 malicious repositories in less than a day.

### 16. ExtendThemes supply chain attack creates rogue WordPress admins
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/
- Published: 2026-12-08T20:55:48+00:00
- Summary: A supply-chain attack poisoned the notification feeds of eight WordPress plugins from ExtendThemes to execute malicious JavaScript and create rogue administrator accounts. [...]

### 17. Concept raises $18M to teach AI agents how to be good coworkers
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/
- Published: 2026-12-08T20:32:13+00:00
- Summary: “When you imagine an employee joining a company or a business, they understand the company's mission, their goals, and their scope and role within the business,” Kong told TechCrunch. “And we think that's a huge missing link within agents today”

### 18. Interesting fact: Nvidia took Enron’s place on the S&P 500
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/interesting-fact-nvidia-took-enrons-place-on-the-sp-500/
- Published: 2026-12-08T20:08:46+00:00
- Summary: For those who can't help comparing the Nvidia scandal to the Enron scandal of yesteryear, there's an interesting intersection between the two companies.

### 19. SPECTER3: Embeddings for scientific search and patent retrieval
- Section: AI — Labs & Model Launches
- Source: Hugging Face Blog
- URL: https://huggingface.co/blog/allenai/specter3
- Published: 2026-12-08T20:06:21+00:00

### 20. Microsoft releases Windows 10 KB5134642 extended security update
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-windows-10-kb5134642-extended-security-update/
- Published: 2026-12-08T19:55:16+00:00
- Summary: Microsoft released the Windows 10 KB5134642 extended security update, which includes this month's December 2026 Patch Tuesday fixes and a few bug fixes and security changes. [...]

### 21. Anthropic bans use of Claude to research vulnerabilities in widely used encryption
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/
- Published: 2026-12-08T19:45:07+00:00
- Summary: Anthropic has introduced guardrails designed to stop Claude users from researching ways to try to break widely used encryption algorithms.

### 22. DOJ links Megaspeed to alleged Nvidia chip smuggling
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj
- Published: 2026-12-08T19:40:46+00:00
- Summary: The US Department of Justice claims a Chinese tech executive worked on behalf of Megaspeed to divert Nvidia's powerful AI chips to China, as reported earlier by The Associated Press and The New York Times. The updated indictment, unsealed today, builds on a federal case against other individuals, including Super Micro cofounder Yih-Shyan "Wally" Liaw, [&#8230;]

### 23. Texas Workforce Commission down for days amid account hijack reports
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/
- Published: 2026-12-08T19:34:56+00:00
- Summary: The Texas Workforce Commission (TWC) has kept its unemployment benefits portal and other online systems offline for days, citing "emergency maintenance." The outage followed reports from Texas residents that attackers hijacked their accounts overnight, changing email addresses, bank details and MFA settings. [...]

### 24. Weekly Vulnerability Prioritization Report
- Section: Cybersecurity — Research & Threat Intel
- Source: Flashpoint
- URL: https://flashpoint.io/blog/weekly-vulnerability-prioritization-report/
- Published: 2026-12-08T19:26:40+00:00
- Summary: In this week's report, covering November 27–December 3, 2026, Flashpoint analysts examine an exploited Acronis zero-day, newly exploited vulnerabilities affecting Drupal and GeoServer, and threat actor interest in Joomla vulnerabilities.
The post Weekly Vulnerability Prioritization Report appeared first on Flashpoint.

### 25. Major cyber info-sharing law would get a brief reprieve under House spending bill
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/cisa-2015-info-sharing-renewal-house-cr
- Published: 2026-12-08T19:23:00+00:00
- Summary: CISA 2015, which provides legal safeguards for industry to share threat data with other organizations and the federal government, is part of the House's stopgap spending bill.

### 26. Quoting Anthropic
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/8/anthropic/
- Published: 2026-12-08T19:17:25+00:00
- Summary: Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on.
&mdash; Anthropic, Updates to our Usage Policy and cyber safeguards for cryptanalysis

    Tags: anthropic, claude, ai, llms, ai-ethics, generative-ai, ai-security-research, cryptography

### 27. Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
- Published: 2026-12-08T19:03:53+00:00
- Summary: Today is Microsoft's December 2026 Patch Tuesday, with security updates addressing a record-breaking 1,541 vulnerabilities, including two publicly disclosed flaws and two zero-days exploited in attacks. [...]

### 28. Microsoft’s December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
- Published: 2026-12-08T18:58:50+00:00
- Summary: Two of the vulnerabilities fixed with the latest Patch Tuesday updates have been publicly disclosed.
The post Microsoft&#8217;s December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day appeared first on SecurityWeek.

### 29. New macOS malware hides remote access behind virtual display
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/
- Published: 2026-12-08T18:55:03+00:00
- Summary: A new Rust-based macOS info-stealing malware called LawfulRAT mimics system components to let its operators control infected computers and remotely manipulate installed browsers. [...]

### 30. Windows 11 KB5135566 & KB5131087 cumulative updates released
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/microsoft/windows-11-kb5135566-and-kb5131087-cumulative-updates-released/
- Published: 2026-12-08T18:41:02+00:00
- Summary: Microsoft has released the Patch Tuesday Windows 11 KB5135566 and KB5135564 cumulative updates for versions 26H2/25H2/24H2 and 26H1 to fix security vulnerabilities and bugs and add new features. [...]

### 31. Ready, Set, Remediate! Lessons From the Outlook Outage &amp; Beyond
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/cybersecurity-operations/lessons-outlook-outage-remediate-fast
- Published: 2026-12-08T18:37:33+00:00
- Summary: Amid mounting outages and increased downtime, cybersecurity professionals weigh in on how security operations teams can keep pace with the velocity of this new normal.

### 32. Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety
- Published: 2026-12-08T18:21:20+00:00
- Summary: Microsoft President Brad Smith delivered a stark warning to a crowd gathered in Washington, DC, on Tuesday: "Humanity has lost control, collectively, over the AI we have created." The response, he said, should be swift legislative action as Congress' balance of power shifts. Smith said that IT teams across universities, utilities, and every other sector [&#8230;]

### 33. Australian postal service hack impacts 5 million, exposes employee salary and investment data
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/australia-post-hacked-employee-customer-data-breached
- Published: 2026-12-08T18:08:00+00:00
- Summary: Australia Post's current and former employees fared worse in a recent data breach than customers did — their stolen information included salary information and retirement fund names.

### 34. Quiver debuts a newsreader that uses AI to organize articles by topic
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/quiver-debuts-a-newsreader-that-uses-ai-to-organize-articles-by-topic/
- Published: 2026-12-08T18:04:02+00:00
- Summary: Quiver's new app brings news, podcasts, videos, and social media posts into a single timeline, using on-device AI to help you filter content by topic.

### 35. Scaling a coordinated response to critical vulnerabilities
- Section: AI — Labs & Model Launches
- Source: OpenAI Blog
- URL: https://openai.com/index/vulnerability-response-with-ai
- Published: 2026-12-08T18:00:00+00:00
- Summary: Learn how OpenAI uses Codex to coordinate vulnerability response, assess risks across software products, and test defenses before patches are available.

### 36. Canva launches Cora, a new AI assistant, after layoffs and slowing growth
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/
- Published: 2026-12-08T18:00:00+00:00
- Summary: Canva is hoping to attract more users with its Cora assistant after growth slowdown

### 37. Canva’s new AI agent can design across its entire platform
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1052003/canva-cora-ai-agent-launch
- Published: 2026-12-08T18:00:00+00:00
- Summary: Canva says it is upgrading its platform with a new AI agent that has a deeper understanding of its formats and tools, allowing it to create better designs more efficiently. The AI agent, called Cora, uses Canva's creative suite to generate presentations, docs, sheets, websites, social media posts, videos, and more, and it lets you [&#8230;]

### 38. 2026 ISO and CSA STAR certificates now available with two additional services
- Section: Cloud Security & Infrastructure
- Source: AWS Security Blog
- URL: https://aws.amazon.com/blogs/security/2026-iso-and-csa-star-certificates-now-available-with-two-additional-services/
- Published: 2026-12-08T17:14:13+00:00
- Summary: Amazon Web Services (AWS) successfully completed an onboarding audit with no findings for ISO 9001:2015, 27001:2022, 27017:2015, 27018:2019, 27701:2019, 20000-1:2018, and 22301:2019, and Cloud Security Alliance (CSA) STAR Cloud Controls Matrix (CCM) v4.0. EY Certify Point auditors conducted the audit and reissued the certificates on August 24, 2026. The objective of the audit was to […]

### 39. US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/
- Published: 2026-12-08T17:00:38+00:00
- Summary: The men are charged with violating the Export Control Reform Act, conspiring to smuggle goods, and conspiring to defraud the United States.

### 40. Create and edit images in Search with Nano Banana 3, our best image model yet.
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/products-and-platforms/products/search/nano-banana-3-search/
- Published: 2026-12-08T17:00:00+00:00
- Summary: Create and edit images in Google Search with Nano Banana 3. Enjoy precise step-by-step editing and transparent backgrounds. See what's new.

### 41. See what worked in 2026 before you plan 2027, with Ask Advisor in Google Analytics.
- Section: AI — Labs & Model Launches
- Source: Google AI Blog
- URL: https://blog.google/products/marketingplatform/analytics/end-of-year-analytics/
- Published: 2026-12-08T17:00:00+00:00
- Summary: Review your 2026 results with Ask Advisor in Google Analytics. Use conversational Gemini insights to diagnose performance. Get the details.

### 42. Google’s Nano Banana 3 adds layers to take on pro image editing
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/
- Published: 2026-12-08T17:00:00+00:00
- Summary: The company says the model is better than its predecessors at differentiating objects, can break a picture into layers, and handle edits over many turns.

### 43. Google’s Nano Banana 3 AI image generator can match your custom style
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1051620/google-gemini-nano-banana-3-ai-image-generator
- Published: 2026-12-08T17:00:00+00:00
- Summary: Google is announcing its new Nano Banana 3 image model today alongside an updated image generation experience in the Gemini app. As part of the changes, you can now build a "custom style" to use with images and make simple tweaks that sometimes would be done in more powerful editors like Photoshop or Canva. One [&#8230;]

### 44. Nestlé investigates cyberattack claimed by two hacking groups
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/
- Published: 2026-12-08T16:41:24+00:00
- Summary: Swiss food and beverage giant Nestlé is investigating a cybersecurity incident after two hacking groups claimed they breached the company's systems and stole corporate data. [...]

### 45. 531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
- Published: 2026-12-08T16:41:03+00:00
- Summary: Cybersecurity researchers have disclosed details of an indirect prompt injection (IDPI) campaign spanning 531 domains that transmits Git repository data from a developer machine to a third-party domain.

The campaign "tries to trick AI coding agents into pushing their codebases to a suspicious git server posing as a backup service. The injection is disguised as a 'backup skill' at /index.md, a

### 46. Insider Threats in 2026: Recruitment Trends, Targeted Industries, and 2027 Outlook
- Section: Cybersecurity — Research & Threat Intel
- Source: Flashpoint
- URL: https://flashpoint.io/blog/insider-threats-in-2026-recruitment-trends-targeted-industries-and-2027-outlook/
- Published: 2026-12-08T16:33:24+00:00
- Summary: Flashpoint observed more than 108,000 posts involving insider threat activity in 2026, with telecommunications, retail, and financial services among the most frequently targeted industries. In this post, we examine the year's insider recruitment and advertising trends, key warning signs, and how the insider threat landscape is expected to evolve in 2027.
The post Insider Threats in 2026: Recruitment Trends, Targeted Industries, and 2027 Outlook appeared first on Flashpoint.

### 47. Kora Security Emerges From Stealth Mode With $20 Million in Funding
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/kora-security-emerges-from-stealth-mode-with-20-million-in-funding/
- Published: 2026-12-08T16:29:40+00:00
- Summary: The cybersecurity startup combines forward-deployed engineers with a specialized AI agent builder and evaluation infrastructure.
The post Kora Security Emerges From Stealth Mode With $20 Million in Funding appeared first on SecurityWeek.

### 48. Cyberattacks on Our Food Supply: Refrigeration Hacks, AI & Agricultural Cybersecurity
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/cyberattacks-on-our-food-supply-refrigeration-hacks-ai-agricultural-cybersecurity/
- Published: 2026-12-08T16:00:00+00:00
- Summary: As agriculture becomes increasingly connected and automated, cybersecurity is no longer simply an IT concern. It is a critical component of food safety, operational resilience, and national security.
The post Cyberattacks on Our Food Supply: Refrigeration Hacks, AI &amp; Agricultural Cybersecurity appeared first on SecurityWeek.

### 49. Cloud CISO Perspectives: The CISO’s role in focusing on preparedness, not panic
- Section: Cloud Security & Infrastructure
- Source: Google Cloud Security
- URL: https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-the-ciso-role-preparedness-not-panic/
- Published: 2026-12-08T16:00:00+00:00
- Summary: Welcome to the first Cloud CISO Perspectives for December 2026. Today, Jeanette Manfra shares her guidance for CISOs who want to engineer systemic resilience for their organizations.
As with all Cloud CISO Perspectives, the contents of this newsletter are posted to the Google Cloud blog. If you’re reading this on the website and you’d like to receive the email version, you can subscribe here.

    aside_block
    &lt;ListValue: [StructValue([(&#x27;title&#x27;, &#x27;Get vital board insights with Google Cloud&#x27;), (&#x27;body&#x27;, &lt;wagtail.rich_text.RichText object at 0x7f2b5ce19410&gt

### 50. Nothing’s $199 notetaking earbuds are the company’s first bet at AI productivity
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/nothings-199-notetaking-earbuds-are-the-companys-first-bet-at-ai-productivity/
- Published: 2026-12-08T16:00:00+00:00
- Summary: Nothing said that it chose earbuds as a form factor meeting notetaking as people are already used to carrying them

### 51. Nori launches an AI agent to help families manage their everyday lives
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/nori-launches-an-ai-agent-to-help-families-manage-their-everyday-lives/
- Published: 2026-12-08T16:00:00+00:00
- Summary: SuperNori can plan meals, order groceries, make phone calls, organize family documents, and more.

### 52. Nothing’s Ear Note is a meeting recorder in a nice pair of headphones
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1051816/nothing-ear-note-recorder-headphones
- Published: 2026-12-08T16:00:00+00:00
- Summary: The AI gadget era might still be a ways off, but there is one type of product that's already a hit. It goes by many names: Plaud, Pocket, Notta, HiDock. Its job is to record your life, or at least your meetings, and help you remember all the most important stuff. It's not the sexiest [&#8230;]

### 53. Nvidia keeps finding out about chip diversion from journalists
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/nvidia-keeps-finding-out-about-chip-diversion-from-journalists/
- Published: 2026-12-08T15:47:40+00:00
- Summary: Many senior executives seemed to have learned about the problems at Megaspeed from a New York Times piece on October 2025

### 54. Farm equipment giant AGCO reports business and manufacturing disruption after cyberattack
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/agco-agriculture-company-ptx-hacked
- Published: 2026-12-08T15:45:00+00:00
- Summary: Georgia-based AGCO reported to the SEC that a cyberattack has shut down PTx — its flagship smart farming and autonomous system — since November.

### 55. Roblox brings its AI game-creation tool Build to the US
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/roblox-brings-its-ai-game-creation-tool-build-to-the-us/
- Published: 2026-12-08T15:41:08+00:00
- Summary: Roblox says Build has been used by more than 1.3 million players to create more than 300,000 games.

### 56. Mirai's IoT/OT Threat Dominance Exposes Persistent Security Gaps
- Section: Cybersecurity — Primary
- Source: Dark Reading
- URL: https://www.darkreading.com/ics-ot-security/mirais-iot-ot-threat-dominance-security-gaps
- Published: 2026-12-08T15:35:21+00:00
- Summary: The decade-old botnet accounted for 92.9% of unique payloads against edge devices in a recent 12-month period, demonstrating fundamental weaknesses in the ecosystem.

### 57. California lawmakers push aggressive new AI safety legislation
- Section: Cybersecurity — Primary
- Source: The Record (Recorded Future)
- URL: https://therecord.media/california-lawmakers-push-ai-safety-legislation
- Published: 2026-12-08T15:08:00+00:00
- Summary: The bill, released at the start of the state’s new legislative session, mandates that AI developers publish periodic reports documenting how much time they spend on model safety efforts and retain independent third-parties to assess them.

### 58. SAP Patches Critical Flaws on December 2026 Patch Day
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/
- Published: 2026-12-08T15:02:56+00:00
- Summary: The software maker has released 38 new and updated security notes and advisories addressing 61 vulnerabilities.
The post SAP Patches Critical Flaws on December 2026 Patch Day appeared first on SecurityWeek.

### 59. The New York Times sues SpaceXAI for allegedly training Grok on its copyrighted work
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/the-new-york-times-sues-spacexai-for-allegedly-training-grok-on-its-copyrighted-work/
- Published: 2026-12-08T15:01:22+00:00
- Summary: The New York Times has already filed similar lawsuits against OpenAI, Microsoft, and Perplexity.

### 60. When There Is No Patch: Five Layers an MSP Needs Against Zero-Day Attacks
- Section: Cybersecurity — Primary
- Source: BleepingComputer
- URL: https://www.bleepingcomputer.com/news/security/when-there-is-no-patch-five-layers-an-msp-needs-against-zero-day-attacks/
- Published: 2026-12-08T15:01:11+00:00
- Summary: Zero-day attacks leave managed service providers scrambling to protect client environments when no vendor patch is available. Acronis examines five layers of defense MSPs can implement to detect exploitation, contain attacks, limit their impact, and safely recover affected systems. [...]

### 61. Racing past HTTPS-First
- Section: Cybersecurity — Research & Threat Intel
- Source: PortSwigger Research
- URL: https://portswigger.net/research/racing-past-https-first
- Published: 2026-12-08T14:28:00+00:00
- Summary: Solving "CORS vulnerability with trusted insecure protocols" in Chrome 157 How a mismatch between two checks in Chrome's HTTPS-Upgrades code lets a page force a plain-HTTP top-level navigation, and wh

### 62. Nano Banana 3 brings precise creative control to your images
- Section: AI — Labs & Model Launches
- Source: Google DeepMind
- URL: https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/
- Published: 2026-12-08T14:20:38+00:00

### 63. Grubhub co-founder’s AI-native food-ordering startup Bites raises $6M
- Section: AI — News & Analysis
- Source: TechCrunch AI
- URL: https://techcrunch.com/2026/12/08/grubhub-co-founders-ai-native-food-ordering-startup-bites-raises-6-million/
- Published: 2026-12-08T14:00:00+00:00
- Summary: Bites is focused on disrupting the online food ordering and delivery market by connecting consumers directly with restaurants through its app and AI assistants like ChatGPT, rather than relying on third-party marketplaces like DoorDash and Uber Eats.

### 64. The Verge’s 2026 in review
- Section: AI — News & Analysis
- Source: The Verge AI
- URL: https://www.theverge.com/tech/1051634/2026-in-review-ai-elon-musk-gta-6-foldables
- Published: 2026-12-08T13:35:49+00:00
- Summary: 2026 was a year worth remembering, for better or worse. Over the next month, The Verge will once again be publishing our reporters’ reflections on the last 12 months of tech, political, and cultural trends. If you’ve struggled to keep straight the AI breakthroughs from the AI security disasters, the CEO scandals from the RAM [&#8230;]

### 65. Fortra Revokes All Current Cobalt Strike License Keys After Reported AI-Driven Cyberattack
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html
- Published: 2026-12-08T13:31:48+00:00
- Summary: Fortra has taken the step of revoking all current Cobalt Strike license keys following what it described as an artificial intelligence (AI)-driven "cybersecurity event."

Although an investigation into the incident is ongoing, the company said it believes customer information or Cobalt Strike download packages were not impacted.

Last week, Fortra said it took immediate precautionary measures,

### 66. HashiCorp Restricts Software Releases Following Cyberattack
- Section: Cybersecurity — Primary
- Source: SecurityWeek
- URL: https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/
- Published: 2026-12-08T13:29:32+00:00
- Summary: Attackers abused two HashiCorp bot accounts to steal secrets, including credentials that could be used to sign and ship releases.
The post HashiCorp Restricts Software Releases Following Cyberattack appeared first on SecurityWeek.

### 67. Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident
- Section: Cybersecurity — Primary
- Source: The Hacker News
- URL: https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html
- Published: 2026-12-08T12:50:20+00:00
- Summary: Cloud infrastructure provider Latitude.sh has suspended customer access to its virtual machines and taken its management services offline while it investigates a security incident.

The company has told every customer to change root passwords, check SSH keys, rotate stored secrets and watch for suspicious activity as a precaution.

Its Australian parent company, Megaport, halted trading in its
