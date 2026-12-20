---
layout: post
title: "Telegram Account Restrictions Reference: Error Codes, Causes, and Recovery Steps"
date: 2026-12-20 14:41:42 +0000
description: "Reference table of Telegram account restrictions: spam block, frozen accounts, FLOOD_WAIT, revoked sessions, AUTH_KEY_DUPLICATED, with causes and recovery steps."
permalink: /articles/telegram-account-restrictions-reference-en/
tags: ["telegram", "reference", "accounts", "troubleshooting"]
---

A lookup page for operators running Telegram accounts through MTProto clients such as Telethon, Pyrogram or a web panel. Find the error string or symptom, confirm the likely cause, follow the recovery step, and use the severity tier to decide whether the account needs a pause or retirement.

## Master reference table

| Restriction / error | Likely cause | Recovery step |
|---|---|---|
| **Spam block** (`PEER_FLOOD`, @SpamBot reports limits) | Too many unsolicited messages or invites, user reports, aggressive start on a fresh account | Stop outbound actions. Check @SpamBot. Wait out a temporary limit plus 2–3 days. Submit an appeal only once. |
| **Frozen account** (`FROZEN_METHOD_INVALID`, `FROZEN_PARTICIPANT_MISSING`) | Telegram flagged the account for ToS violations, and most write methods are now blocked | Open @SpamBot and follow the appeal flow. Remove the account from every automated task. Treat it as read-only until it's unfrozen. |
| **FLOOD_WAIT_X** | Request rate on a specific method exceeded | Sleep exactly X seconds plus a buffer. Lower concurrency and per-method rate. |
| **SLOWMODE_WAIT_X** | The group has slow mode enabled | Respect X for that chat only. It doesn't affect the account. |
| **Session revoked** (`AUTH_KEY_UNREGISTERED`, `SESSION_REVOKED`) | Session terminated from another device, password reset, or Telegram invalidated it | Log in again with an SMS or app code. If 2FA is set, have the password ready. |
| **AUTH_KEY_DUPLICATED** | The same auth key was used at the same time from two connections, usually two IPs | Discard the session file and log in again. Never run one session in two places. |
| `SESSION_PASSWORD_NEEDED` | 2FA is enabled and the login is not complete | Provide the cloud password. |
| `USER_DEACTIVATED` / `USER_DEACTIVATED_BAN` | The account was deleted or banned | No recovery through the API. Retire the account. |
| `PHONE_NUMBER_BANNED` | The number is banned at registration or login | Retire the number. |
| `USER_BANNED_IN_CHANNEL` | The account can't write in public groups (a spam-block side effect) | Same as spam block. |

## Severity tiers

Sort by severity before reacting, since a two-minute flood wait and a frozen account call for very different responses.

| Tier | Codes | Meaning | Action horizon |
|---|---|---|---|
| 0, transient | `FLOOD_WAIT_X` (under 5 min), `SLOWMODE_WAIT_X` | Normal rate control | Seconds to minutes |
| 1, warning | Long `FLOOD_WAIT`, waves of `USER_NOT_MUTUAL_CONTACT` | The account is being throttled | Pause 12–24 h |
| 2, restricted | `PEER_FLOOD`, `USER_BANNED_IN_CHANNEL`, @SpamBot limit | Spam block is active | Days to weeks |
| 3, frozen | `FROZEN_*` errors | Most write methods are blocked | Appeal, then wait |
| 4, terminal | `USER_DEACTIVATED_BAN`, `PHONE_NUMBER_BANNED` | The account is gone | Retire |

## Deep dives

### Spam block vs. frozen account

A spam-blocked account can still log in, read, react, and message its mutual contacts. It can't start conversations with strangers or invite people. A frozen account is more restricted: write methods return `FROZEN_METHOD_INVALID`. In some clients a frozen account also displays oddly, for example with its username missing from profile lookups. If an account suddenly "has no @username", check for a freeze before you suspect a parser bug.

**Recovery order:**

1. Remove the account from every scheduled task, including warmup.
2. Message `/start` to @SpamBot and record the exact status text and any end date.
3. For a dated limit, set a reminder for the date plus 72 hours. Don't test outbound actions before then.
4. For an indefinite limit or a freeze, submit one appeal. Repeated appeals don't speed anything up.
5. After the limit lifts, re-enter at roughly 30–50% of the previous daily volume.

### FLOOD_WAIT done right

FLOOD_WAIT applies to a method on a specific account. A wait on `contacts.ResolveUsername` doesn't block `messages.SendMessage`. Handle it in code:

- Parse X from the error and sleep `X + random(5–30)` seconds.
- Never retry blindly in a tight loop. Repeated violations escalate X sharply.
- Log X for each method. A steady rise means your scheduler is too dense.

### AUTH_KEY_DUPLICATED, the infrastructure error

This code almost always points at your own setup. Typical causes:

- The same `.session` file was copied to two servers or workers.
- A crashed worker reconnected while the old connection was still alive.
- Proxy rotation changed the IP in the middle of a live connection, and both sockets stayed open.

**Fix:** one session, one process, one stable proxy. After this error the key is dead, so log in again to get a fresh session. Then find the duplicate process before you reconnect. Otherwise the new key will die the same way.

### Session revoked

`AUTH_KEY_UNREGISTERED` after weeks of stable work usually means someone ended the session from the phone ("Terminate all other sessions"), the 2FA password was reset, or the account was recovered by its original owner. That last case is common with purchased accounts. If revocations repeat on the same account, assume someone else has access to it.

## Proxy hygiene that prevents half of this table

Several restrictions trace back to network setup more than behaviour:

| Practice | Prevents |
|---|---|
| One dedicated proxy per account, never shared | Cross-account linking, chained spam blocks |
| Sticky IP for the whole session lifetime | `AUTH_KEY_DUPLICATED`, revoked sessions |
| Proxy geography matching the phone number's country | Login challenges, early restrictions |
| Pre-flight check that the proxy reaches Telegram data centres | Accounts falsely marked "dead" |
| Replacing a proxy without restarting the session on it | Nothing. Always reconnect cleanly. |

The [TeleTraff Proxy Center](https://teletraff.com/en/modules/proxy-center) binds each account to its own proxy, checks that the proxy can reach Telegram before use, and keeps the binding stable, so `AUTH_KEY_DUPLICATED` and proxy-induced restrictions don't spread across the pool. Reference volume limits are on the [Telegram limits page](https://teletraff.com/en/telegram-limits).

## Triage checklist

- [ ] Read the exact error string from the logs. A UI label like "account error" isn't enough.
- [ ] Map it to a severity tier (0–4).
- [ ] Tier 2 or higher: pull the account from all tasks before you investigate.
- [ ] Check @SpamBot and record the date and status.
- [ ] Session errors: confirm no second process uses the same session file.
- [ ] Multiple accounts restricted at once: check shared proxies or subnets first.
- [ ] Re-enter at reduced volume and watch for tier-1 warnings for 7 days.

## FAQ

**Does FLOOD_WAIT lead to a ban?**
Not by itself. Ignoring it and hammering the same method does lead to escalating waits and to scrutiny.

**Can a frozen account be recovered?**
Sometimes, through the @SpamBot appeal flow. Plan capacity as if it won't be.

**Should I delete the session after AUTH_KEY_DUPLICATED?**
Yes. That key is invalid. Log in again and fix the duplicate process.
