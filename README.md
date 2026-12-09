# AI Automation Portfolio

Five working, end-to-end **AI automation** projects built with **Microsoft Power Automate** and **n8n**, using **Google Gemini** as the LLM.

Every project starts from a real business process: what triggers it, what data it needs, where AI adds value, where a human must decide, and how failures are handled. Then it is built on the platform that fits.

▶️ **Demo videos:** [Power Automate projects](https://drive.google.com/drive/folders/1m51cn3tHbyjLuq54298ElKo78kIP4pxr?usp=sharing) · [n8n projects](https://drive.google.com/file/d/1tbXsvLb_uuplokQhJGAZAx02k_kk5FsA/view?usp=sharing)

---

## Projects

### Microsoft Power Automate

| # | Project | What it does | Trigger | Key features |
|---|---------|--------------|---------|--------------|
| 4 | [AI Leave Request Assistant](./04-ai-leave-request-assistant) | Reviews leave requests with AI, emails the manager Approve/Reject buttons, logs the decision in Excel and notifies the employee | Microsoft Forms | Approval workflow, Gemini REST API, Parse JSON, Excel update by Response ID |
| 5 | [AI Project Staffing Assistant](./05-ai-project-staffing-assistant) | Recommends a team of available consultants with AI, gets the Resource Manager's approval, updates availability in Excel and emails each assignment | Outlook email | Availability logic, HTML table, Condition, Apply to Each loop, shortage detection |

### n8n

| # | Project | What it does | Trigger | Key features |
|---|---------|--------------|---------|--------------|
| 1 | [AI CV Screening](./01-ai-cv-screening) | Reads a PDF CV, scores it with AI, logs it to Google Sheets and emails the applicant | n8n Form | PDF text extraction, AI scoring, no duplicate rows |
| 2 | [AI Support Ticket Triage](./02-ai-support-ticket-triage) | Receives customer messages through a webhook API, classifies them with AI, logs them and alerts the team for high-priority tickets | Webhook (POST, JSON) | REST API, retries, JavaScript, priority branching |
| 3 | [AI Support Chat Agent](./03-ai-support-chat-agent) | A chat AI agent that answers store questions and looks up ticket status from Google Sheets | Chat | AI agent, memory, tools, guardrails |

> Projects 2 and 3 work together: the chat agent reads the same ticket sheet that the triage workflow writes to.

---

## How I build automations

- **Start from the process, not the tool.** Map the trigger, the data, the decision points and the people involved first.
- **Structured AI output.** Gemini always returns JSON with a fixed structure, so every next step can use the fields safely.
- **Human in the loop.** The AI recommends; a manager or a person makes the final decision.
- **Send the AI only what it needs.** Personal data like employee emails is never sent to the model.
- **Secure by default.** API keys are protected with Secure Inputs (Power Automate) or stored as credentials (n8n), and are never included in exported files.
- **Plan for failure.** Retry policies handle busy APIs, and every path (approve, reject, shortage) is tested before delivery.
- **Documented.** Each project has a README with the problem, the steps and why each step exists, test cases and screenshots.

---

## Skills shown

- **Automation platforms:** Microsoft Power Automate (Power Platform cloud flows) and n8n
- **Power Automate:** automated cloud flows, triggers, approval workflows, Conditions, Apply to Each loops, expressions, Parse JSON, the HTTP connector, Create HTML table, Secure Inputs, retry policies, package export/import
- **Microsoft 365:** Outlook, Excel Online, Microsoft Forms, OneDrive
- **Generative AI and LLMs:** LLM integration (Gemini API), prompt engineering, structured output (JSON), AI agents with memory and tools, conversational AI, guardrails
- **APIs and integration:** REST APIs, webhooks, JSON, API key authentication, error handling and retries
- **JavaScript:** Code node to parse AI output and build ticket objects
- **Google Workspace:** Google Sheets, Gmail, PDF text extraction
- **Engineering practices:** end-to-end testing, troubleshooting, technical documentation, Git and GitHub

## Tools

Microsoft Power Automate · n8n · Google Gemini · Outlook · Excel Online · Microsoft Forms · OneDrive · Google Sheets · Gmail · JavaScript · Git · GitHub

---

## How to import

### Power Automate flow

1. In Power Automate, go to **My flows → Import → Import Package (Legacy)**.
2. Upload the `.zip` file from the project folder.
3. Connect your own Outlook, Excel and Forms connections.
4. In the HTTP action, replace `YOUR_API_KEY` with your own Gemini API key.

### n8n workflow

1. In n8n, create a new workflow.
2. Click **... → Import from File** and choose the `.json` file from a project folder.
3. Connect your own credentials (Google Gemini API, Google Sheets, Gmail).

API keys and passwords are **not** included in any of these files. All test data is fictional.

---

## Author

**Heba Hesham** · AI Automation Engineer
[LinkedIn](https://linkedin.com/in/heba-hesham-662a51312) · [GitHub](https://github.com/heba-hesham-dev) · [Email](mailto:hebaa.hesham04@gmail.com)
