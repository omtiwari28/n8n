# 📦 Product Summary Sender — n8n Automation

> An intelligent automation workflow that monitors a Google Sheets product dataset in real time, generates AI-powered HTML email summaries using Groq (LLaMA 3.3), and delivers them via Gmail — with automatic logging for every sent report.

---

## 🎯 What It Does

Whenever a new product row is added to the **Online Retail Dataset** spreadsheet, this workflow:

1. **Detects** the new row instantly via a Google Sheets trigger
2. **Generates** a concise, formatted HTML email summary using an LLM (LLaMA 3.3 70B via Groq)
3. **Sends** the summary email automatically through Gmail
4. **Logs** every sent email to a separate tracking sheet for full audit visibility

No manual effort required — from data entry to inbox delivery, everything is automated.

---

## 🔁 Workflow Architecture

```
Google Sheets Trigger
        │
        ▼
  Basic LLM Chain  ◄──── Groq Chat Model (LLaMA 3.3 70B)
  (HTML Email Summary)
        │
        ▼
  Send via Gmail
        │
        ▼
  IF: Email ID Exists?
     ├── ✅ TRUE  → Append Log Row to Tracking Sheet
     └── ❌ FALSE → (Stop — nothing to log)
```

---

## 🧩 Nodes Breakdown

| Node | Type | Role |
|------|------|------|
| **Google Sheets Trigger** | Trigger | Polls every minute; fires on new row added to `Sheet1` |
| **Basic LLM Chain** | AI | Sends product data to LLM and receives formatted HTML email |
| **Groq Chat Model** | LLM | Powers the chain using `llama-3.3-70b-versatile` |
| **Send a Message** | Gmail | Delivers the AI-generated summary to the target inbox |
| **If** | Logic | Validates the email was sent by checking if `id` exists |
| **Append Row in Sheet** | Google Sheets | Logs sent status to `RSS Feeder > Sheet2` |

---

## ⚙️ Tech Stack

- **[n8n](https://n8n.io/)** — Workflow automation platform
- **[Groq API](https://groq.com/)** — Ultra-fast LLM inference
- **LLaMA 3.3 70B Versatile** — Open-source large language model
- **Google Sheets API** — Data source and logging destination
- **Gmail API** — Email delivery

---

## 📋 Prerequisites

Before importing this workflow, make sure you have:

- An active **n8n** instance (cloud or self-hosted)
- A **Google account** with Sheets and Gmail access
- A **Groq API key** (free tier available at [console.groq.com](https://console.groq.com))
- OAuth2 credentials configured in n8n for:
  - Google Sheets Trigger
  - Google Sheets (for logging)
  - Gmail

---

## 🚀 Setup Guide

### Step 1 — Import the Workflow
Download `Summary_Sender_Automation.json` and import it into your n8n instance via **Workflows → Import from File**.

### Step 2 — Connect Your Credentials
Replace the placeholder credentials in these nodes:
- `Google Sheets Trigger` → connect your Google Sheets Trigger OAuth2 account
- `Basic LLM Chain / Groq Chat Model` → add your Groq API key
- `Send a Message` → connect your Gmail OAuth2 account
- `Append row in sheet` → connect your Google Sheets OAuth2 account

### Step 3 — Update Sheet References
In the **Google Sheets Trigger** node, point the `documentId` to your own retail dataset spreadsheet. In the **Append row in sheet** node, point to your own logging spreadsheet.

### Step 4 — Update the Recipient Email
In the **Send a Message** node, replace the `sendTo` field with your desired recipient email address.

### Step 5 — Activate
Toggle the workflow to **Active**. It will begin polling your spreadsheet every minute.

---

## 📊 Input Data Schema

The workflow reads these columns from your Google Sheet:

| Column | Description |
|--------|-------------|
| `Description` | Product name / description |
| `Quantity` | Units ordered |
| `UnitPrice` | Price per unit |
| `Country` | Country of the order |

---

## 🔍 How the LLM Prompt Works

The prompt sent to LLaMA 3.3 is dynamically constructed from the row data:

```
Write an email containing the summary of {Description} {Quantity} {UnitPrice} {Country}
Create it in HTML format and make it concise.
```

The model returns a clean, formatted HTML email body that is passed directly to Gmail.

---

## 💡 Potential Improvements

Here are some ideas to extend this workflow further:

- **Add error handling** — use n8n's error workflow feature to catch and alert on failures
- **Batch processing** — instead of emailing every single row, aggregate rows over a time window and send a single daily digest
- **Richer prompt engineering** — include currency formatting, order totals, or trend comparisons in the LLM prompt
- **Conditional routing** — only email if `Quantity` exceeds a threshold, filtering out small orders
- **Slack/Teams notification** — add a parallel branch to also ping a Slack channel
- **Deduplication** — track processed row IDs so re-runs don't send duplicate emails

---

## 📁 Repository Structure

```
📂 n8n-product-summary-sender
├── 📄 README.md                        ← You are here
├── 📄 Summary_Sender_Automation.json   ← n8n workflow export
└── 📄 WORKFLOW_PREVIEW.png             ← Screenshot of the workflow canvas (optional)
```

---

## 🤝 Contributing

Feel free to fork this repo, improve the workflow, and open a pull request! Ideas for new features, better prompts, or additional integrations are very welcome.

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙋 Author

Built with ❤️ using n8n, Groq, and Google Workspace.  
*First automation project — feedback and suggestions welcome!*
