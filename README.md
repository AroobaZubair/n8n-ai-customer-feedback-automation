# AI-Powered Customer Feedback Automation (n8n)

An automated customer feedback triage and routing workflow built with **n8n**, **Google Gemini AI**, **Airtable**, **Slack**, and **Gmail**. This workflow collects customer submissions via a web form, classifies the feedback intent using an AI agent, logs structured records into Airtable, and triggers real-time team alerts and email follow-ups.

![Workflow Preview](./workflow-preview.png)

---

## Project Overview

Manually reading, categorizing, and forwarding customer feedback slows down response times and leads to missed complaints or feature requests. This workflow automates the entire process end-to-end:

1. **Captures** customer feedback from a built-in n8n Form Trigger.
2. **Classifies** each submission into one of three categories using a **Google Gemini** AI Agent:
   - `Complain`
   - `Compliment`
   - `Feature Addition Request`
3. **Merges** the original form fields with the AI classification output.
4. **Routes** the data dynamically using a **Switch** node into the appropriate branch.
5. **Stores** every entry in its corresponding **Airtable** table.
6. **Notifies** the team via **Slack** (and sends a **Gmail** alert/follow-up for complaints).

---

## Tech Stack & Nodes Used

- **Orchestration:** n8n (Cloud / Self-hosted)
- **Trigger:** n8n Form Trigger (`On form submission`)
- **AI / LLM:** AI Agent node powered by **Google Gemini Chat Model**
- **Data Transformation & Logic:** Merge node (`Combine`) & Switch node (`Rules`)
- **Database / Storage:** Airtable (`Create a record`)
- **Notifications:** Slack (`Post message`) & Gmail (`Send message`)

---

## Workflow Architecture

```text
On form submission (Form Trigger)
        │
        ├──► AI Agent (Google Gemini) ──┐
        │                               ▼
        └──────────────────────────► Merge (Combine)
                                        │
                                        ▼
                                 Switch (Rules)
                          ┌─────────────┼─────────────┐
                          ▼             ▼             ▼
                     [Complain]   [Compliment]  [Feature Request]
                          │             │             │
                          ▼             ▼             ▼
                   Airtable Table  Airtable Table  Airtable Table
                          │                           │
                          ▼                           ▼
                   Slack Alert                 Slack Alert
                          │
                          ▼
                   Gmail Notification
