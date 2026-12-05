# n8n X Reply Drafter

An [n8n](https://n8n.io) workflow that watches a curated list of X accounts twice a day, scores recent posts for reply opportunities with a small, cheap Claude model, drafts replies with a larger one, and emails a digest. It **only drafts**: nothing is ever posted automatically.

Built with n8n, Apify and Claude (Anthropic API) by Chance Dite.

**Status:** built and currently switched off. There is no run history for it, so treat it as a template: test it with a small account list first.

## What it does

1. **Schedule:** runs twice a day.
2. **Account list:** reads a Google Sheet of accounts to watch (handle, tier, active flag).
3. **Scrape:** an [Apify](https://apify.com) Twitter profile scraper pulls posts from the last 13 hours for the active handles.
4. **Filter (code node):** drops retweets, replies, promotional posts, political and crisis-related posts, posts older than 13 hours, accounts outside the allowed tiers, and posts already logged in the Reply Queue sheet (dedup by post URL).
5. **Score (Claude Haiku):** returns strict JSON with a relevance score built from weighted signals, a reply type (Compression, Reframe, Mechanism or None), an anchor topic and a "positioning risk" flag.
6. **Threshold (code node):** robustly parses the JSON, drops `None` results, and requires score >= 6 (>= 8 for risk-flagged accounts). The draft prompt then limits risk-flagged accounts to the Mechanism reply type.
7. **Draft (Claude Sonnet):** writes one reply in the chosen style under a character limit.
8. **Log and digest:** appends each draft to a Reply Queue sheet and sends one HTML digest email. If nothing qualifies, nothing is sent.

## Flow

```mermaid
flowchart TD
    A[Schedule: twice daily] --> B[Read account list<br/>Google Sheets]
    A --> C[Read reply queue<br/>Google Sheets]
    B --> D[Build scraper input]
    C --> D
    D --> E[Apify Twitter scraper]
    E --> F[Filter posts<br/>recency, spam, topics, tier, dedup]
    F --> G[Claude Haiku<br/>score + reply type, JSON]
    G --> H{Score above threshold?}
    H -- yes --> I[Claude Sonnet<br/>draft reply]
    H -- no --> X[dropped]
    I --> J[Log to Reply Queue<br/>Google Sheets]
    I --> K[Aggregate]
    K --> L[Build HTML digest]
    L --> M{Any posts?}
    M -- yes --> N[Email digest]
    M -- no --> O[No-op]
```

## Models and services

| Step | Service |
|---|---|
| Scoring | `claude-haiku-4-5-20251001` (temperature 0.1, 250 max tokens) |
| Drafting | `claude-sonnet-4-6` (temperature 0.7, 150 max tokens) |
| Scraping | Apify actor `apidojo/twitter-profile-scraper` |

The cheap-model-first pattern keeps cost low: every post gets a fast score, and only the few that pass the threshold get a more expensive draft.

## Import and set up

1. Import `workflows/x-reply-drafter.json` through **Workflows > Import from file**.
2. Create credentials for Anthropic, Google Sheets OAuth2 and Gmail OAuth2, and connect your Apify account to the Apify node.
3. Make a Google Sheet with two tabs:
   - `Account List`: columns `Handle`, `Tier` (the filter allows `Gold` and `Tier1`), `Active` (`TRUE`/`FALSE`).
   - `Reply Queue`: columns `Run Date`, `Run Time`, `Handle`, `Tier`, `Post URL`, `Post Text`, `Score`, `Anchor`, `Reply Type`, `Primary Signal`, `Positioning Risk`, `Draft Reply`, `Status`, `Char Count`.
4. Replace `YOUR_GOOGLE_SHEET_ID` with your Sheet ID in the three Sheets nodes and `YOUR_EMAIL` with your address.
5. Fill in the prompt placeholders (`<<AUTHOR_HANDLE>>`, `<<ANCHOR_1>>` and so on) with your own voice and topics.
6. Run it manually once and read the digest before enabling the schedule.

## Notes

- Replies are drafts for a human to review and post. The workflow has no posting step.
- Check the terms of any scraping service and of X before running this against real accounts.

## Author

Chance Dite, [chancedite.com](https://chancedite.com), [@chancedite](https://x.com/chancedite)

## License

All rights reserved. No license is granted to copy, modify or redistribute this code without permission. Viewing is welcome.
