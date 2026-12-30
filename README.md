# AI Lead Management & Automated Follow-Up System (n8n + HubSpot)

End-to-end **self-hosted n8n** automation workflow built for a residential HVAC service business (**BrightAir HVAC** — fictional demo data). It captures incoming leads, qualifies them with **Gemini AI**, syncs everything into **HubSpot CRM**, routes urgent requests, handles **Cal.com** booking confirmation webhooks, sends automated follow-ups, and generates weekly reports with built-in error alerting.

## Live Demo
[![Watch the Live Demo](https://img.youtube.com/vi/1YeAoM6XPFg/maxresdefault.jpg)](https://youtu.be/1YeAoM6XPFg)

▶️ **[Click here to watch the full live walkthrough on YouTube](https://youtu.be/1YeAoM6XPFg)**

## Workflow Architecture
<img width="1482" height="861" alt="Workflow" src="https://github.com/user-attachments/assets/d9ea7995-1bef-40bb-b0f2-d02c8dac147e" />

## Workflow Overview
1. **Multi-source Lead Capture:**
   - **Website Form** & **Webhook (`POST`)** — active and tested.
   - **Facebook Lead Ads** — pre-built trigger node (deactivated in the live demo since it requires a paid Meta Business/Ad account; ready to activate in one click).
2. **Data Cleaning & Routing:** Normalizes incoming payloads and routes by flow (`lead`, `booking`, `followup`, `report`, `setup`, `error`).
3. **AI Qualification:** Scores and categorizes leads into **Hot**, **Warm**, or **Cold** using **Gemini AI** with strict validation rules.
4. **HubSpot CRM Sync:** Upserts contacts directly into **HubSpot** via REST API (`batch/upsert`).
5. **Instant Actions & Escalation:**
   - **Hot:** Automated email, instant sales alert (**Telegram**), and optional **Twilio SMS** notification (pre-configured node, deactivated in the demo to avoid paid SMS usage — ready to enable with live Twilio credentials).
   - **Warm:** Automated nurture email.
   - **Cold:** Stored in CRM without interrupting sales.
6. **Booking & Follow-ups:** Handles **Cal.com** booking webhooks, hourly follow-up checks, and automated weekly Monday 9 AM reports.
7. **Error Handling:** Dedicated `On Error` branch for instant failure monitoring.

## Setup Instructions
1. Download `ai-lead-management.json` from this repository.
2. Open your **n8n** instance → **Workflows** → **Import from File**.
3. Open the **`Config`** node and replace all placeholder values with your own (HubSpot token, webhook secrets, Telegram chat ID, email addresses).
4. Configure your credentials (**HubSpot**, **Gemini AI**, **Email/SMTP**, **Telegram**, and optionally **Facebook Lead Ads** & **Twilio** if you activate those nodes).
5. Run **`Run Once - Setup HubSpot`** if needed, test each webhook, and activate the workflow.

> **Security Note:** All API keys, tokens, and private credentials have been removed from the exported JSON. Never commit live secrets to a public repository.
