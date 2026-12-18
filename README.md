# n8n Lead Scoring + Instant Reply

Small businesses lose leads by replying hours later. This n8n workflow replies in under a minute:

1. **Webhook** captures the form submission
2. **Scoring node** rates it HOT / WARM / COLD (valid email, company, budget, message length)
3. **Google Sheets** logs every lead
4. **Gmail** sends an instant reply to the lead
5. **Telegram** pings the team for HOT leads

No paid APIs. Plug in your own Sheets / Gmail / Telegram credentials.

## Import
n8n → Workflows → Import from File → `lead-instant-response.json`

## Demo (no credentials)
POST JSON to the Webhook test URL:
```json
{"name":"Ada","email":"ada@example.com","company":"Acme","budget":2500,"message":"We need automation for our sales team"}
```

## Go live
Connect the Sheets, Gmail and Telegram nodes (disabled by default), set your sheet/chat IDs, then enable them.
