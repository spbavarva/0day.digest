# Digest — 2026-12-25 PM

- Window: last 14h
- Raw items considered: 12
- Relevant: 5
- Skippable: 7

## Select items to publish

> All items checked by default. **Uncheck** items you don't want, then merge.

- [x] **[CRITICAL]** Google Finds Year-Old Anacron Backdoor Affecting Debian, Ubuntu, Kali Linux — `2026-12-25-debian-anacron-backdoor.md`
- [x] **[HIGH]** Adminer Fixes Critical Pre-Auth RCE, Official Docker Image Still Vulnerable — `2026-12-25-adminer-pre-auth-rce-docker-image.md`
- [x] **[MEDIUM]** Three wolfSSL Client Certificate Bypasses Patched With No CVEs — `2026-12-25-wolfssl-client-certificate-bypasses.md`
- [x] **[MEDIUM]** Lazarus Deploys Rewritten BLINDINGCAN Backdoor — `2026-12-25-lazarus-rewritten-blindingcan-backdoor.md`
- [x] **[MEDIUM]** University Firewall Abused in WordPress Campaign Scanning 351,000+ Sites — `2026-12-25-university-firewall-wordpress-campaign.md`

## Relevant (details)

### 1. Google Finds Year-Old Anacron Backdoor
- **Source:** BleepingComputer — https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/
- **Section:** Cybersecurity — Primary
- **Severity:** critical
- **Tags:** `supply-chain`, `malware`, `privilege-escalation`
- **Slug:** `debian-anacron-backdoor`
- **Must-know:** yes
- **Summary:** Google researchers found a year-old backdoor in Debian's Anacron packages that could let a limited user escalate to root. The feed summary is truncated and gives no versions or exploitation status, so check the source before merging.

### 2. Adminer Critical Pre-Auth RCE
- **Source:** The Hacker News — https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
- **Section:** Cybersecurity — Primary
- **Severity:** high
- **Tags:** `rce`, `vulnerability`, `appsec`, `container-security`
- **Slug:** `adminer-pre-auth-rce-docker-image`
- **Must-know:** no
- **Summary:** Adminer 6.3.4 fixes a 9.8-rated unauthenticated RCE reachable from the login page. The official Docker image is affected as it ships.

### 3. Three wolfSSL Client Certificate Bypasses
- **Source:** The Hacker News — https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`, `iam`
- **Slug:** `wolfssl-client-certificate-bypasses`
- **Must-know:** no
- **Summary:** A researcher found three ways past client certificate authentication in wolfSSL. All are patched but have no CVEs, so scanners may miss them.

### 4. Lazarus Rewritten BLINDINGCAN
- **Source:** The Hacker News — https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `malware`, `apt`, `credential-theft`
- **Slug:** `lazarus-rewritten-blindingcan-backdoor`
- **Must-know:** no
- **Summary:** Lazarus is using a from-scratch rewrite of BLINDINGCAN with tools to decrypt Chrome and Edge passwords. It targeted a machine in Japan in November 2026.

### 5. WordPress Campaign via University Firewall
- **Source:** The Hacker News — https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html
- **Section:** Cybersecurity — Primary
- **Severity:** medium
- **Tags:** `vulnerability`, `appsec`, `wordpress`
- **Slug:** `university-firewall-wordpress-campaign`
- **Must-know:** no
- **Summary:** A threat actor used an Indonesian university's OPNsense firewall as infrastructure to target WordPress sites. Censys published the addresses, and the campaign scanned over 351,000 sites.

## Skippable

- **[Virtual Event] Know Your Attack Surface** — Dark Reading. Event promotion, not news.
- **Hackers Exploit Coinbase Deposit Processing Bug** — The Hacker News. Small corporate loss, patched, no customer impact and no technical detail.
- **Pelican brass band Christmas carols** — Simon Willison. Holiday demo, no security or launch news.
- **The Best, the Worst and the Ugliest in Cybersecurity, 2026 Edition** — SentinelOne Labs. Year-end retrospective.
- **In Other News: RSA Quantum Research, Polish Energy Firms Hacked, Unpatched Windows SMB Flaw** — SecurityWeek. Roundup with no detail on each item; the SMB flaw may merit a manual look.
- **Jensen Huang and the dark side of the founder myth** — The Verge AI. Opinion piece.
- **How I build and release Datasette plugins** — Simon Willison. Developer tutorial, no security or launch news.
