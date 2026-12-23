# 🤖 Intern Onboarding Automation (n8n)

An end-to-end **n8n workflow** that automates intern onboarding: from the moment a candidate is accepted to a booked onboarding call, reminder emails, and a daily HR status summary. Google Sheets is the single source of truth.

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?logo=n8n)
![JavaScript](https://img.shields.io/badge/JavaScript-Code_Nodes-F7DF1E?logo=javascript&logoColor=black)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Data_Store-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-Emails-EA4335?logo=gmail&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google_Calendar-Booking-4285F4?logo=googlecalendar&logoColor=white)

<!-- Upload your workflow screenshot as workflow.png, then this image will show: -->
![Workflow overview](workflow.png)

## 🎯 Problem

Onboarding interns by hand means copying data between sheets, sending welcome emails, chasing form responses, booking calls, and checking who is stuck. This workflow automates the whole process, while HR keeps control through simple checkboxes in a Google Sheet.

## ✨ Key Features

- **Duplicate-free intake:** an accepted candidate creates or updates the intern record, matched by email.
- **Automated email sequence:** welcome and entry form, reminders after 48 hours and after a configurable interval, then escalation to HR. Reminders stop as soon as the form is submitted.
- **Smart call scheduling:** links each form response to the intern, validates the chosen session against an alternating schedule, and either auto-books a Google Calendar event and sends a confirmation or asks HR to approve the slot.
- **Safe error handling:** invalid sessions, unknown emails or calendar errors notify HR and are never confirmed silently.
- **Reliable sending:** an email is marked as sent **only after Gmail succeeds**. Failures are logged and retried on the next run.
- **Daily status and flags (08:00):** flags missing information and stuck steps, and emails HR one summary.
- **No-code configuration:** settings and email templates live in **Config** and **Templates** Sheet tabs, so HR can change them without editing the workflow.
- **Test mode:** `TEST_MODE = TRUE` redirects all emails to a test address.

## 🏗️ Workflow Architecture

The workflow has **47 nodes** organised into four triggered flows and one shared pipeline:

| Flow | Trigger | What it does |
|------|---------|--------------|
| **1. Intake** | Google Sheets row updated (Hiring Status = Accepted) | Builds the intern record without duplicates and marks the hiring row as handed over |
| **2. Hourly actions** | Schedule (every hour) | Sends the welcome/form email, reminders and escalations, books approved slots, and sends the post-onboarding welcome |
| **3. Form response** | New Google Form response | Matches the response to the intern, validates the session, then auto-books or requests approval |
| **4. Daily check** | Schedule (every day 08:00) | Computes status flags and sends one summary to HR |
| **Shared pipeline** | Called by flows 2–4 | Send email → update intern row → append to log |

**Intern status lifecycle:**
`Accepted → Form Sent → Form Submitted → (Awaiting Slot Approval) → Onboarding Scheduled → Onboarding Done (+ Needs HR)`

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| Workflow engine | n8n |
| Custom logic | JavaScript (Code nodes): duplicate prevention, form-to-record matching, timezone-aware scheduling, email queue |
| Data store | Google Sheets (Hiring, Interns, Config, Templates, Log, Form Responses tabs) |
| Email | Gmail |
| Scheduling | Google Calendar |
| Forms | Google Forms |

## 📂 Project Structure

```
intern-onboarding-automation-n8n/
├── intern-onboarding-workflow.json   # n8n workflow export
├── workflow.png                      # Workflow screenshot
└── README.md
```

## 🚀 How to Use

1. In n8n (Cloud or self-hosted, e.g. `npx n8n`), go to **⋯ → Import from File** and select `intern-onboarding-workflow.json`.
2. Create a Google Sheet with the tabs **Hiring, Interns, Config, Templates, Log**, plus the Form Responses tab linked to your Google Form.
3. In every Google Sheets, Gmail and Calendar node, select your own credentials, spreadsheet and tab.
4. In the **Config** tab, fill in `TEST_EMAIL` and `HR_EMAIL`, and keep `TEST_MODE = TRUE` while testing.
5. Run the manual test trigger (**Step 7**) to push a sample candidate through, then activate the workflow.

> No credentials, real email addresses or spreadsheet IDs are included in this repository.

## 👤 Author

**Avishkar Jadhav**: [GitHub](https://github.com/avishkar197)
