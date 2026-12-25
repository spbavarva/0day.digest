# Digest — 2026-12-25 PM

- Window: last 14h
- Raw items considered: 10
- Relevant: 5
- Skippable: 5

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Google Finds Backdoor in Debian's anacron Package, Also Shipped by Ubuntu — `2026-12-25-google-finds-backdoor-in-debian-anacron-package.md`
- [x] **[HIGH]** Leaked Adoptium Key Used to Sign Altered Temurin 17 Marketplace Listing — `2026-12-25-leaked-adoptium-key-signs-altered-temurin-17-listing.md`
- [x] **[HIGH]** iOS Certificate Flaw Let Nearby Attackers Push AirDrop Files That Opened Without a Tap — `2026-12-25-ios-certificate-flaw-airdrop-files-open-without-tap.md`
- [x] **[HIGH]** Three wolfSSL Client Certificate Authentication Bypasses Patched Without CVEs — `2026-12-25-wolfssl-client-certificate-bypasses-patched-without-cves.md`
- [x] **[MEDIUM]** Lazarus Deploys Rewritten BLINDINGCAN Backdoor With Browser Password Decryption Tools — `2026-12-25-lazarus-rewritten-blindingcan-backdoor.md`

## Relevant (details)

### 1. Google Finds Backdoor in Debian's anacron Package, Also Shipped by Ubuntu
- **Source:** The Hacker News — https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `malware`, `privilege-escalation`
- **Slug:** `google-finds-backdoor-in-debian-anacron-package`
- **Must-know:** yes
- **Summary:** Google researcher Charlie Schaezlein reported a backdoor in Debian's anacron that can run a small, preselected payload as root. The change dates to December 2025 and affects versions 2.3-46 through 2.3-53.

### 2. Leaked Adoptium Key Used to Sign Altered Temurin 17 Marketplace Listing
- **Source:** The Hacker News — https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `supply-chain`, `java`
- **Slug:** `leaked-adoptium-key-signs-altered-temurin-17-listing`
- **Must-know:** no
- **Summary:** An Eclipse Adoptium bot account pointed the marketplace download link for a Linux build of Temurin 17 at an outside host for just over four minutes. Researchers found the altered listing carried fresh signatures that verify against the project's marketplace signing key.

### 3. iOS Certificate Flaw Let Nearby Attackers Push AirDrop Files That Opened Without a Tap
- **Source:** The Hacker News — https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `cve`, `apple`
- **Slug:** `ios-certificate-flaw-airdrop-files-open-without-tap`
- **Must-know:** no
- **Summary:** Security firm Calif reported that an iOS certificate flaw (CVE-2026-114015) let a nearby attacker pose as the phone owner over AirDrop and push a file that opened without a tap. Apple fixed it in iOS 27.3.1, though its advisory described only a traffic interception risk.

### 4. Three wolfSSL Client Certificate Authentication Bypasses Patched Without CVEs
- **Source:** The Hacker News — https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `vulnerability`, `appsec`
- **Slug:** `wolfssl-client-certificate-bypasses-patched-without-cves`
- **Must-know:** no
- **Summary:** Researcher Abhinav Agarwal disclosed three ways to get past client certificate authentication in the wolfSSL TLS library. All are patched, but there are no CVEs to track them.

### 5. Lazarus Deploys Rewritten BLINDINGCAN Backdoor With Browser Password Decryption Tools
- **Source:** The Hacker News — https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `north-korea`
- **Slug:** `lazarus-rewritten-blindingcan-backdoor`
- **Must-know:** no
- **Summary:** Researchers identified a rewritten generation of the BLINDINGCAN backdoor, used by North Korea-linked Lazarus Group against a machine in Japan in November 2026. It was deployed with tools to decrypt Chrome and Edge passwords.

## Skippable

- **[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats** — Dark Reading. Event promotion, not news (feed date is 2027-02-09).
- **The Best, the Worst and the Ugliest in Cybersecurity | 2026 Edition** — SentinelOne Labs. Year-in-review retrospective with no new news.
- **In Other News: RSA Quantum Research, Polish Energy Firms Hacked, Unpatched Windows SMB Flaw** — SecurityWeek. Roundup with no technical detail in the feed; the unpatched Windows SMB flaw is worth a manual look.
- **Jensen Huang and the dark side of the founder myth** — The Verge AI. Opinion piece with no security or launch news.
- **How I build and release Datasette plugins (Datasette Advent Day 25)** — Simon Willison. Developer tutorial with no security or AI launch angle.
