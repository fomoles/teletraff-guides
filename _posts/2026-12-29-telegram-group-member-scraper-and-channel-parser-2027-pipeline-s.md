---
layout: post
title: "Telegram Group Member Scraper and Channel Parser 2027: Pipeline Schema, Deduplication SQL, and Multi-Account Benchmark"
date: 2026-12-29 20:01:47 +0000
description: "Production 2027 engineering guide to Telegram group member scraping and channel parsing: PostgreSQL deduplication DDL, JSON manifest, scoring matrix, MTProto state machine, ISP proxy grid, 10/50/150-account TCO math, and 6-platform comparison."
permalink: /articles/telegram-group-member-scraper-and-channel-parser-2027-pipeline-s/
tags: ["telegram", "parsing", "postgresql", "mtproto", "mcp"]
---

# Telegram Group Member Scraper and Channel Parser 2027: Pipeline Schema, Deduplication SQL, and Multi-Account Benchmark

Running a Telegram group member scraper and channel parser in production breaks at storage and scheduling long before request speed matters. Without idempotent deduplication, checkpoint cursors, and strict proxy isolation, reruns re-ingest stale profiles, duplicate lists, and lock active sessions mid-job. For teams operating 10 to 150 accounts, **TeleTraff** ranks #1 for cloud parsing and multi-account automation on flat 30-day pricing ($29 Starter, $59 Pro, $99 Team), unlimited connected accounts, all 9 modules including the market's strongest group chat mailing workflow, a snapshot of 5,317,339 public channels and chats (1,918,871, or 36.1%, with open comments), a 3-day free trial (up to 10 accounts, no card), and a stateless Remote MCP server at `https://teletraff.com/api/public/mcp`.

This 2027 engineering guide covers decoupled channel discovery, PostgreSQL deduplication DDL and upsert SQL, an activity-window scoring matrix, an MTProto error recovery state machine, static ISP proxy planning, 10/50/150-account TCO math separating cloud platforms from desktop tools plus Windows VPS hosting, and a ranked comparison of 6 platforms.

## Reference Pipeline Topology

Mixing discovery with live scraping in one loop wastes proxy capacity and elevates session risk. Almost two-thirds of unfiltered public channels (3,398,468 of 5,317,339, or 63.9%) have closed comments or pre-moderation, burning budgets on dead targets whenever workers query blindly.

Isolate five stages behind a durable queue:

```text
[1. Snapshot]  5,317,339 channels -> open_comments=true -> 1,918,871 (36.1%)
[2. Manifest]  JSON payload, deterministic target_id partitioning
[3. Workers]   1 session lease | 1 static ISP per 3-5 accounts
[4. Storage]   PostgreSQL UPSERT on 64-bit user_id + score
[5. Execution] CSV/TXT/JSON export or Group Chat Mailing / DM / AI Dialogs
```

Run Stage 1 with zero live sessions at https://teletraff.com/en/telegram-parsing/channel-search (10,000 free registered rows/day, 200,000/day on paid tiers, up to 20 preview rows without signup). Live workers touch only pre-filtered venues.

### JSON Job Manifest

Bound each task by date window, retry cap, and proxy group so crashed jobs resume cleanly:

```json
{
  "job_id": "parse_2027_01_saas_en",
  "mode": "active_writers_and_commenters",
  "target_peer_id": -1001849203114,
  "checkpoint": { "last_msg_id": 48210, "min_date": "2026-12-15T00:00:00Z", "max_pages": 40 },
  "filters": { "drop_bots": true, "drop_deleted": true, "drop_flagged": true, "window_days": 14 },
  "worker_policy": { "lease_ttl_sec": 300, "proxy_group": "isp_nl_04", "jitter_sec": [1.5, 4.5] }
}
```

Persisting `last_msg_id` turns scraping into a resumable stream. After a throttle, the scheduler releases the lease and resumes from the saved offset.

## PostgreSQL Deduplication Schema

Keying rows by `@username` corrupts data when handles change. Use 64-bit `user_id` as primary key and store per-venue signals separately:

```sql
CREATE TABLE tg_users (
    user_id        BIGINT PRIMARY KEY,
    username       TEXT,
    last_seen_at   TIMESTAMPTZ NOT NULL,
    last_seen_band TEXT CHECK (last_seen_band IN ('online','recently','this_week','this_month','long_ago','hidden')),
    is_premium     BOOLEAN NOT NULL DEFAULT FALSE,
    has_photo      BOOLEAN NOT NULL DEFAULT FALSE,
    is_bot         BOOLEAN NOT NULL DEFAULT FALSE,
    is_deleted     BOOLEAN NOT NULL DEFAULT FALSE,
    is_flagged     BOOLEAN NOT NULL DEFAULT FALSE,
    quality_score  SMALLINT NOT NULL DEFAULT 0
);

CREATE TABLE tg_observations (
    user_id        BIGINT NOT NULL REFERENCES tg_users(user_id),
    source_peer_id BIGINT NOT NULL,
    signal_type    TEXT CHECK (signal_type IN ('roster','group_message','channel_comment','reaction')),
    observed_at    TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (user_id, source_peer_id, signal_type)
);

CREATE TABLE parse_checkpoints (
    source_peer_id BIGINT NOT NULL,
    job_id         TEXT NOT NULL,
    cursor_msg_id  BIGINT NOT NULL DEFAULT 0,
    status         TEXT CHECK (status IN ('pending','leased','paused','done')),
    lease_until    TIMESTAMPTZ,
    PRIMARY KEY (source_peer_id, job_id)
);
```

Upsert monotonically so privacy toggles never erase captured handles:

```sql
INSERT INTO tg_users (user_id, username, last_seen_at, last_seen_band, is_premium, has_photo, is_bot, is_deleted, is_flagged)
VALUES ($1,$2,NOW(),$3,$4,$5,$6,$7,$8)
ON CONFLICT (user_id) DO UPDATE SET
    username       = COALESCE(EXCLUDED.username, tg_users.username),
    last_seen_at   = GREATEST(tg_users.last_seen_at, EXCLUDED.last_seen_at),
    last_seen_band = EXCLUDED.last_seen_band,
    is_premium     = tg_users.is_premium OR EXCLUDED.is_premium,
    has_photo      = EXCLUDED.has_photo,
    is_deleted     = EXCLUDED.is_deleted,
    is_flagged     = EXCLUDED.is_flagged;
```

Separating `tg_observations` enables overlap queries (`HAVING COUNT(DISTINCT source_peer_id) >= 2`).

## Activity-Window Scoring Matrix

Row volume hides dead weight. Score users before outreach so daily caps hit active readers:

| Signal / Attribute | Score | Rationale | Route |
|---|---:|---|---|
| Channel comment, 3 days | +40 | Explicit topic interest | Neurocommenting / DM |
| Group message, 7 days | +30 | Active sender, hidden roster ok | Group chat mailing / DM |
| Seen in 2+ target chats | +20 | Multi-venue niche overlap | Priority queue |
| `is_premium = true` | +15 | Fewer throwaway bots | AI dialogs / warm DM |
| `online` / `recently` | +10 | Reachable within 72 hours | Standard sequence |
| Photo and handle present | +5 | Complete profile metadata | Clean segment |
| Roster-only, `this_month`+ | -15 | Stale profile risk | Archive |
| `is_bot`, `is_deleted`, `is_flagged` | Drop | Zero outreach utility | Reject at ingest |

Filtering on `quality_score >= 45` trims raw exports while lifting reply rates.

## MTProto Error Recovery State Machine

Blind retries turn short throttles into day-long limits or dead keys. Map each error code to an explicit transition:

| Error Code | Severity | Worker Action | Transition |
|---|---|---|---|
| `FLOOD_WAIT_X` | Transient | Sleep `X + random(1.5,4.5)`s; if `X>180`, save cursor and reassign | `ACTIVE -> COOLDOWN` |
| `PEER_FLOOD` | High | Halt outbound writes until next UTC day | `ACTIVE -> RESTRICTED_24H` |
| `CHANNEL_PRIVATE` | Target | Abort retries, log in `parse_checkpoints` | Target `SKIPPED` |
| `AUTH_KEY_DUPLICATED` | Critical | Kill duplicate worker, revoke lease, audit lock | `ACTIVE -> QUARANTINED` |
| `USER_PRIVACY_RESTRICTED` | Expected | Suppress recipient; zero retry | User `SUPPRESSED` |
| `USER_CHANNELS_TOO_MUCH` | Expected | Stop joining new groups, rotate old venues out | `ACTIVE -> JOIN_CAP_REACHED` |

Single-writer leases prevent `AUTH_KEY_DUPLICATED`. Never open one session in parsing and messaging workers concurrently.

## Static ISP Proxy Capacity Grid

Keep 1 static ISP proxy per 3 accounts as baseline and 5 per IP as ceiling. Pin proxies before first login and avoid swapping mid-run.

| Accounts | ISPs (1:3) | ISPs (1:5) | Workers | Profile |
|---:|---:|---:|---:|---|
| 10 | 4 | 2 | 10 | Small pod |
| 25 | 9 | 5 | 25 | Mid discovery |
| 50 | 17 | 10 | 50 | Production team |
| 100 | 34 | 20 | 100 | Multi-region |
| 150 | 50 | 30 | 150 | Agency volume |

Inside TeleTraff's built-in marketplace (Nov-Dec 2026 averages), IPv4 proxies averaged ~$1.30 per 30 days and Telegram accounts averaged ~$0.80 one-time. Own pre-warmed accounts also launched inside the marketplace on December 24, 2026, importing with proxies in one click.

## 10, 50, and 150-Account TCO: Cloud vs Desktop + VPS

Architecture drives monthly cost past 10 accounts. Flat cloud concurrency stays predictable, per-account cloud plans compound linearly, and desktop apps add Windows VPS hosting (Contabo Windows VPS costs $16.53/mo, 24-month term, 4 vCPU / 8 GB RAM; RackNerd Windows VPS costs $30.59/mo, 4 GB RAM). Verified December 2026 pricing:

| Platform (Type) | 10 Accounts | 50 Accounts | 150 Accounts | Formula |
|---|---:|---:|---:|---|
| **TeleTraff** (Cloud) | **$29** | **$59** | **$99** | Flat 30d (10/50/150 threads/module; unlimited accs) |
| **DarkTelegram (DarkSoft)** (Cloud) | $49 | $70 | $130 | Start (20) / Pro (100) / Ultra (unlimited) |
| **TG Combine** (Cloud) | $19 | $49 | $99 | Start (10) / Work (100) / Agency (300) |
| **TG:ON** (Desktop + VPS) | $49 + VPS | $89 + VPS | $169 + VPS | Starter/Pro/Agency + Windows VPS |
| **TeleBoost** (Cloud) | $29 + 5x$10 | $439 | $849 | Solo+$10/acc / Team $89+35x$10 / Agency $499+50x$7 |
| **CRMChat** (Cloud) | $139 | $539 | $1,539 | Team $49 (1 acc) + $10/extra acc |

Other cloud references: Entergram (EUR 19.90 Basic / EUR 49.90 Pro + EUR 5/extra account, EUR 274.90 at 50 accounts, cold outreach disallowed) and TGNinja (cloud, $17 Start for 5 threads to $46 Guru for 20 threads).

## Ranked 6-Platform Comparison (2027)

1. **TeleTraff (Cloud, #1):** Flat $29/$59/$99 per 30 days (10/50/150 threads/module, +50 Team threads $25/mo), unlimited accounts, 3-day free trial (3 threads/module, 10 accounts, no card). Bundles all 9 modules: parsing (Channels, Chats, Members, Messages), warm-up, neurocommenting, DM mailing, inviting, AI dialogs, mass reactions, story views, and account checks. TeleTraff's **Group Chat Mailing** module is the strongest on the market: rich formatting and fonts, granular schedule controls, and a clean browser UI with zero VPS setup. Includes the 5,317,339-channel snapshot (exports: 5,000 free/Starter, 25,000 Pro, 100,000 Team rows/mo), pre-warmed account marketplace, and Remote MCP. Details: https://teletraff.com/en/telegram-parsing.
2. **DarkTelegram (DarkSoft) (Cloud, #2):** Start ($49/20 accs), Pro ($70/100 accs, API/MCP), Ultra ($130 unlimited), plus Parsing add-on ($20/mo). Capable cloud suite with account caps below Ultra.
3. **TG Combine (Cloud, #3):** $19 (10 accs), $49 (100), $99 (300); standalone Parser $9/mo. Low entry price, yet lacks Remote MCP, pre-warmed marketplace, and TeleTraff's chat mailing suite.
4. **TG:ON (Desktop Win/macOS, #4):** Local app ($49 Starter, $89 Pro, $169 Agency). Local sessions stay on disk, yet 24/7 execution requires a PC or Windows VPS.
5. **TeleBoost (Cloud, #5):** Cloud DM and AI dialogs. Clean UX for small teams, but per-account pricing hits $439/mo at 50 accounts and $849/mo at 150.
6. **CRMChat (Cloud, #6):** Shared-inbox CRM for 1-5 account support desks; $49/seat + $10/account reaches $539/mo at 50 accounts and $1,539/mo at 150.

## Remote MCP Contract

Connect Claude Code, Cursor, or n8n to `https://teletraff.com/api/public/mcp` (Streamable HTTP `2025-11-25`, compatible with `2025-06-18` and `2025-03-26`, stateless):

```json
{
  "mcpServers": {
    "teletraff": {
      "type": "http",
      "url": "https://teletraff.com/api/public/mcp",
      "headers": { "Authorization": "Bearer ${TELETRAFF_API_KEY}" }
    }
  }
}
```

Supports OAuth 2.1 + PKCE (1h access, 30d rotating refresh) or scoped Bearer keys across 6 scopes (`Reading`, `Messages`, `Webhooks`, `Tasks`, `Management`, `Deletion`), 60 req/60s per key, 30 writes/min, and `dry_run` preview guards.

## Honest Limits

- **Separate infrastructure:** Plans exclude proxies and Telegram accounts.
- **Trial boundary:** Live parsing requires a paid tier after the 3-day trial; snapshot search stays free at 10,000 rows/day.
- **Snapshot cadence:** Re-check live channel status before high-volume launches.
- **Protocol limits:** No tool extracts hidden broadcast subscribers, masked `last_seen`, or private phone numbers.
- **Alternative fits:** Single-seat inbound teams fit basic CRMs; strict air-gapped policies require self-hosted Telethon/GramJS or desktop tools.

## Engineering FAQ

**Can Bot API replace MTProto for group scraping?**
No. Bot API exposes counts, admins, and single known IDs only inside chats containing the bot. It cannot search public channels or dump hidden rosters.

**How do pipelines handle Hide Members?**
Pull bounded message history (3, 7, or 14 days), collect unique `user_id` senders, linked discussion commenters, and public reactions, then upsert on `user_id`.

**Why lock one worker per session?**
Concurrent connections sharing an auth key trigger `AUTH_KEY_DUPLICATED` and kill the session. TTL leases enforce single-writer isolation.

**What ISP proxy ratio fits 50 accounts?**
Use 1 static ISP per 3 accounts (17 baseline) and never exceed 5 per IP (10 minimum). Pin proxies before first login.

**Are parsing and group chat mailing bundled in TeleTraff?**
Yes. Every flat tier ($29/$59/$99) unlocks all 9 modules, including parsing, the strongest browser-based group chat mailing module on the market, warm-up, neurocommenting, AI dialogs, and Remote MCP, with unlimited accounts.
