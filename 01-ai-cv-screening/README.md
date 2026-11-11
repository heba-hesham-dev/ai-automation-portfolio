# 1. AI CV Screening

An automation that screens job applicants for a **Junior UI/UX Designer** role.
Instead of HR reading every CV, the workflow reads it, scores it with AI and logs the result.

## The problem

A company gets many applications for one job. Reading every CV takes a lot of time, and good candidates can be missed.

## How it works

```
Form (name, email, phone, PDF CV)
  → Extract from File (PDF → text)
  → Google Gemini (score the CV and return JSON)
  → Edit Fields (split the AI reply into clean fields)
  → Google Sheets (add or update the applicant row)
  → Gmail (confirmation email to the applicant)
```

1. **Form trigger:** the applicant fills a form and uploads a CV as a PDF (only `.pdf` is accepted, all fields required).
2. **Extract from File:** turns the PDF into plain text so it can go inside the AI prompt.
3. **Gemini:** evaluates the CV and replies only in JSON with `score` (1–10), `decision` (Shortlist / Maybe / Reject), `strengths`, `weaknesses` and `summary`.
4. **Edit Fields:** uses `JSON.parse` to turn the AI text into separate fields and renames them to match the sheet columns.
5. **Google Sheets:** *Append or Update Row*, matched on `email`, so the same person applying twice does not create a duplicate.
6. **Gmail:** sends the applicant a confirmation email.

## Results

Tested with fictional sample CVs at different levels:

| Applicant | Score | Decision |
|-----------|-------|----------|
| Strong UI/UX designer | 9 | Shortlist |
| Junior designer with internship | 8 | Shortlist |
| Graphic designer moving to UX | 6 | Maybe |
| Accountant with no design work | 1 | Reject |

The AI separated strong, medium and weak candidates correctly.

## Key decisions

- **PDF upload instead of a text box:** closer to real hiring forms.
- **Extract text before AI:** gives full control of the prompt and works with any LLM, not only Gemini.
- **Match on email:** prevents duplicate rows for the same applicant.
- **Sample CVs only:** all test data is fictional.

## Screenshots

<!-- Add your screenshots to the screenshots folder, then keep these lines -->
![Workflow](./screenshots/workflow.png)
![Google Sheet results](./screenshots/sheet.png)

## Live demo

Form link: _add your Production URL here_
https://heba-automation.app.n8n.cloud/form/30cf16ae-9d25-409f-b57b-d3b70850050c

## Files

- `AI CV Screening.json` – the n8n workflow (import it into n8n)
