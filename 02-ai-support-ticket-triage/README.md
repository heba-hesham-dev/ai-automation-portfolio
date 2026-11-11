# 2. AI Support Ticket Triage

A webhook API that receives customer support messages, classifies them with AI, saves them as tickets and alerts the support team when a message is urgent.

## The problem

An online store receives many "Contact us" messages every day: complaints, questions, refund requests and technical issues. Urgent messages get lost between normal ones.

## How it works

```
Webhook (POST JSON)
  → HTTP Request (Gemini REST API)
  → Code (JavaScript: parse AI reply, build ticket)
  → Google Sheets (log the ticket)
  → Respond to Webhook (return ticket ID as JSON)
  → IF priority = High
       true  → Gmail (alert to support team)
       false → nothing
```

1. **Webhook:** receives a `POST` request with JSON: `name`, `email`, `subject`, `message`.
2. **HTTP Request:** calls the **Gemini API directly** (`generateContent`) with a JSON body and `responseMimeType: application/json`. The API key is stored as an n8n credential, not in the workflow file. *Retry On Fail* is on (3 tries, 5 seconds apart) so a busy API does not lose a customer message.
3. **Code (JavaScript):** parses the AI reply with `JSON.parse` and builds a clean ticket with a unique `ticket_id` (`TCK-` + timestamp) and `created_at`.
4. **Google Sheets:** saves every ticket.
5. **Respond to Webhook:** returns a JSON response to the website right away, so the customer sees their ticket number.
6. **IF:** only tickets with `priority = High` go on to the Gmail alert (case-insensitive check).
7. **Gmail:** sends the team the ticket details and the AI suggested reply, marked *review before sending*.

## Example

Request:

```bash
curl -X POST "https://<your-n8n>/webhook/support-ticket" \
  -H "Content-Type: application/json" \
  -d '{"name":"Omar Ali","email":"omar@example.com","subject":"Order not delivered","message":"I paid 10 days ago and it has not arrived. I want my money back today!"}'
```

Response:

```json
{
  "status": "received",
  "ticket_id": "TCK-1762819723348",
  "message": "Thank you Omar Ali, we received your message and our team will reply soon."
}
```

AI classification saved in the sheet: `category: Refund`, `priority: High`, `sentiment: Angry`, plus a summary and a suggested reply.

## Key decisions

- **HTTP Request instead of the ready Gemini node:** shows how the API works (URL, method, auth, JSON body).
- **IF instead of an AI agent for alerts:** the rule is clear, so a fixed rule is cheaper, faster and 100% predictable.
- **Human in the loop:** the AI reply is only a suggestion. A person reviews it before anything is promised to the customer.
- **Respond before alerting:** the customer gets their ticket number without waiting for the team email.
- **Production idea:** add Header Auth to the webhook so only the real website can send tickets.

## Screenshots

<!-- Add your screenshots to the screenshots folder, then keep these lines -->
![Workflow](./screenshots/workflow.png)
![Tickets sheet](./screenshots/sheet.png)
![Alert email](./screenshots/alert-email.png)

## Files

- `AI Support Ticket Triage.json` – the n8n workflow (import it into n8n)
