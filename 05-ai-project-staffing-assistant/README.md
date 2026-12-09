# 5. AI Project Staffing Assistant

A staffing workflow built with **Microsoft Power Automate**.
When a new client project request arrives by email, AI reads it, compares it with the consultants list in Excel, and recommends the best available team. The Resource Manager approves or rejects the team from an email, and the flow updates availability and notifies each consultant.

## The problem

In consulting companies, new client projects arrive all the time. For each one, someone has to check who has the right skills, who is free when the project starts, and then contact every person. This is slow, and it is easy to assign someone who is already busy.

## How it works

```
Outlook: new email with "Project Request" in the subject
  → Excel Online: list all consultants
  → HTTP (Gemini API): read the request + consultants, recommend a team as JSON
  → Parse JSON
  → Create HTML table (the recommended team)
  → Outlook: email to Resource Manager with Approve / Reject buttons
  → Condition: Approve or Reject?
      Approve → Apply to each consultant:
                  Excel Online: update AvailableFrom to the project end date
                  Outlook: send assignment email (project, dates, role, full team)
      Reject  → Outlook: tell the requester the team was not approved
```

1. **Email trigger:** the flow starts when an email with "Project Request" in the subject arrives in the Resource Manager's inbox. The project manager does not need any new tool, they just send an email.
2. **List rows present in a table:** reads all consultants from Excel (name, email, role, skills, experience, AvailableFrom).
3. **HTTP (Gemini API):** sends the email text and the full consultants list to Gemini in one request. Gemini replies only in JSON with `projectName`, `startDate`, `endDate`, `requiredCount`, `summary`, `team` (name, email, role, reason) and `note`.
4. **Parse JSON:** turns the AI reply into separate fields, including `team` as an array.
5. **Create HTML table:** turns the team array into a readable table for the email.
6. **Send email with options:** the Resource Manager sees the project details, the recommended team with a reason for each person, and any warning in `note`. The flow waits for Approve or Reject.
7. **Condition:** checks which button was clicked.
8. **Apply to each (Approve):** loops through every recommended consultant, updates their `AvailableFrom` date in Excel and sends them an assignment email that also lists the whole team.
9. **Reject:** sends an email to the person who requested the project.

## Availability logic

- Each consultant has an `AvailableFrom` date in Excel.
- A **Status** column uses an Excel formula to show **Available** or **Busy** automatically, by comparing that date with today:
  `=IF([@AvailableFrom]<=TODAY(),"Available","Busy")`
- Gemini treats a consultant as available only if `AvailableFrom` is **on or before the project start date**.
- When a team is approved, the flow writes the project end date into `AvailableFrom`. Nobody has to update availability by hand: time does the rest.

## AI rules

- Match consultants' skills to the project needs.
- Choose only available consultants, up to the number requested.
- Give a short reason for every recommendation.
- If fewer consultants are available than requested, say so clearly in `note`.

The AI only recommends. **The Resource Manager always makes the final decision.**

## Key decisions

- **Human in the loop:** the Resource Manager approves or rejects the whole team. "Reject" means "not this team", not "cancel the project".
- **One AI call:** Gemini reads the request and chooses the team in the same call, which is faster and uses fewer API calls.
- **Email as a unique key:** each consultant's row in Excel is found and updated by their email address.
- **The whole team in every assignment email:** each consultant knows who they will work with.
- **Secure inputs:** the API key is hidden from the run history.

## Test cases

| Test | Result |
|------|--------|
| Retail client project needing 3 consultants (Power Automate developer, data analyst, business analyst) | Gemini recommended 3 matching, available consultants. After approval, their `AvailableFrom` was updated, their status became Busy, and each received an assignment email. |
| The same request sent again | The first 3 consultants were now busy, so Gemini recommended only 1 available match and wrote in `note` that fewer consultants were available than requested. The Resource Manager rejected it and the requester was notified. |

The consultants list contains 16 fictional people across different roles (Power Platform, Azure, Full-Stack, Frontend, Backend, Mobile, Data, AI, DevOps, SAP, QA, UI/UX, Business Analysis, Project Management, Cybersecurity). All test data is fictional.

## Screenshots

<!-- Add your screenshots to the screenshots folder, then keep these lines -->
![Flow](./screenshots/flow.png)
![Consultants table](./screenshots/consultants-excel.png)
![Approval email](./screenshots/approval-email.png)
![Assignment email](./screenshots/assignment-email.png)

## Tools

Microsoft Power Automate · Outlook (Office 365) · Excel Online · Google Gemini API (HTTP) · JSON · Expressions

## Files

- `AI-Project-Staffing-Assistant.zip` – the exported flow package (import it into Power Automate)

## How to import

1. In Power Automate, go to **My flows → Import → Import Package (Legacy)**.
2. Upload the `.zip` file.
3. Connect your own Outlook and Excel Online connections, and point the Excel steps to your own consultants table.
4. In the HTTP step, replace `YOUR_API_KEY` with your own Gemini API key.

The API key is **not** included in the package.
