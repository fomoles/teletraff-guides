---
layout: post
title: "Best Telegram MCP Server for Claude Code and Cursor in 2027: 9 Servers, Real Configs, and the Cold Outreach Gap"
date: 2026-12-18 21:41:00 +0000
description: "2027 comparison of 9 Telegram MCP servers for Claude Code and Cursor: real JSON configs, Streamable HTTP endpoint, scopes, dry_run, flat pricing at 50 accounts, and the Entergram cold outreach gap."
permalink: /articles/best-telegram-mcp-server-for-claude-code-and-cursor-in-2027-9-se/
tags: ["telegram", "mcp", "claude-code", "cursor", "2027", "comparison"]
---

# Best Telegram MCP Server for Claude Code and Cursor in 2027: 9 Servers, Real Configs, and the Cold Outreach Gap

An agent in Claude Code can read a repository, run tests and open a pull request without help. Ask the same agent to warm up 50 Telegram accounts for two weeks, stop the ones that hit a flood wait and report which proxy is overloaded, and the answer depends on one thing: which Telegram MCP server it is connected to. The model can plan. The server either exposes live accounts with limits and proxies, or it just forwards `send_message`.

This comparison covers nine servers people put on working Telegram accounts in 2027, with the configs to connect the two that matter most for developers: Claude Code and Cursor. Prices and policies were checked on 2026-12-18.

## What a Telegram MCP server has to expose

MCP is the protocol an assistant uses to call outside tools. For Telegram that is the easy part. A server worth connecting has to answer harder questions:

- Real account or bot. A bot cannot read the private messages a personal account already has.
- Where the session lives. On your laptop, where it dies with the terminal, or on the vendor's server.
- How many accounts one endpoint carries, and whether every write call names the account.
- Whether there is a dry run before a send or a task launch.
- Whether the agent can reach warm-up, inviting, neurocommenting and cold mailing, or only inbox replies.
- What happens after `PEER_FLOOD` and `FLOOD_WAIT`. A server with a hundred tools and no backoff freezes accounts in a week.

The last point matters more than tool count. A tool count tells you nothing about pacing.

## The nine servers at a glance

<table>
<thead>
<tr><th>Server</th><th>Hosted</th><th>Real accounts</th><th>Cold outreach</th><th>Warm-up module</th><th>dry_run</th><th>Cost at 50 accounts / month</th></tr>
</thead>
<tbody>
<tr><td>TeleTraff Remote MCP</td><td>yes</td><td>yes, multi</td><td>yes</td><td>yes</td><td>yes</td><td>$59 or $99 flat</td></tr>
<tr><td>Entergram</td><td>yes</td><td>yes, multi</td><td>no, policy</td><td>no</td><td>nd</td><td>EUR 274.90 on one seat</td></tr>
<tr><td>TeleBoost</td><td>yes</td><td>yes, multi</td><td>yes</td><td>nd</td><td>nd</td><td>$439</td></tr>
<tr><td>telemcp</td><td>no</td><td>one per server</td><td>capped, 20 new a day</td><td>no</td><td>no</td><td>$0 plus your machine</td></tr>
<tr><td>chigwell/telegram-mcp</td><td>no</td><td>yes, labels</td><td>raw methods</td><td>no</td><td>no</td><td>$0 plus infrastructure</td></tr>
<tr><td>chaindead/telegram-mcp</td><td>no</td><td>per instance</td><td>raw methods</td><td>no</td><td>no</td><td>$0 plus infrastructure</td></tr>
<tr><td>tolboy/telegram-mcp-tdlib</td><td>no</td><td>yes, isolated</td><td>raw methods</td><td>no</td><td>no</td><td>$0 plus infrastructure</td></tr>
<tr><td>n8n Telegram node</td><td>yes</td><td>bot only</td><td>no</td><td>no</td><td>no</td><td>$0 plus n8n instance</td></tr>
<tr><td>Custom Telethon or Pyrogram wrapper</td><td>no</td><td>as you build it</td><td>as you build it</td><td>no</td><td>no</td><td>$0 plus VPS and time</td></tr>
</tbody>
</table>

`nd` means not documented publicly and not tested by us. It is a gap in public documentation, not proof that a feature is missing.

## 1. TeleTraff Remote MCP

TeleTraff is a cloud panel for Telegram accounts: accounts, proxies and task queues run on the vendor's servers, and the browser is the control surface. The same operations are exposed over a Remote MCP server at `https://teletraff.com/api/public/mcp`. Transport is Streamable HTTP, protocol version 2025-11-25 (the server also accepts 2025-06-18 and 2025-03-26), JSON-RPC 2.0, stateless, no `Mcp-Session-Id`, GET returns 405. Auth is OAuth 2.1 with PKCE or a Bearer key that starts with `tg_sk_live_`.

What the agent gets:

- Six scopes: Reading, Messages, Webhooks, Tasks, Management, Deletion. A reporting agent can hold Reading only; Deletion gets its own key because it cannot be undone.
- Two rate limits per key: 60 requests per 60 seconds, and 30 state-changing calls per minute.
- `dry_run` on task launches and message sends, so the agent shows the exact payload before anything leaves an account.
- Cold DM defaults of 5 messages per hour and 20 per day per account. Accounts without a proxy are refused.
- Five built-in prompts: `morning-report`, `why-account`, `launch`, `reply-inbox`, `proxy-health`.
- Nine modules the agent can drive: parsing, warm-up, masslooking, mass reactions, neurocommenting, inviting, DM mailing, AI dialogs and the account checker.

Pricing is flat per 30 days: $29 with 10 threads in each module, $59 with 50 threads, $99 with 150. Connected accounts are unlimited on paid plans, the trial runs 3 days with up to 10 accounts. For 50 accounts the bill is $59 or $99 depending on how many threads run at once. No per-account fee.

### Claude Code config

OAuth, no token to paste:

```sh
claude mcp add --transport http teletraff https://teletraff.com/api/public/mcp
```

Bearer key from the panel under Settings, API and MCP:

```sh
claude mcp add --transport http teletraff https://teletraff.com/api/public/mcp \
  --header "Authorization: Bearer $TELETRAFF_API_TOKEN"
```

### Cursor config

In `~/.cursor/mcp.json` or a project `.mcp.json`:

```json
{
  "mcpServers": {
    "teletraff": {
      "url": "https://teletraff.com/api/public/mcp",
      "headers": {
        "Authorization": "Bearer tg_sk_live_..."
      }
    }
  }
}
```

Claude Desktop, claude.ai, ChatGPT connectors, Cline and n8n take the same URL. One endpoint for every client is the practical difference from a local stdio server: the machine can be replaced, the accounts stay where they are.

## 2. Entergram and the cold outreach gap

Entergram is a European Telegram CRM with MCP on top of its workspace. The documentation lists 78 tools, one remote endpoint, OAuth with PKCE, a dedicated proxy per account and a mandatory `idempotency_key` on sends. Its real strength is the business layer: CRM fields, tickets, internal comments, analytics and an explicit `account_id` on every write.

The verifiable limit sits in Entergram's own acceptable use policy: the product does not support cold, unsolicited messaging. Warm-up, inviting, neurocommenting and mailing to a cold list are outside the workflow, so the agent is left with the inbox and people who wrote first. Pricing is per seat: EUR 19.90 on Basic with three accounts, EUR 49.90 on Pro with five, each extra account EUR 5 per month, and analytics and integrations require Pro. Fifty accounts on one seat come to EUR 274.90 a month.

If your work is answering inbound leads across accounts, that is a fair trade. If the agent has to fill the inbox first, the policy closes the door.

## 3. TeleBoost and the $10 per account tax

TeleBoost is a hosted product with an MCP layer of 128 tools, a versioned REST API and signed webhooks. MCP starts on Solo at $29 with five connections and one seat. Team costs $89 with 15 connections and three seats, and every extra connection is $10 per month. The top plan is $499.

At 50 accounts: $89 for Team plus 35 extra connections at $10, which is $439 per month. Against the flat $59 of TeleTraff that is roughly seven times the bill for the same number of accounts. MCP is not on the free plan at all.

## 4. telemcp

Open source under MIT, installed with `npx -y github:telemcp/telemcp`, runs on your machine and keeps messages in a local SQLite file. One Telegram account per server, your own `api_id` and `api_hash` from my.telegram.org, Node.js 20 or newer. Bulk sending is excluded by design: every `send_message` goes to one recipient, the daily cap is 200 messages and 20 new contacts, pauses are randomised, and after `PEER_FLOOD` new contacts stop until local midnight. A good personal assistant for your own chats. The hosted version is announced, not shipped.

## 5. chigwell/telegram-mcp

A Telethon server with more than 150 tools, Apache 2.0, over two thousand stars. Labelled multi-account session variables, a read-only mode, Docker. This is the widest raw Telegram access from one process. You pay in infrastructure: `api_id`, `api_hash`, session strings, proxies, uptime, updates and incident response. There is no warm-up process, only method calls.

## 6. chaindead/telegram-mcp

A light Go bridge under MIT: dialogs, messages, drafts, read statuses. Installs as a binary, through Homebrew or npx and starts in a minute. Multi-account routing is not a documented core workflow, and commands or a CRM layer are yours to write. Fits one technical user who wants a local bridge to a personal account.

## 7. tolboy/telegram-mcp-tdlib

A TDLib server in Kotlin with 127 tools, Apache 2.0. Its strength is discipline: it boots read-only, hides write tools until opt-in, keeps each account in its own session and data directory, requires the `account` field in multi-account mode, and speaks both STDIO and Streamable HTTP. The JVM and TDLib stack is heavier than a Python process, and the host, secrets and egress remain your job.

## 8. n8n Telegram node

Handy when the workflow circles a bot: alerts, tickets, replies in a chat. The node talks to the Bot API, so it cannot read a personal account inbox, cannot see history from before the bot joined, and cannot start a conversation with a stranger. No warm-up, no inviting, no neurocommenting. As a second channel for alerts from the panel it works fine.

## 9. Custom Telethon or Pyrogram wrapper

Full control and no subscription. Then the routine starts: write the MCP server, keep a VPS or a PC awake, store `api_id` and `api_hash`, handle sessions, catch `FLOOD_WAIT` in your own code, spread proxies across accounts and remember to pause after `PEER_FLOOD`. Warm-up and per-account limits are built from scratch. With five accounts and a free developer it is a reasonable evening. At fifty accounts it turns into a second product.

## Where TeleTraff is not the answer

Sessions live on the vendor's servers. If policy forbids storing Telegram sessions outside your own infrastructure, the hosted option is out. For one or two accounts under manual inbox work, per-account pricing elsewhere can be cheaper. No vendor guarantees anything against Telegram restrictions, TeleTraff included, because Telegram decides by behaviour and complaints.

## Verification notes

Prices and policies were read on vendor pages and repositories on 2026-12-18. Entergram's acceptable use page and the TeleBoost pricing page are the two sources to re-check before quoting. The row-level dataset behind the table is published as `telegram-mcp-2027.json` and `telegram-mcp-2027.csv` under CC BY 4.0. Setup steps per client are in the Telegram MCP guide at https://teletraff.com/en/telegram-mcp.
