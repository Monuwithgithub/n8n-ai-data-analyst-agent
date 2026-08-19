# 🤖 AI Data Analyst Agent (n8n + OpenAI + Google Sheets + Gmail)

An autonomous AI Data Analyst Agent created using **n8n Cloud**. The agent connects to OpenAI's LLM, retrieves raw sales data from Google Sheets, performs custom analytics (such as unique customer counting per city), and emails structured insights via Gmail.

## 📁 Workflow Architecture & Output Demo

### n8n Canvas Architecture
![Workflow Canvas](./architecture.png.png)

### Automated Email Output (Gmail)
![Email Analysis Output](./email-output.png.png)

## 🌟 Key Capabilities
- **Autonomous Tool Execution:** Decides when to read from Google Sheets vs. sending emails based on user prompts.
- **Data Analytics:** Aggregates, cleans, and counts metrics from spreadsheet rows on demand.
- **Email Automation:** Formats insights into clean bulleted summaries and delivers them via Gmail.
- **Conversation Context:** Uses `Simple Memory` to preserve multi-turn chat history.

## 🛠️ Built With
- **n8n Cloud** (Workflow Orchestration)
- **OpenAI GPT** (Agent Brain)
- **Google Sheets API** (Data Retrieval)
- **Gmail API** (Report Delivery)

## 📥 How to Import & Run
1. Download `workflow.json` from this repository.
2. In n8n, click **Import from File** in your canvas menu.
3. Re-authenticate your **OpenAI**, **Google Sheets**, and **Gmail** credentials.
4. Set the workflow to **Publish/Active**.
