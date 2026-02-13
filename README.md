# n8n Lead Intake Pipeline

Production-grade lead processing automation built on self-hosted n8n. Handles the full lifecycle: ingestion, validation, deduplication, AI enrichment, intelligent routing, structured logging, and automated health monitoring.

Built to demonstrate how I approach automation: every flow has error handling, every failure is logged, every step is observable.

## What It Does

Two workflows running in tandem:

**AI Lead Intake Pipeline** receives leads via webhook, validates the payload, rejects duplicates (idempotent by email), enriches with OpenAI (intent classification, lead scoring 1-10, one-line summary), routes notifications (hot leads to Telegram, cold leads to email), persists to Google Sheets, and returns a structured API response. Every step logs to a separate sheet. Failures trigger immediate Telegram alerts with execution IDs for debugging.

**Pipeline Health Monitor** runs on a 30-minute cron. Reads the log sheet, computes error rates for the last hour, classifies pipeline health (healthy / degraded / critical / no_activity), and alerts via Telegram when thresholds are breached. Only alerts during business hours to reduce noise. Every health check is persisted for trend analysis.

## Architecture

```text
AI Lead Intake Pipeline

  POST /webhook/lead-intake
         |
    Validate & Normalize
         |
    Dedup Check (Google Sheets)
        / \
   New?    Duplicate --> 200 {"status": "duplicate"}
    |
  OpenAI: Score & Classify (3x retry, 2s backoff)
    |
  Merge Enrichment
    |
  Route by Score
   / \
 >=7   <7
  |     |
 TG    Email
  \   /
  Save to Leads Sheet
      |
  Log: Success
      |
  200 {"status": "ok", "score": N}

  [Any error] --> Format Error --> Log: Error --> TG Alert --> 500


Pipeline Health Monitor

  Cron (every 30min)
      |
  Fetch Logs (last hour)
      |
  Analyze: error rate, counts, health status
      |
  Alert needed?
   / \
 Yes   No
  |     |
 TG    (skip)
  \   /
  Log Health Check
```

## Design Decisions

**Idempotency by email normalization.** Leads are deduped by lowercase-trimmed email before any processing. Sending the same lead twice returns 200 with a skip message instead of creating duplicates. This matters when webhooks retry on timeout.

**Retry with backoff on AI calls.** The OpenAI node retries 3 times with 2-second intervals. AI APIs are the most likely point of failure in the pipeline. If all retries fail, the error branch catches it, logs full context, and alerts. The lead is not lost.

**Structured logging, not just error logging.** Every successful processing is logged too. This gives the health monitor a denominator for error rate calculation, and creates an audit trail for debugging "my lead didn't arrive" reports.

**Health monitor is business-hours aware.** No-activity alerts only fire between 06:00-22:00 UTC. A pipeline with zero leads at 3am is normal. A pipeline with zero leads at 2pm is a problem.

**Google Sheets as the datastore.** Deliberate choice for a portfolio project. Easy to inspect, share, and demo. In production, swap for PostgreSQL or a CRM API. The workflow logic stays the same.

## Tech Stack

- **Orchestration:** n8n (self-hosted on Docker)
- **AI:** OpenAI API (GPT-4o-mini)
- **Storage:** Google Sheets API (service account)
- **Alerting:** Telegram Bot API
- **Notifications:** SMTP (cold leads)
- **Infrastructure:** Docker Compose

## Repository Structure

```
docker-compose.yml            # One-command deployment
.env.example                  # All configuration variables
lead-intake-pipeline.json     # Main workflow (import into n8n)
pipeline-health-monitor.json  # Monitoring workflow (import into n8n)
credentials/README.md         # Credential placement instructions
```

## Quick Start

```bash
# 1. Configure
cp .env.example .env
# Edit .env with your API keys and IDs

# 2. Add Google service account
cp /path/to/credentials.json credentials/credentials.json

# 3. Start
docker compose up -d
# Open http://localhost:5678

# 4. Import workflows
# n8n UI: Workflows > Import from File > select both JSONs

# 5. Wire credentials in n8n UI
# Create credentials for: Google Sheets, OpenAI, Telegram, SMTP
# Assign to nodes and set spreadsheet/tab targets

# 6. Activate both workflows and test
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "source": "website",
    "message": "I want to integrate your API for 500 users"
  }'
```

Expected response:
```json
{"status": "ok", "email": "jane@example.com", "score": 8, "processed": true}
```

Test idempotency (send same request again):
```json
{"status": "duplicate", "email": "jane@example.com", "message": "Lead jane@example.com already exists. Skipped."}
```

## Google Sheet Schema

One spreadsheet with three tabs:

| Tab | Columns |
|-----|---------|
| Leads | name, email, phone, source, intent, score, ai_summary, status, received_at, enriched_at |
| Logs | timestamp, workflow, step, status, email, score, error |
| HealthChecks | timestamp, health, total_processed, success_count, error_count, error_rate, alerted |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token |
| `TELEGRAM_CHAT_ID` | Chat ID for alerts |
| `GOOGLE_CREDENTIALS_PATH` | Path inside container to service account JSON |
| `GOOGLE_SPREADSHEET_ID` | Target Google Sheet ID |
| `WEBHOOK_URL` | n8n's external webhook URL |
| `SMTP_FROM` | Sender email for cold lead notifications |
| `NOTIFY_EMAIL` | Recipient for cold lead notifications |

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `The workflow has issues` | Missing credentials or unresolved sheet IDs | Assign credentials to all nodes in n8n UI |
| `webhook not registered` | Workflow not activated | Toggle workflow active in n8n |
| No Telegram alerts | Missing TELEGRAM_CHAT_ID | Send /start to bot, get chat ID from getUpdates API |
| Google Sheets 403 | Sheet not shared with service account | Share sheet with service account email as Editor |

Runtime logs: `docker compose logs -f n8n`

## Security

- `.env` and `credentials/*.json` are gitignored
- Rotate secrets before sharing screenshots or demos
- Webhook endpoint has no auth by default; add API key validation for production use

## License

MIT
