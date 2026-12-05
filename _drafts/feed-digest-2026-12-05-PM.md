# Digest — 2026-12-05 PM

- Window: last 14h
- Raw items considered: 17
- Relevant: 5
- Skippable: 12

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Active Exploitation of Veeam Service Provider Console Flaws Confirmed (CVE-2026-58072) — `2026-12-05-veeam-openemr-vulnerabilities-active-exploitation.md`
- [x] **[HIGH]** OpenAI and Anthropic Confirm Cryptography Weaknesses Found During AI Model Testing — `2026-12-05-openai-anthropic-cryptography-weaknesses.md`
- [x] **[HIGH]** FBI Warns of Autonomous AI Frameworks Used in Attacks on Government, Critical Infrastructure — `2026-12-05-fbi-warns-autonomous-ai-attacks-critical-infrastructure.md`
- [x] **[MEDIUM]** GL.iNet Confirms Reverse Shells to Customer Routers During Breach Response — `2026-12-05-gl-inet-reverse-shells-customer-routers.md`
- [x] **[MEDIUM]** Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027 — `2026-12-05-chrome-distrust-p256-ca-keys-2027.md`

## Relevant (details)

### 1. Active Exploitation of Veeam Service Provider Console Flaws Confirmed (CVE-2026-58072)
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `vulnerability`
- **Slug:** `veeam-openemr-vulnerabilities-active-exploitation`
- **Must-know:** no
- **Summary:** The Canadian Centre for Cyber Security warned that vulnerabilities in Veeam's Service Provider Console and OpenEMR are under active exploitation, including CVE-2026-58072 (CVSS 9.0), an arbitrary file write flaw. Veeam patched the flaw in August 2026 (v9.3.0.35057); this is active exploitation of a known, already-patched bug, not a zero-day.

### 2. OpenAI and Anthropic Confirm Cryptography Weaknesses Found During AI Model Testing
- **Source:** The Hacker News — https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `anthropic`, `openai`, `vulnerability`, `post-quantum-cryptography`
- **Slug:** `openai-anthropic-cryptography-weaknesses`
- **Must-know:** no
- **Summary:** OpenAI and Anthropic jointly disclosed that researchers at both companies separately found weaknesses in cryptography underlying internet security while testing unreleased AI models. The companies say the flaws are mathematical, not AI-introduced, aren't an immediate public threat, and don't affect NIST's post-quantum standards; this follows this week's US government warning and the NSA's PQC migration directive.
- **Note:** Also covered by TechCrunch AI, The Verge AI, BleepingComputer, Simon Willison, and OpenAI's own blog — The Hacker News chosen as the clearest technical writeup; others listed as skippable duplicates below.

### 3. FBI Warns of Autonomous AI Frameworks Used in Attacks on Government, Critical Infrastructure
- **Source:** The Hacker News — https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `llm`, `ai-safety`, `ai-assisted-attacks`
- **Slug:** `fbi-warns-autonomous-ai-attacks-critical-infrastructure`
- **Must-know:** no
- **Summary:** The FBI warned that threat actors are using autonomous AI frameworks to attack government, law enforcement, and critical infrastructure organizations worldwide, with campaigns running since at least October 2026. The tools automate intrusion steps from reconnaissance through data theft, though human operators still direct them; no specific IOCs were published in the alert.

### 4. GL.iNet Confirms Reverse Shells to Customer Routers During Breach Response
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`, `iot-security`
- **Slug:** `gl-inet-reverse-shells-customer-routers`
- **Must-know:** no
- **Summary:** GL.iNet confirmed it opened reverse-shell connections to customer routers while responding to a November 2026 security breach, using an IP address researchers had previously flagged as suspicious. The company says the connections were its own incident-response activity, not attacker action; no further technical detail on the original breach was disclosed.

### 5. Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `appsec`, `pki`
- **Slug:** `chrome-distrust-p256-ca-keys-2027`
- **Must-know:** no
- **Summary:** Google announced that Chrome will stop trusting certificate chains whose CA key uses ECDSA P-256 — one of the most common CA key types — starting March 15, 2027; affected sites will show a full-page warning instead of loading. The trigger is the CA's key in the chain, not the site's own key.

## Skippable

- **Mixpanel discloses new security breach impacting customers** — BleepingComputer. Feed summary gives no victim count or technical detail to assess scope/severity.
- **OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'** — TechCrunch AI. Duplicate coverage of the OpenAI/Anthropic cryptography story; The Hacker News writeup used instead.
- **OpenAI and Anthropic found 'weaknesses' in internet cryptography** — The Verge AI. Duplicate coverage of the same story.
- **Anthropic, OpenAI confirm flaws in cryptography securing the internet** — BleepingComputer. Duplicate coverage of the same story.
- **YouTube says it's cutting off 'fully AI' tracks from subscription payouts** — TechCrunch AI. Content-monetization policy change, no security angle.
- **British Spy Chief Warns of AI's 'Catastrophic Risks' and Cyber Disruption Ahead** — SecurityWeek. General policy commentary with no new technical detail or incident.
- **Quoting Joint statement from OpenAI and Anthropic** — Simon Willison. Duplicate coverage/quoting of the same cryptography statement.
- **Jensen Huang does not recall** — TechCrunch AI. Congressional testimony color piece, no security substance.
- **How to train your robot, with Odyssey CEO Oliver Cameron** — The Verge AI. Podcast interview, no security angle.
- **CTM360: Fake Google Play and App Store pages push casino scams** — BleepingComputer. Feed summary was empty; no technical detail or IOCs to report.
- **The State of Cybersecurity in the Age of AI** — The Hacker News. Sponsored/vendor-roundup content, not news.
- **Joint statement from OpenAI and Anthropic on recent advances in cryptography** — OpenAI Blog. Duplicate (primary source) of the same cryptography story; The Hacker News writeup used instead.
