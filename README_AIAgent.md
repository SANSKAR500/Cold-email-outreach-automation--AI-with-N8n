# Cold Email Outreach Automation — With AI Agent

An n8n workflow that sends personalized cold outreach emails to a list of HR contacts from a Google Sheet, attaches a resume from Google Drive, and logs each send back to the sheet. Email copy is **written dynamically by an AI Agent (LLM)** for each contact, so every message is uniquely phrased instead of picked from a fixed set of templates.

**File:** `Cold_Email_Outreach_Automation_AIAgent.json`

![Workflow diagram - AI Agent version](workflow_ai_agent.png)

## How it works

1. **Manual Trigger** – start the workflow by hand (swap for a Schedule Trigger if you want it to run automatically).
2. **Get row(s) in sheet** – reads all rows from your Google Sheet (`Company`, `Email`, `Status`, `Notes` columns expected).
3. **Loop Over Items** – processes contacts one at a time.
4. **If** – skips a row unless:
   - `Email` is not empty
   - `Email` contains `@`
   - `Status` is not already `Sent`
5. **AI Agent** (+ **OpenAI Chat Model**) – generates a short, personalized cold email for the current `Company`, following a strict prompt/system message so it:
   - Never invents a recipient name, job title, open role, or company detail
   - Mentions the candidate is a fresher/recent graduate
   - Highlights 1–2 relevant skills/projects
   - Ends with a single low-friction call-to-action
   - Stays under ~120 words
6. **Wait** – pauses 2 seconds between sends (basic rate limiting).
7. **Download Resume** – pulls your resume PDF from Google Drive to attach.
8. **Send a message** – sends the email via Gmail with the resume attached.
9. **Update row in sheet** – marks the row `Status = Sent` with a timestamp in `Notes`, then loops to the next row.

## Requirements

- n8n instance with the LangChain/AI Agent nodes available
- OpenAI API credential (or swap the Chat Model node for another provider)
- Google Sheets OAuth2 credential
- Google Drive OAuth2 credential
- Gmail OAuth2 credential

## Setup

1. **Import** `Cold_Email_Outreach_Automation_AIAgent.json` into n8n.
2. **Reconnect credentials** on each node (they were stripped from this file for sharing):
   - `Get row(s) in sheet` and `Update row in sheet` → Google Sheets OAuth2
   - `OpenAI Chat Model` → OpenAI API
   - `Download Resume` → Google Drive OAuth2
   - `Send a message` → Gmail OAuth2
3. **Point to your own Google Sheet**:
   - In `Get row(s) in sheet` and `Update row in sheet`, set `documentId` to your sheet's ID and pick the correct tab.
   - Your sheet needs at least these columns: `Company`, `Email`, `Status`, `Notes`.
4. **Point to your own resume file**:
   - In `Download Resume`, set `fileId` to your resume's Google Drive file ID.
5. **Update the AI Agent prompt/system message**:
   - Edit the candidate background (degree, skills, projects, simulations) in the `systemMessage` and prompt `text` fields to match your own profile.
   - Add your own name/phone/email wherever the agent is instructed to sign off, if desired.
6. **Test** with a small sample of rows before running against your full list, and review a few AI-generated emails manually to check tone and accuracy.

## Notes

- This version costs a small amount per email (LLM API usage) but produces more varied, natural-sounding copy than a fixed template set.
- Personal identifying details (name, phone, email, spreadsheet/file IDs, credential IDs) have been removed from this file — you must fill in your own before use.
- Because the AI Agent is prompted not to invent details, double-check its output occasionally to make sure it isn't hallucinating despite the guardrails.
- Be mindful of Gmail sending limits and anti-spam best practices when doing outreach at scale.
