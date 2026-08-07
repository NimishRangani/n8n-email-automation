# n8n AI Email Automation

Production n8n workflows powering outbound email automation for 2 active businesses. PostgreSQL-backed sender management with AI reply classification, warm-up sequencing, and auto-drafting.

## What it does

- **Cold outreach:** Postgres-based sender rotation, MX verification gate before every send, warm-up to 20/day
- **Reply classification:** Claude API categorises inbound replies — interested / not interested / auto-reply
- **Auto-draft:** Generates personalised follow-up drafts for interested replies, queued for human review
- **Newsletter system:** Biweekly keep-warm sequences with rotating templates
- **BCC logging:** All sends BCC to central inbox for audit trail

## Stack

- **Orchestration:** n8n (self-hosted on Oracle VPS)
- **Database:** PostgreSQL — sender management, lead tracking, reply state
- **Email delivery:** Spacemail SMTP + Gmail forward for reply reading
- **AI classification:** Claude API
- **Infrastructure:** Oracle Cloud VPS + Caddy reverse proxy

## Workflow files

| File | Purpose |
|---|---|
| `cold-outreach.json` | Main outreach sequencer with sender rotation |
| `reply-classifier.json` | Inbound reply AI triage |
| `newsletter-weekly.json` | Keep-warm newsletter sender |
| `mx-verify.json` | Pre-send domain MX verification |

## Architecture

```
Postgres (leads + senders)
    → n8n scheduler
    → MX verify gate
    → SMTP send (Spacemail)
    → Gmail forward (reply reading)
    → Claude API (classify reply)
    → Auto-draft queue (interested replies)
```

## Results

- 2 businesses running on this stack simultaneously
- Reply classification eliminates ~1hr/day manual triage
- Warm-up sequencing improved deliverability from spam folder to primary inbox