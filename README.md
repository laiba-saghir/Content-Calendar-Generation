# 📅 Content Calendar Generator — n8n Automation

An n8n workflow that automatically drafts a full day's worth of social media content —
one topic, three platform-ready posts, zero manual writing.

Every day it:
1. Picks a random topic from a Google Sheet
2. Generates platform-specific drafts for **LinkedIn**, **X (Twitter)**, and **Facebook**
3. Saves all three drafts to a Google Sheet content calendar
4. Emails you the drafts for review
5. Logs and alerts on any failure

---

## ✨ Features

- **Fully automated** — runs on a daily Cron schedule, no manual trigger needed
- **Platform-aware formatting**
  - LinkedIn: 150–250 words, professional tone, hashtags, CTA
  - X: hard 280-character limit, punchy copy
  - Facebook: 80–150 words, conversational tone
- **Free LLM backend** — uses the Groq API (Llama 3.3 70B), no billing or card required
- **Human-in-the-loop review** — nothing gets published automatically; every draft
  lands in your inbox and a spreadsheet marked `Status: Draft`
- **Built-in error handling** — failed runs are logged to a dedicated sheet and
  trigger an immediate alert email
- **Clean, documented workflow** — color-coded sticky notes and per-node descriptions
  make the canvas easy to follow and extend

---

## 🧱 Architecture

```
Cron Trigger (daily)
      │
      ▼
Read Topics (Google Sheets)
      │
      ▼
Random Topic Selector (Code)
      │
      ▼
Build Base Entry (Set) ──┬──► Generate LinkedIn Post (Groq)
                          ├──► Generate X Post (Groq)
                          └──► Generate Facebook Post (Groq)
                                      │
                                      ▼
                          Merge Platform Posts
                                      │
                                      ▼
                          Format Calendar Rows (Code)
                                      │
                                      ▼
                     Save to Content Calendar (Google Sheets)
                                      │
                                      ▼
                       Build Email Summary (Code)
                                      │
                                      ▼
                    Send Review Draft Email (Gmail)
                                      │
                                      ▼
                            Workflow Success

  Error Trigger ──► Format Error Log ──► Log Error to Sheet ──► Send Error Alert
```

---

## 📂 Repository structure

```
.
├── content_calendar_workflow.json   # Importable n8n workflow
├── WORKFLOW_DOCUMENTATION.md        # Detailed node-by-node walkthrough
├── topics_template.csv              # Starter data for the Topics sheet
├── generated_posts_template.csv     # Column headers for the Generated Posts sheet
├── execution_logs_template.csv      # Column headers for the Execution Logs sheet
└── README.md                        # You are here
```

---

## 🚀 Getting started

### Prerequisites
- An [n8n](https://n8n.io) instance (Cloud or self-hosted)
- A Google account (for Google Sheets + Gmail)
- A free [Groq](https://console.groq.com) account for post generation — no card required

### 1. Import the workflow
In n8n: **Workflows → Import from File** → select `content_calendar_workflow.json`.

### 2. Set up the Google Sheets
Create the sheets using the CSV templates in this repo as a starting structure:

| Sheet | Purpose | Columns |
|---|---|---|
| **Topics** | Source topics to draw from | `Topic`, `Category`, `Notes` |
| **Generated Posts** | The content calendar itself | `Topic`, `Platform`, `Post Date`, `Status`, `Content`, `CharCount` |
| **Execution Logs** | Error/audit trail | `Timestamp`, `WorkflowName`, `NodeName`, `ErrorMessage`, `ExecutionId` |

### 3. Connect credentials
| Node(s) | Credential type | Notes |
|---|---|---|
| `Read Content Topics`, `Save to Content Calendar`, `Log Error to Sheet` | Google Sheets OAuth2 | Standard n8n Google Sheets OAuth |
| `Generate LinkedIn Post`, `Generate X Post`, `Generate Facebook Post` | Groq API key | Sent as a manual `Authorization: Bearer <key>` header on each node |
| `Send Review Draft Email`, `Send Error Alert` | Gmail OAuth2 | Standard n8n Gmail OAuth |

### 4. Update placeholders
Replace in the node parameters:
- `YOUR_TOPICS_SHEET_ID`, `YOUR_CALENDAR_SHEET_ID` → your actual spreadsheet IDs
- `YOUR_EMAIL@example.com` → your review inbox
- `YOUR_GROQ_API_KEY` → your Groq API key (on all 3 generation nodes)

### 5. Test, then activate
Run a manual execution first to confirm every node succeeds, then flip the
workflow to **Active** so the Cron trigger takes over.

Full setup detail is in [`WORKFLOW_DOCUMENTATION.md`](./WORKFLOW_DOCUMENTATION.md).

---

## 🛠️ Tech stack

- [n8n](https://n8n.io) — workflow orchestration
- [Groq API](https://console.groq.com) (Llama 3.3 70B) — free LLM inference for post generation
- Google Sheets — topic source, content calendar, and execution logs
- Gmail — review and error notifications

---

## 🧩 Extending this workflow

- Swap the Groq HTTP Request nodes for any other LLM (Anthropic, OpenAI, Azure OpenAI)
  by changing the URL, auth header, and request body — the rest of the workflow is
  provider-agnostic.
- Add a Slack/Teams approval step before the review email for a stronger human gate.
- Add a "Mark as Published" companion workflow to close the loop once a draft goes live.

---

## 📄 License

This workflow is provided as-is for personal and commercial use. Adapt freely.
