# ⚡ Quick Setup — AI Support Triage Agent

## Step 1 · Import
1. Open n8n → **Workflows** → **Import from File**
2. Select `support_triage_agent.json`

## Step 2 · Add Credentials (Settings → Credentials)

| Node | Credential Type | Replace ID |
|------|----------------|------------|
| AI: Triage & Classify | OpenAI API Key | `REPLACE_WITH_OPENAI_CREDENTIAL_ID` |
| Slack: Escalation Alert | Slack OAuth2 | `REPLACE_WITH_SLACK_CREDENTIAL_ID` |
| Email: Send Triage Summary | SMTP | `REPLACE_WITH_SMTP_CREDENTIAL_ID` |
| Airtable: Log Ticket | Airtable Token | `REPLACE_WITH_AIRTABLE_CREDENTIAL_ID` |

## Step 3 · Update Node Settings

### Slack Node
- Open **Slack: Escalation Alert**
- Replace `REPLACE_WITH_CHANNEL_ID` with your Slack channel ID
  - Right-click channel in Slack → **Copy link** → ID is the last part (e.g. `C01234ABCD`)

### Email Node
- Open **Email: Send Triage Summary**
- Change `support-bot@yourdomain.com` → your sender address
- Change `support-team@yourdomain.com` → your team's inbox

### Airtable Node
- Open **Airtable: Log Ticket**
- Replace `REPLACE_WITH_AIRTABLE_BASE_ID` (found in your Airtable API docs URL)
- Replace `REPLACE_WITH_AIRTABLE_TABLE_ID` (same URL, after the base ID)

## Step 4 · Create Airtable Table ("Tickets")

| Field Name | Airtable Type |
|------------|--------------|
| ticket_id | Single line text |
| customer_id | Single line text |
| message | Long text |
| channel | Single select |
| product | Single line text |
| category | Single select |
| sentiment | Single select |
| priority_score | Number |
| summary | Long text |
| suggested_action | Long text |
| escalate | Checkbox |
| keywords | Single line text |
| routing_destination | Single line text |
| urgency | Single select |
| processed_at | Date (with time) |

## Step 5 · Activate & Test

1. Click **Activate** toggle (top right in n8n)
2. Copy your Webhook URL from the **Webhook: Receive Support Request** node
3. Send a test:

```bash
curl -X POST https://YOUR_N8N_URL/webhook/support-triage \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "CUST-9999",
    "message": "URGENT! Cannot log in. Critical presentation in 30 mins. Reset password 5 times. Nothing works!",
    "channel": "webhook",
    "priority": "urgent",
    "product": "platform"
  }'
```

**Expected:** Slack alert fires + 200 JSON response with `escalate: true`
