# AI Automation Portfolio

Three working AI automation workflows built with **n8n**, **Google Gemini**, **Google Sheets** and **Gmail**.

Each project solves a real business problem and uses an LLM (Gemini) inside the automation.

| # | Project | What it does | Trigger |
|---|---------|--------------|---------|
| 1 | [AI CV Screening](./01-ai-cv-screening) | Reads a PDF CV, scores it with AI, logs it to Google Sheets and emails the applicant | n8n Form |
| 2 | [AI Support Ticket Triage](./02-ai-support-ticket-triage) | Receives customer messages through a webhook API, classifies them with AI, logs them and alerts the team for high-priority tickets | Webhook (POST, JSON) |
| 3 | [AI Support Chat Agent](./03-ai-support-chat-agent) | A chat AI agent that answers store questions and looks up ticket status from Google Sheets | Chat |

> Projects 2 and 3 work together: the chat agent reads the same ticket sheet that the triage workflow writes to.

## Skills shown

- **Workflow automation** with n8n (triggers, branching, error handling with retries)
- **APIs and webhooks:** a webhook that receives JSON and returns a JSON response, and direct REST calls to the Gemini API with the HTTP Request node
- **JSON:** building request bodies and parsing AI responses
- **LLM integration:** prompt design, structured JSON output, and an AI agent with memory and tools
- **JavaScript:** Code node to parse AI output and build ticket objects
- **Integrations:** Google Sheets, Gmail, PDF text extraction
- **Human in the loop:** AI suggests, people decide (no automatic promises to customers)

## Tools

n8n Cloud · Google Gemini (Gemini 3 Flash Preview) · Google Sheets · Gmail · JavaScript

## How to import a workflow

1. In n8n, create a new workflow.
2. Click **... → Import from File** and choose the `.json` file from a project folder.
3. Connect your own credentials (Google Gemini API, Google Sheets, Gmail).

API keys and passwords are **not** included in these files. They are stored as n8n credentials.

## Author

**Heba Hesham**
