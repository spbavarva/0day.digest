# Raw feed pull — 2026-12-13 06:43 UTC

- Window: last 14h
- Feeds: 26 (26 ok, 0 empty, 0 error)
- Items kept after dedup: 2 (seen-skipped: 7, near-dup-skipped: 0)

## Feed health

- [OK] The Hacker News (0 items)
- [OK] BleepingComputer (1 items)
- [OK] Krebs on Security (0 items)
- [OK] Dark Reading (0 items)
- [OK] The Record (Recorded Future) (0 items)
- [OK] SecurityWeek (0 items)
- [OK] SentinelOne Labs (0 items)
- [OK] Cisco Talos (0 items)
- [OK] Unit 42 (Palo Alto) (0 items)
- [OK] Flashpoint (0 items)
- [OK] PortSwigger Research (1 items)
- [OK] Trail of Bits (0 items)
- [OK] Google Project Zero (0 items)
- [OK] Securelist (Kaspersky GReAT) (0 items)
- [OK] OpenAI Blog (0 items)
- [OK] Google DeepMind (0 items)
- [OK] Google AI Blog (0 items)
- [OK] Hugging Face Blog (0 items)
- [OK] TechCrunch AI (3 items)
- [OK] Simon Willison (2 items)
- [OK] Lilian Weng (OpenAI) (0 items)
- [OK] The Verge AI (2 items)
- [OK] AWS Security Blog (0 items)
- [OK] AWS News Blog (0 items)
- [OK] Google Cloud Security (0 items)
- [OK] CISA Alerts (0 items)

## Items

### 1. Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12)
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/
- Published: 2026-12-12T23:54:53+00:00
- Summary: Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12)
This video introduces the brand new datasette-auth-atproto plugin for Datasette, which adds the ability to "Sign in with Bluesky", or any other AT Protocol identity, to your Datasette instance.
Unlike datasette-auth-github, this plugin does not require you to first configure an OAuth provider with a third party service. Install the plugin and it will start working straight away.
Here's full documentation on Datasette's approach to authentication and permissions.
 


    Tags: youtube, datasette, b

### 2. datasette-auth-atproto 0.1
- Section: AI — News & Analysis
- Source: Simon Willison
- URL: https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/
- Published: 2026-12-12T23:35:39+00:00
- Summary: Release: datasette-auth-atproto 0.1
        A new authentication plugin for Datasette, and the subject of today's advent video. It lets you sign in to any Datasette instance using a Bluesky account or other compatible AT Protocol identifier.
The experience feels a lot like OpenAI, even to the point of using a URL-like identifier (my Bluesky/AT Protocol handle is simonwillison.net) as the identity to kick off the sign in process.
My favorite thing about sign in with Bluesky/AT Protocol though is that there's no setup required. If you want to do OAuth with a provider like GitHub or Google you ha
