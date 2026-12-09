# Workflow templates

Five n8n workflows that use the AgentiSend node. Import a file with **Workflows → Import from file**, add your AgentiSend credential, and follow the sticky note in each workflow.

| File | What it does |
|---|---|
| 01-form-submission-confirmation-email.json | n8n form submission → confirmation email + contact |
| 02-stripe-payment-receipt-email.json | Stripe `charge.succeeded` → receipt email (idempotent on the charge id) |
| 03-ai-agent-email-reply-with-approval.json | Inbound email → AI Agent drafts a reply → a person approves in a form → reply sent |
| 04-log-bounces-complaints-google-sheets.json | Bounce or spam complaint → plain-language reason → Google Sheets row |
| 05-daily-email-delivery-report.json | Every morning → counts by status, bounce and complaint rates → email to you |

To test without delivering mail, send to `delivered@simulator.agentisend.com`.
