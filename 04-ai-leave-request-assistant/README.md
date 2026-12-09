# 4. AI Leave Request Assistant

An approval workflow built with **Microsoft Power Automate**.
An employee submits a leave request, AI reviews it, the manager approves or rejects it from an email, and the employee is notified automatically.

## The problem

In many companies, leave requests are sent by email or on paper. Managers have to read each one, check the dates, reply manually and keep a record somewhere. Requests get lost and employees wait without an answer.

## How it works

```
Microsoft Forms (leave request)
  → Get response details
  → HTTP (Gemini API: summary + recommendation as JSON)
  → Parse JSON
  → Excel Online: add a row (Status = Pending)
  → Outlook: email to manager with Approve / Reject buttons
  → Excel Online: update the row (Approved / Rejected)
  → Outlook: email the decision to the employee
```

1. **Form trigger:** the flow starts automatically when an employee submits the Microsoft Form (name, email, leave type, start date, end date, reason).
2. **Get response details:** the trigger only gives the response ID, so this step gets the actual answers.
3. **HTTP (Gemini API):** sends the request details to Gemini with a short HR prompt. Gemini replies only in JSON with `summary`, `recommendation` (Approve / Reject / Needs Review), `reason` and `days`.
4. **Parse JSON:** turns the AI text into separate fields that the next steps can use.
5. **Add a row into a table:** logs the request in an Excel table with `Status = Pending`.
6. **Send email with options:** emails the manager the request, the AI summary and the AI recommendation, with **Approve** and **Reject** buttons. The flow waits for the manager's choice.
7. **Update a row:** finds the same request by `ResponseID` and changes the status to Approved or Rejected.
8. **Send an email:** tells the employee the final decision.

## AI rules

- **Approve:** the dates are valid and the reason is clear.
- **Needs Review:** the leave is more than 14 days or the reason is unclear.
- **Reject:** the end date is before the start date, or the dates are in the past.

The AI only recommends. **The manager always makes the final decision.**

## Key decisions

- **Human in the loop:** AI helps the manager decide faster, but never approves or rejects on its own.
- **Only needed data goes to the AI:** the employee's email is not sent to Gemini. It goes straight from the form to Excel and the final email.
- **ResponseID as a unique key:** two employees can have the same name, so each request is found and updated by its response ID.
- **Structured JSON output:** the AI reply is split into fields, so each value goes into the right Excel column and email.
- **Secure inputs:** the API key is hidden from the run history.

## Test cases

| Employee | Request | Manager decision |
|----------|---------|------------------|
| Sara Ahmed | 4 days annual leave, clear reason | Approved |
| Omar Khaled | 1 month unpaid leave, unclear reason | Rejected |

All test data is fictional.

## Screenshots

<!-- Add your screenshots to the screenshots folder, then keep these lines -->
![Flow](./screenshots/flow.png)
![Manager email](./screenshots/manager-email.png)
![Excel log](./screenshots/leave%20requests%20.png)
![Employee email](./screenshots/employee-email.png)

## Tools

Microsoft Power Automate · Microsoft Forms · Excel Online · Outlook · Google Gemini API (HTTP) · JSON

## Files

- `AI-Leave-Request-Assistant.zip` – the exported flow package (import it into Power Automate)

## How to import

1. In Power Automate, go to **My flows → Import → Import Package (Legacy)**.
2. Upload the `.zip` file.
3. Connect your own Microsoft Forms, Excel Online and Outlook connections.
4. In the HTTP step, replace `YOUR_API_KEY` with your own Gemini API key.

The API key is **not** included in the package.
