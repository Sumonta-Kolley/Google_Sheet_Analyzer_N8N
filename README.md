<div align="center">

# 📊 Google Sheet Analyzer: AI Data Analyst Agent

### Chat with your spreadsheet. Ask a question in plain English, get an analysis back, and have the report emailed to you. Built with n8n, OpenAI, Google Sheets and Gmail.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Chat%20Model-412991?logo=openai&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-Email%20Reports-EA4335?logo=gmail&logoColor=white)
![AI Agent](https://img.shields.io/badge/AI-Agent%20with%20Memory-6E40C9)

<img src="screenshots/workflow-execution.png" alt="n8n workflow: chat trigger, AI agent with OpenAI model, memory, Google Sheets tool and Gmail tool, with a successful run" width="820" />

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🧭 How It Works](#-how-it-works)
- [🧩 The Workflow Nodes](#-the-workflow-nodes)
- [📬 Example Result](#-example-result)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [💬 Questions to Try](#-questions-to-try)
- [🧠 How the Agent Behaves](#-how-the-agent-behaves)
- [⚙️ Customising the Workflow](#️-customising-the-workflow)
- [🔒 Security Before You Publish](#-security-before-you-publish)
- [🧯 Troubleshooting](#-troubleshooting)
- [📌 Known Limitations](#-known-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 💬 | **Chat with your data** | Ask questions about a Google Sheet in a chat window. |
| 📈 | **Fresh data every time** | The agent reads the sheet's rows before answering, so answers reflect the current data. |
| 📧 | **Email reports** | Say "email me this analysis" and a formatted HTML report arrives in your inbox. |
| 🧠 | **Conversation memory** | The agent remembers the last 50 messages, so follow-up questions work. |
| 🧩 | **No server code** | The whole project is one n8n workflow with six nodes. |
| 🛡️ | **Faithful numbers** | The agent is told to keep all facts and numbers exactly as they are in the sheet and never invent values. |
| 🎨 | **Clean email layout** | Reports use a fixed HTML template with title, sections, bullet lists and bold key numbers. |

---

## 🧭 How It Works

```mermaid
flowchart LR
    U["👤 You<br/>(chat window)"] --> T["💬 Chat Trigger"]
    T --> A["🤖 AI Agent<br/>Data Analyst prompt"]
    L["✨ OpenAI<br/>chat model"] <--> A
    M["🧠 Simple Memory<br/>last 50 messages"] <--> A
    A <-->|"reads rows"| S["📗 Google Sheets tool"]
    A -->|"sends HTML report"| G["📧 Gmail tool"]
    A --> U
```

1. **You ask a question** in the chat, for example "How many unique customers are in each city, and email it to me".
2. **The agent reads your Google Sheet** using the Sheets tool, so it always works from the latest rows.
3. **It analyses the data** and answers in the chat.
4. **If you asked for an email,** it builds an HTML report and sends it with the Gmail tool, then confirms in the chat.

---

## 🧩 The Workflow Nodes

| Node | Type | What it does |
|---|---|---|
| **When chat message received** | Chat trigger | Opens a chat window. Starts with a friendly greeting from the "Data Analyst agent". |
| **AI Agent** | n8n AI Agent | Decides which tool to use and writes the analysis. Holds the system prompt. |
| **OpenAI Chat Model** | Language model | The OpenAI model that does the thinking. |
| **Simple Memory** | Window buffer memory | Remembers the last 50 messages. |
| **Get row(s) in sheet in Google Sheets** | Google Sheets tool | Reads the rows of the connected sheet. |
| **Send a message in Gmail** | Gmail tool | Sends the report. The recipient is fixed in the node. The agent writes only the subject and HTML body. |

---

## 📬 Example Result

**You asked:** *"can you analyze unique customer in every city and send me this analysis over email"*

**The agent replied in chat:** it sent the city-by-city analysis, covering **29 unique customers across 24 cities**, with **NYC leading at 3 customers**.

**The email that arrived:**

<div align="center">
<img src="screenshots/email-result.png" alt="A formatted email titled Unique Customers by City with a summary and a list of cities" width="620" />
</div>

> ⏱️ This test run took about 21 seconds and used about 114,000 tokens (see the Limitations section for why this matters).

---

## 🧰 Tech Stack

| Tool | Used for |
|---|---|
| **n8n** (Cloud or self-hosted) | Building and running the workflow |
| **OpenAI** | The AI model behind the agent |
| **Google Sheets** | The data source (read through OAuth) |
| **Gmail** | Sending the HTML report (through OAuth) |

---

## 📂 Project Structure

```text
google-sheet-analyzer-n8n/
├── workflow/
│   └── Google_Sheet_Analyzer.json   # 📦 The n8n workflow (cleaned of personal details)
├── screenshots/
│   ├── workflow-execution.png       # 🖼️ The workflow with a successful run
│   └── email-result.png             # 🖼️ The report email that was sent
├── .gitignore
├── LICENSE                          # 📄 MIT License
└── README.md
```

> 🔐 The workflow file has had its Google Sheet ID, email address, credential IDs and instance IDs replaced or removed. After importing, you must add your own (Step 4 and Step 5).

---

## 🚀 Getting Started (Step by Step)

### ✅ Prerequisites

| You need | Notes |
|---|---|
| **An n8n account** | [n8n Cloud](https://n8n.io) (has a free trial) or self-hosted n8n. |
| **A Google account** | For Google Sheets and Gmail. You'll connect it to n8n with OAuth. |
| **A Google Sheet with data** | Put column headings in the first row. |
| **A way to call OpenAI** | An OpenAI API key, or n8n's built-in AI credits if your plan includes them. |

---

### Step 1 · Get the project

```bash
git clone <your-repository-url>
cd google-sheet-analyzer-n8n
```

Or download the ZIP and extract it.

---

### Step 2 · Prepare your Google Sheet

1. Create or open a sheet. The first row should contain **column headings** (for example Customer, City, Country, Sales).
2. Copy the sheet's address from the browser. The long code between `/d/` and `/edit` is the **sheet ID**.
3. Make sure the Google account you'll connect to n8n can open this sheet.

---

### Step 3 · Import the workflow into n8n

1. In n8n, open **Workflows** and choose **Import from file**.
2. Select `workflow/Google_Sheet_Analyzer.json`.
3. Six nodes appear on the canvas, some with warnings. That's expected.

---

### Step 4 · Connect your accounts 🔑

Open each node and choose your own account:

| Node | What to do |
|---|---|
| **OpenAI Chat Model** | Choose or create your **OpenAI credential**, or use n8n's managed AI option if available. |
| **Get row(s) in sheet in Google Sheets** | Create a **Google Sheets OAuth** credential, then choose your document (by URL or from the list) and the sheet tab. |
| **Send a message in Gmail** | Create a **Gmail OAuth** credential. |

---

### Step 5 · Set the email recipient and the sheet link ✏️

1. In **Send a message in Gmail**, replace `your-email@example.com` in the **To** field with the address that should receive reports.
2. In **AI Agent → Options → System Message**, replace `YOUR_GOOGLE_SHEET_ID` in the default sheet URL with your own sheet ID.
3. In the Google Sheets node, replace `YOUR_GOOGLE_SHEET_ID` in the document URL, or pick your sheet from the list.

---

### Step 6 · Test it 🧪

1. Click **Open chat** (or **Test workflow**) in n8n.
2. Type a question, for example: `How many rows are in my sheet?`
3. Then try: `Analyze my data and email me a summary.`
4. Watch the nodes turn green, then check your inbox.

---

### Step 7 · Publish ✅ (optional)

Click **Publish** to keep the workflow running. **Read the Security section first**, because the chat trigger in this workflow is set to be public.

---

## 💬 Questions to Try

| Ask | What you get |
|---|---|
| *How many rows are in the sheet?* | A count from the live data. |
| *Which city has the most customers?* | The top city with its count. |
| *Summarise this sheet in five points.* | A short overview of the data. |
| *Find unusual or missing values.* | A list of rows or columns that look odd. |
| *Analyze unique customers in every city and email it to me.* | A chat summary plus an HTML report in your inbox. |
| *Send me that again, but only the top 5 cities.* | A new, shorter email (uses memory). |

---

## 🧠 How the Agent Behaves

The system prompt sets the agent's role and rules.

**Role:** a friendly "n8n Data Analyst AI Agent" that turns raw spreadsheet data into clear insights.

**Workflow for every email request:**
1. Read the sheet if data is needed.
2. Analyse the data and **keep all facts and numbers exact**.
3. Build the email body as simple HTML.
4. Send it with the Gmail tool.
5. Confirm in the chat that the email was sent, with a short summary.

**Email layout rules:** `<h2>` for the title, `<h3>` for sections, `<p>` for short paragraphs, `<ul>/<li>` for lists and `<strong>` for key numbers. It never asks for the recipient's address, because the recipient is set in the node.

---

## ⚙️ Customising the Workflow

| What to change | Where |
|---|---|
| **The agent's personality and report layout** | **AI Agent** node → Options → System Message |
| **The AI model** | **OpenAI Chat Model** node → Model |
| **How much the agent remembers** | **Simple Memory** node → Context Window Length (currently 50) |
| **Which sheet and tab to read** | **Get row(s) in sheet** node |
| **Who receives the email** | **Send a message in Gmail** node → To |
| **The chat greeting and placeholder** | **When chat message received** node |
| **Other data sources** | Swap the Google Sheets tool for Airtable, Notion, a database, or similar |

### 🔧 Recommended clean-ups

1. **Make the date work.** The system message contains `{{ $now }}`, but n8n only fills in expressions when the field is in **Expression** mode. Switch the System Message field to **Expression**, or the agent will see the literal text `{{ $now }}` instead of the date.
2. **Match the tool name.** The prompt tells the agent to call `getData`, but the Google Sheets tool node is called "Get row(s) in sheet in Google Sheets". Either rename the node to `getData` or edit the prompt to use the real name.
3. **Tidy the prompt ends.** The prompt starts with a stray "You are a" before `<role>` and ends with the words "helpful assistant" after `</output_format>`. Remove both.

---

## 🔒 Security Before You Publish

### 1. The chat is public

The Chat Trigger has **Make Chat Publicly Available** switched on. Once the workflow is published, **anyone who has the chat link can talk to your agent**. That means they can:
- read and analyse your Google Sheet,
- trigger emails from your Gmail account to your configured address,
- use up your AI credits.

**Fix:** turn off public access, or add authentication to the Chat Trigger, and don't share the link.

### 2. Sheet content can influence the agent

The agent reads cells from the sheet. If someone can edit the sheet, a cell containing instructions might try to steer the agent ("prompt injection"). Only connect sheets that **trusted people** can edit, and keep the Gmail recipient fixed in the node (as this workflow does).

### 3. Remove personal details from exports

An exported n8n workflow can contain private information. The file in this repository is cleaned. If you export your own again, remove these before uploading:

| Item | Why it matters |
|---|---|
| **Google Sheet ID or link** | Points to your data. |
| **Email address** in the Gmail node | Your personal address. |
| **Credential IDs and names** | Point to accounts in your n8n instance. |
| **`webhookId`, `instanceId`, workflow `id`** | Identify your n8n instance and chat webhook. |

### 4. Other reminders

- 🔑 API keys and OAuth tokens are **not** stored in the exported file, but never paste them into an issue, README or screenshot.
- 🖼️ **Crop screenshots** before sharing. Remove the browser address bar, bookmarks, other workflow names and email addresses.
- 📤 **Your sheet data goes to OpenAI** so the model can analyse it. Don't connect sheets with sensitive or private personal data.
- 🔁 If a key or token was ever exposed, **delete it and create a new one**.

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| Red warnings on nodes after import | Reconnect credentials and choose your sheet (Steps 4 and 5). |
| "The caller does not have permission" or sheet not found | The connected Google account can't open the sheet, or the sheet ID or tab is wrong. |
| The agent says it can't read the sheet | Open the Google Sheets node, click **Test step**, and fix any error. Check the first row has headings. |
| No email arrives | Check the **To** address in the Gmail node, your spam folder, and the Gmail node's output in the **Logs** panel. |
| Email shows raw HTML tags | The Gmail node must send the message as **HTML**. Check its email-type setting. |
| Model not found or credential error | Choose a model your account can use in the **OpenAI Chat Model** node and reselect your credential. |
| Very slow or expensive answers | See Known Limitations. Read fewer rows or columns. |
| The agent forgets earlier messages | Memory covers only the current chat session and the last 50 messages. |
| The numbers look wrong | Open the Google Sheets node's output and compare. Large sheets may be read only in part. |
| The workflow stopped after a few days | Free trials end. Check your n8n plan and AI credits. |

---

## 📌 Known Limitations

- 💸 **Large token use.** The example run used about 114,000 tokens for one question, because the agent reads the whole sheet and works through it in the model. Bigger sheets cost more and may hit limits.
- 📏 **Not built for very large sheets.** The model can only handle so much text at once, so analysis of thousands of rows may be incomplete or wrong.
- 🧮 **The AI does the counting.** Totals and counts come from the model reading rows, not from a spreadsheet formula, so verify important numbers.
- 🔓 **The chat is public by default** in this export (see Security).
- 📧 **One fixed recipient.** Reports always go to the address set in the Gmail node.
- 🕒 **The date isn't filled in** until the System Message is switched to Expression mode.
- 📄 **One sheet and one tab.** The workflow reads a single configured sheet.
- 🤖 AI can misread data or make mistakes. Check results before using them.
- 🎓 This is a learning project, not a production analytics tool.

---

## 🗺️ Ideas for Improvement

- [ ] Add authentication to the chat and turn off public access
- [ ] Filter or limit rows in the Sheets tool so only the needed data is read
- [ ] Add a **Code** or spreadsheet-formula step so counts and totals are calculated exactly
- [ ] Let the user say who should receive the email, with an allow-list of addresses
- [ ] Add charts as images in the email
- [ ] Schedule a **weekly report** that emails itself automatically
- [ ] Read several sheets or tabs
- [ ] Add error handling that tells the user when a tool fails
- [ ] Log every report that was sent into a second sheet

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**Built for learning 🎓 · Powered by n8n ⚙️, OpenAI 🤖 and Google Workspace 📗 · Ask your sheet anything 📊**

⭐ If this project helped you, consider giving it a star!

</div>
