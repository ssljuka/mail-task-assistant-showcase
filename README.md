# Mail Task Assistant (showcase)

A personal assistant that turns email into a tracked task list:
**Gmail → Google Sheet → Gemini → Telegram**, running entirely on free tiers.

> This repository is a **showcase** (description and architecture only). The source code is private and available on request.

![Architecture](docs/architecture.svg)

## What it does

- Reads mail from senders I choose and extracts tasks with the Gemini API, both explicit ("do X by Friday") and implicit.
- Proposes each task in Telegram with **Accept / Reject** buttons; status and deadlines live in a Google Sheet.
- Sends a morning summary and deadline reminders (one per task per day).
- Accepts free text or a screenshot sent to the bot and turns it into proposed tasks.
- Notices when I reply "done" or "working on it" in a mail thread and **proposes** a status change. It never applies it silently.
- Warns me if no mail arrived for a configurable number of hours (broken mail forwarding).
- Chat commands: lists by status, task details, search across tasks and mail.

## Stack

Google Apps Script · Google Sheets · Gmail · Gemini API · Telegram Bot API · Cloudflare Worker · GitHub Actions

The Worker exists because Telegram does not follow the `302` redirect an Apps Script web app returns, so a small relay answers `200` immediately and forwards the update.

## Engineering and QA decisions

| Concern | Approach |
|---|---|
| Prompt injection | Email text is fenced as data in the prompt; model output is parsed and validated field by field and never executed |
| Authorization | Only one Telegram chat ID is accepted; webhook protected by a secret header and a secret parameter |
| Secrets | Kept in Script Properties and Cloudflare secrets, never in code or logs |
| Idempotency | Gmail message ID, Telegram `update_id` de-duplication, once-a-day reminder stamp |
| Failure handling | Temporary API errors (429/5xx) stop the run without consuming retries; each stage reports failures to Telegram |
| Human in the loop | Status is changed only after a button confirmation |
| Testing | About 470 automated checks on pure logic (equivalence partitioning, boundary values), run in Node and in CI on every push |

## Status

Built for my own daily use and then generalized into a reusable template with a setup wizard and step-by-step guides (Serbian and English). The wizard and install scripts have not yet been run on a completely clean account. UI strings are currently in Serbian.

## Contact

Interested in the code or a walkthrough? Message me on LinkedIn: https://www.linkedin.com/in/ssljuka/
