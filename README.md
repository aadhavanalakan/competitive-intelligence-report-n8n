# Competitive Intelligence Report

An [n8n](https://n8n.io) workflow that, given a company name, website, and industry, researches the company and up to three of its direct competitors, compiles a side-by-side competitive intelligence report, renders it as a polished PDF, and emails it out.

This repository contains the exported workflow (`Competitive Intelligence Report 6.19.2026.json`) so it can be version-controlled and re-imported into any n8n instance.

## How it works

```
Form submission
      │
      ▼
Workflow Configuration  (captures Company Name, Website, Industry)
      │
      ▼
AI Agent – Find Competitors  ──┬── Anthropic Chat Model   (reasoning)
      │                        ├── Simple Memory          (avoid duplicates)
      │                        ├── Perplexity Tool        (web research)
      │                        └── Google Sheets Tool     (store results, one row per company)
      ▼
Wait – Rate Limit Buffer
      │
      ▼
AI Agent – Generate Competitive Report  ── Anthropic Chat Model
      │     (produces TWO HTML docs: a rich PDF version + an email-safe version)
      ▼
Split Outputs
      │
      ▼
HTML → PDF  (PDFShift HTTP request)
      │
      ▼
Gmail – Send Competitive Report  (PDF attachment + HTML email body)
```

### Step by step

1. **On form submission** – A built-in n8n form collects the **Company Name**, **Company Website**, and **Industry** (dropdown).
2. **Workflow Configuration** – Normalizes the form fields into `companyName`, `companyWebsite`, and `industry`.
3. **AI Agent – Find Competitors** – A competitive-intelligence research agent that:
   - Researches the subject company with one Perplexity call, then stores it as row 1 in Google Sheets.
   - Finds up to 3 direct competitors and researches/stores each one (research one, store one).
   - Writes a consistent set of fields per company (description, products, HQ, size, differentiators, revenue, employees, net income, margins, debt, etc.), using `"N/A"` when a value is unknown.
   - Uses a memory buffer to avoid duplicating companies already stored in the session.
4. **Wait – Rate Limit Buffer** – A short delay to stay within API rate limits before the second agent runs.
5. **AI Agent – Generate Competitive Report** – A strategy analyst that turns the research into **two complete HTML documents** separated by a delimiter: a rich version (for PDF) and an email-safe version (for the email body).
6. **Split Outputs** – Separates the two HTML documents.
7. **HTML → PDF (PDFShift)** – Converts the rich HTML into a PDF via the PDFShift API.
8. **Gmail – Send Competitive Report** – Emails the report with the PDF attached and the email-safe HTML as the body.

## Requirements

To run this workflow you need an n8n instance (self-hosted or cloud) and credentials for the following services:

| Service | Used for |
| --- | --- |
| **Anthropic** | LLM reasoning for both AI agents |
| **Perplexity** | Web research on companies and competitors |
| **Google Sheets** (OAuth2) | Storing the researched company data |
| **PDFShift** | Rendering the HTML report to PDF |
| **Gmail** (OAuth2) | Sending the final report |

## Importing the workflow

1. In n8n, go to **Workflows → Import from File** and select `Competitive Intelligence Report 6.19.2026.json`.
2. Open each node that shows a credential warning and connect it to your own credentials for the services above.
3. Point the **Google Sheets Tool** node at a spreadsheet you control.
4. Activate the workflow and open the form trigger URL to run it.

## A note on credentials / secrets

The exported JSON references credentials only by n8n's internal **credential ID and name** (for example, `"Anthropic account"`). It contains **no API keys, tokens, or passwords** — those stay inside your own n8n instance. When you import the workflow you must re-link each node to your own credentials.

## Files

- `Competitive Intelligence Report 6.19.2026.json` — the exported n8n workflow.
- `CompassAI_Week3_Project.docx` — accompanying project write-up.

---

*Built with n8n.*
