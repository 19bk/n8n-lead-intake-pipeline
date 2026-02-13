# n8n Lead Intake Pipeline

Portfolio-ready automation project that processes inbound leads with AI enrichment, idempotency, routing, and operational health monitoring.

## Overview

This project runs two n8n workflows:

- `AI Lead Intake Pipeline`: Receives leads by webhook, validates payload, deduplicates by email, enriches with OpenAI, routes notifications, stores records in Google Sheets, and returns an API response.
- `Pipeline Health Monitor`: Runs every 30 minutes, analyzes recent processing logs, computes health/error rate, and alerts on degradation.

## Key Features

- Webhook-based lead ingestion
- Email-based idempotency check (duplicate suppression)
- AI enrichment (intent, score, short summary)
- Routing by score (hot lead alert vs cold lead follow-up)
- Structured logging to Google Sheets
- Health checks with alerting thresholds
- Containerized local deployment via Docker Compose

## Architecture

```text
AI Lead Intake Pipeline
Webhook -> Validate -> Dedup -> OpenAI Enrich -> Route -> Persist -> Log -> Respond
                            |                 |
                            |                 +-> Hot: Telegram alert
                            |                 +-> Cold: Email notification
                            +-> Duplicate: early 200 response

Pipeline Health Monitor
Schedule(30m) -> Read Logs -> Analyze -> Alert if needed -> Persist health check
```

## Tech Stack

- n8n (self-hosted)
- Docker + Docker Compose
- OpenAI API
- Google Sheets API (service account)
- Telegram Bot API
- SMTP (for cold-lead notifications)

## Repository Structure

```text
docker-compose.yml
.env.example
lead-intake-pipeline.json
pipeline-health-monitor.json
credentials/README.md
```

## Quick Start

### 1. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with real values.

### 2. Add Google credentials file

```bash
cp /path/to/credentials.json credentials/credentials.json
```

### 3. Start n8n

```bash
docker compose up -d
```

Open: `http://localhost:5678`

### 4. Import workflows

Import both JSON files in n8n UI:

- `lead-intake-pipeline.json`
- `pipeline-health-monitor.json`

If your n8n UI does not show import options clearly, import via CLI:

```bash
docker cp lead-intake-pipeline.json n8n-lead-pipeline-n8n-1:/tmp/main.json
docker cp pipeline-health-monitor.json n8n-lead-pipeline-n8n-1:/tmp/health.json
docker exec n8n-lead-pipeline-n8n-1 n8n import:workflow --input=/tmp/main.json
docker exec n8n-lead-pipeline-n8n-1 n8n import:workflow --input=/tmp/health.json
```

### 5. Configure node credentials in n8n

Create and assign credentials for:

- Google Sheets
- OpenAI API
- Telegram
- SMTP

Then set Spreadsheet targets in Google Sheets nodes (Leads, Logs, HealthChecks tabs).

### 6. Activate workflows and test

```bash
curl -X POST http://localhost:5678/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "source": "website",
    "message": "I want to integrate your API for 500 users"
  }'
```

## Google Sheet Schema

Create one sheet with three tabs:

- `Leads`: `name | email | phone | source | intent | score | ai_summary | status | received_at | enriched_at`
- `Logs`: `timestamp | workflow | step | status | email | score | error`
- `HealthChecks`: `timestamp | health | total_processed | success_count | error_count | error_rate | alerted`

## Environment Variables

See `.env.example` for the complete list. Core values:

- `WEBHOOK_URL`
- `TELEGRAM_CHAT_ID`
- `GOOGLE_SPREADSHEET_ID`
- `SMTP_FROM`
- `NOTIFY_EMAIL`

## Troubleshooting

- `The workflow has issues and cannot be executed`:
  Missing credentials and/or unresolved Google Sheets document IDs.
- `webhook not registered`:
  Workflow is not active yet, or webhook path differs from request.
- Check runtime logs:

```bash
docker compose logs -f n8n
```

## Security Notes

- Never commit `.env`
- Never commit `credentials/*.json`
- Rotate secrets before sharing demos/screenshots

## License

MIT
