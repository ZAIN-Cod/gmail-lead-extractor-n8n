# Gmail Lead Extractor (n8n Automation)

An n8n workflow that automatically reads incoming Gmail messages, uses an LLM to extract structured lead information, and logs it into Google Sheets — turning unstructured customer emails into a clean, actionable leads sheet.

## What it does

1. **Gmail Trigger** — polls the inbox every minute for new emails.
2. **Basic LLM Chain (Groq — Llama 3.3 70B)** — reads the email body and extracts:
   - Name
   - Product
   - Quantity
   - Budget
   - Phone number
3. **Code Node** — cleans the LLM's raw output (strips markdown/code fences) and parses it into valid JSON.
4. **Google Sheets** — appends the extracted lead as a new row.

## Tech Stack

- **n8n** (workflow orchestration)
- **Groq API** (Llama 3.3 70B Versatile) — fast, low-cost LLM inference
- **Gmail API** (OAuth2)
- **Google Sheets API** (OAuth2)

## Use Case

Built for small businesses that receive product/service inquiries over email and want leads automatically captured into a spreadsheet — no manual copy-pasting, no missed inquiries.

## Setup

1. Import `firstgmail-project.json` into your n8n instance.
2. Configure credentials for:
   - **Gmail OAuth2** (trigger + read access)
   - **Groq API** (get a free key at [console.groq.com](https://console.groq.com))
   - **Google Sheets OAuth2**
3. Update the **Google Sheets** node with your own Spreadsheet ID and sheet name.
4. Activate the workflow.

## Notes

- The LLM prompt is written to return **strict JSON only**, making parsing reliable.
- Missing fields are returned as empty strings rather than causing errors.
- Polling interval is set to every minute — adjust based on expected email volume and API rate limits.
