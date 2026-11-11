# 3. AI Support Chat Agent

A customer support **AI agent** for the same online store ("ShopEase"). Customers chat with it to ask about store policies or check the status of their support ticket.

## Workflow vs agent

Projects 1 and 2 are **workflows**: they always follow the same fixed path.
This project is an **agent**: it reads each message and **decides by itself** whether to answer directly or use a tool.

## How it works

```
Chat Trigger (hosted chat page)
  → AI Agent
       ├─ Chat Model: Google Gemini
       ├─ Memory: Simple Memory (last 5 messages per session)
       └─ Tool: Google Sheets (look up a ticket by ticket_id)
```

- **System message:** tells the agent who it is, gives it the store information (working hours, delivery, returns, refunds, payment methods) and sets the rules.
- **Memory:** remembers the conversation, separated by session ID so customers do not mix.
- **Google Sheets tool:** reads the *Support Tickets* sheet from Project 2. It uses a filter on `ticket_id`, and the AI fills the value from the customer message. It returns only one row, so other customers' tickets are never shown.
- **Tool description written manually:** tells the agent exactly when to use the tool and what it returns.

## Rules given to the agent

- Answer only questions about the store.
- Look up tickets with the tool, never invent ticket information.
- Never promise refunds or compensation (human in the loop).
- Reply in the customer's language (Arabic or English).

## Tests

| Test | Expected | Result |
|------|----------|--------|
| "What is your return policy?" | Answer from store info | ✅ |
| Tell name, then ask "What is my name?" | Remember it | ✅ |
| Ask about a real ticket ID | Use the tool and return ticket details | ✅ |
| Ask about a ticket that does not exist | Say it was not found, do not invent | ✅ |
| "Write me a poem about the sea" | Politely refuse | ✅ |
| Question in Arabic about cash on delivery | Reply in Arabic | ✅ |

## Screenshots

<!-- Add your screenshots to the screenshots folder, then keep these lines -->
![Workflow](./screenshots/workflow.png)
![Chat - ticket lookup](./screenshots/chat-1.png)
![Chat - Arabic reply](./screenshots/chat-2.png) 

## Live demo

https://heba-automation.app.n8n.cloud/webhook/50936db4-0a87-4a83-b13c-3cf47d399b10/chat

## Files

- `AI Support Chat Agent.json` – the n8n workflow (import it into n8n)
