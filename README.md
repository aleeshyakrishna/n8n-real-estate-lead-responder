# Dubai Real Estate Lead Responder (n8n + Gemini)

An n8n workflow that answers property enquiries for a real estate agency in Dubai, right away and around the clock.

A lead comes in by email or through the website form. Gemini reads the message and pulls out the details. Simple rules then score it, log it to Google Sheets, send the client a branded reply, and alert the agent on Telegram when the lead is hot.

> Built as a portfolio project and tested with sample leads. "Marsa Nook Properties" is a made-up agency name.

## Screenshots

**The workflow in n8n**

![Workflow](screenshots/01-workflow.png)

**A successful run (hot lead: website form → Gemini → scored, logged, replied, alerted)**

![Successful run](screenshots/02-successful-run.png)

**Leads logged to Google Sheets** (test leads; email addresses hidden)

![Google Sheet](screenshots/03-google-sheet-log.png)

**The auto-reply the client gets** (the workflow's email template, shown with a test lead's details)

![Auto-reply email](screenshots/04-auto-reply-email.png)

**The Telegram alert the agent gets for hot leads** (test leads)

![Telegram hot lead alert](screenshots/05-telegram-alert.png)

## The problem

Agents in Dubai get leads from portals, email and their website at all hours. Slow replies lose clients, and copying details into a sheet by hand takes time and causes mistakes.

## How it works

```
Gmail (label "Leads") ─┐
                       ├─> Build Prompt ─> Gemini: Extract Lead ─> Check JSON ─┬─ valid ─> Clean Lead ─┬─> Hot or Normal ─> Log to Google Sheets
Website form (webhook)─┘                                                       │                      │                  └─> Telegram alert (hot leads)
                                                                               │                      └─> Has email? ─> Branded auto-reply (Gmail)
                                                                               └─ invalid ─> wait 10 s ─> retry once ─┬─ valid ─> Clean Lead
                                                                                                                      └─ still invalid ─> log as "Needs review" + Telegram problem alert
```

1. **Two inputs.** New Gmail messages with the label `Leads`, and a POST webhook for the website form (`name`, `email`, `phone`, `message`).
2. **Gemini reads the lead** and returns one JSON object with 10 fields: name, email, phone, intent (buy/rent), property type, bedrooms, area, budget in AED, timeline and a one-line summary.
3. **Check JSON.** A Code node checks the answer is valid JSON with every field. If not, the workflow waits 10 seconds and tries Gemini once more.
4. **Clean Lead.** Code tidies the values: removes links and HTML, turns "2,500,000" into a number, rejects portal and no-reply email addresses, and prefers what the client typed in the form over the AI's guess.
5. **Score with rules, not AI.** A lead is **Hot** if it is a purchase from AED 2M, a rental from AED 150k a year, or the timeline is "immediately".
6. **Act.** Append a row to Google Sheets, send a fixed-template HTML reply, and send a Telegram message for hot leads.
7. **Never lose a lead.** If the AI fails twice, or Sheets or Gmail fails, the raw message is saved as "Needs review" and the agent gets a Telegram problem alert.

## Design choices

- **Gemini only reads; rules decide.** The AI extracts data. Scoring and actions use plain, testable rules.
- **The reply is a fixed template.** Gemini never writes the email, so it cannot promise prices or invent details.
- **Lead text is treated as untrusted.** The prompt tells Gemini to ignore any instructions inside the lead, and the output is validated and cleaned before use.
- **Retries and error branches** on Gemini, Google Sheets, Gmail and Telegram.

## Setup

1. Run n8n (for example with Docker: `docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`).
2. In n8n: **Workflows → Import from File → `workflow.json`**.
3. Add credentials: Gmail (OAuth2), Google Sheets (OAuth2), Google Gemini (API key), Telegram (bot token).
4. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes. The sheet needs these columns: Date, Source, Name, Email, Phone, Intent, Property Type, Bedrooms, Area, Budget (AED), Timeline, Score, Summary, Status.
   - `YOUR_TELEGRAM_CHAT_ID` in both Telegram nodes.
5. Create a Gmail label called `Leads`.
6. Test the website form with a sample lead:

```bash
curl -X POST http://localhost:5678/webhook-test/lead-form \
  -H "Content-Type: application/json" \
  -d @sample-leads/website-lead.json
```

More test messages are in `sample-leads/`.

## Tech

n8n · Google Gemini · Gmail API · Google Sheets API · Telegram Bot API · JavaScript (Code nodes) · Docker
