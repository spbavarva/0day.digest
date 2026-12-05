# Digest — 2026-12-05 PM

- Window: last 14h
- Raw items considered: 9
- Relevant: 5
- Skippable: 4

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[MEDIUM]** GL.iNet Admits Using Reverse Shells on Customer Routers During Breach Response — `2026-12-05-glinet-reverse-shell-breach-response.md`
- [x] **[INFORMATIONAL]** Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027 — `2026-12-05-chrome-distrust-p256-ca-keys.md`
- [x] **[CRITICAL]** Hackers Exploit Veeam and OpenEMR Flaws in Active Cyberattacks — `2026-12-05-veeam-openemr-vulnerabilities-exploited.md`
- [x] **[HIGH]** Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months — `2026-12-05-ultramob-spyware-apple-app-store.md`
- [x] **[CRITICAL]** CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation — `2026-12-05-cisa-pingidm-azure-api-management-flaws.md`

## Relevant (details)

### 1. GL.iNet Admits Using Reverse Shells on Customer Routers During Breach Response
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `data-breach`, `iot`
- **Slug:** `glinet-reverse-shell-breach-response`
- **Must-know:** no
- **Summary:** GL.iNet confirmed it opened reverse-shell connections to customer routers while responding to a breach disclosed in November, using an IP address researchers had already flagged as suspicious. No details on how shell access was established or what was accessed have been disclosed.

### 2. Google Chrome to Distrust CA Keys Using ECDSA P-256 Starting March 2027
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
- **Section:** Cybersecurity — Primary
- **Severity:** informational
- **Tags:** `appsec`, `cryptography`
- **Slug:** `chrome-distrust-p256-ca-keys`
- **Must-know:** no
- **Summary:** Chrome will stop trusting certificate chains anchored by a CA key using ECDSA P-256, one of the most common CA key types, starting March 15, 2027. Affected sites will show a full-page warning instead of loading.

### 3. Hackers Exploit Veeam and OpenEMR Flaws in Active Cyberattacks
- **Source:** The Hacker News — https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `vulnerability`
- **Slug:** `veeam-openemr-vulnerabilities-exploited`
- **Must-know:** no
- **Summary:** The Canadian Centre for Cyber Security warned that flaws among a set of 10 vulnerabilities affecting Veeam and OpenEMR are under active exploitation, including CVE-2026-58072 (CVSS 9.0) allowing arbitrary file write on Veeam's Service Provider Console. Veeam patched it in version 9.3.0.35057 (August 2026).

### 4. Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months
- **Source:** The Hacker News — https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `spyware`, `malware`
- **Slug:** `ultramob-spyware-apple-app-store`
- **Must-know:** no
- **Summary:** Italian spyware vendor Robco SpA got a surveillance app called UltraMob into Apple's App Store disguised as "MySupport," where it went undetected for six months targeting iPhone users in Italy, per Italian digital rights group Osservatorio Nessuno.

### 5. CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation
- **Source:** The Hacker News — https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `cve`, `vulnerability`, `iam`, `azure`
- **Slug:** `cisa-pingidm-azure-api-management-flaws`
- **Must-know:** no
- **Summary:** CISA added three actively exploited flaws in Ping Identity PingIDM and Microsoft Azure API Management to its KEV catalog, including CVE-2026-80325 (CVSS 9.3). Federal agencies must patch by December 7, 2026.

## Skippable

- **How to train your robot, with Odyssey CEO Oliver Cameron** — The Verge AI. Podcast interview, no concrete launch, product, or security angle.
- **CTM360: Fake Google Play and App Store pages push casino scams** — BleepingComputer. Generic scam/phishing campaign with no novel technique; feed summary was too thin to add detail.
- **The State of Cybersecurity in the Age of AI** — The Hacker News. Sponsored/vendor content ("Featuring: ... companies shaping what comes next"), marketing disguised as news.
- **Quoting Lawrence Lessig** — Simon Willison. Opinion/quote post about AI and authorship, no technical or news value.
