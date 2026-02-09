# Construction Document NLP Analyzer

An AI-powered NLP pipeline built with n8n that automatically analyzes construction documents — extracting structured data, generating summaries, and flagging risks.

## 🎯 Overview

This tool transforms unstructured construction documents into actionable, structured information. It supports three document types:

| Document Type | Fields Extracted | Example Use Case |
|---------------|------------------|------------------|
| **Contract** | 13 fields | Parties, dates, value, payment terms, retention, governing law |
| **RFI** | 14 fields | Submitter, deadline, cost/schedule impact, referenced documents |
| **Inspection Report** | 15 fields | Compliance status, defects, corrective actions, safety observations |

## 🧠 NLP Concepts Applied

- **Text Classification** — Automatically identifies document type (Contract/RFI/Inspection)
- **Named Entity Recognition (NER)** — Extracts parties, dates, monetary values, locations
- **Information Extraction** — Converts narrative text into structured tables
- **Summarization (NLG)** — Generates concise summaries under 200 words
- **Risk/Sentiment Scoring** — Classifies risks as HIGH/MEDIUM/LOW

## 🛠️ How to Use

### Option 1: Import into your own n8n instance

1. Download `Construction Document NLP Analyzer.json` from this repository
2. Open n8n → Click **Add workflow** → **Import from file**
3. Configure the **OpenAI Chat Model** node with your API key
4. Activate the workflow and use the **Chat** interface

### Option 2: Test with any document

Paste any construction contract, RFI, or inspection report into the chat. The tool will:
1. Classify the document type
2. Extract all relevant fields into a structured table
3. Generate a professional summary
4. Identify and flag risks by severity

## 📊 Sample Output

**Input:** Unstructured contract text  
**Output:**
- ✅ Document Classification (Contract — High confidence)
- ✅ Structured extraction table (13 fields)
- ✅ Risk register with severity ratings (HIGH/MEDIUM/LOW)
- ✅ Professional summary (under 200 words)
- ✅ Risk alert with recommended actions

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Construction Document NLP Analyzer.json` | n8n workflow file (import directly into n8n) |
| `README.md` | This documentation |

## 🎓 Academic Context

This project was developed as part of the **MAICEN Program** (Master's in AI for Architecture & Construction) at **Zigurat Institute of Technology**.

**Module:** M4U2 — NLP and Prompt Engineering  
**Assignment:** Individual Assignment Part 1  
**Student:** Mohamad

## 📝 License

This project is shared for educational purposes.
