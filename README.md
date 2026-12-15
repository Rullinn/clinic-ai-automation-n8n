# AI assistant and automations for a medical clinic (n8n)

A set of n8n workflows for a fictional clinic "Halmed": a Telegram bot, appointment booking, feedback alerts, a monitoring API, and a **RAG agent** that answers patients' questions from the clinic's own documents.

University project. All workflows ran end-to-end locally (self-hosted n8n, Ollama, Qdrant).

| Telegram bot | Low rating alert for staff |
|---|---|
| ![Bot welcome menu](images/bot-welcome.jpg) | ![Feedback alert in Telegram](images/review-alert.jpg) |

## Workflows

| # | Workflow | Stack |
|---|---|---|
| 01 | **Telegram bot** — clinic menu, routing user commands | Telegram Trigger, Switch |
| 02 | **Patient feedback → Telegram** — new reviews in a sheet are pushed to staff | Google Sheets Trigger, Telegram |
| 03 | **Appointments** — booking from a sheet saved to MongoDB and added to Google Calendar | Google Sheets, MongoDB, Google Calendar |
| 04 | **Monitoring API** — webhook endpoint aggregating data for a Grafana dashboard | Webhook, MongoDB, Code (JS) |
| 05 | **RAG agent** — virtual clinic administrator in Telegram and web chat | see below |

**Appointments:** Google Sheets → data mapping → MongoDB → Google Calendar event

![Appointments workflow](images/mongodb-calendar-workflow.jpg)

**Monitoring:** two webhook endpoints feed a Grafana dashboard (average satisfaction score, doctor popularity)

![Monitoring architecture](images/monitoring-architecture.jpg)
![Grafana dashboard](images/grafana-dashboard.jpg)

## RAG agent

```
Ingestion:  upload form (PDF/DOCX/TXT/XLSX) → per-file routing → XLSX schedule → text
            → recursive splitter (600 / 120 overlap) → bge-m3 embeddings (Ollama) → Qdrant

Answering:  Telegram / chat → AI agent (tool: clinic_knowledge_base = Qdrant retriever)
            → local LLM qwen3:4b-instruct (Ollama), fallback Gemini 2.5 Flash
            → window memory (10 messages per user) → reply
```

- **Grounded answers:** the agent must call the knowledge-base tool and answer only from retrieved fragments; if nothing is found, it says so and suggests calling the clinic instead of guessing.
- **Local-first:** embeddings and the main model run locally (no patient questions leave the machine); a cloud model is used only as a fallback.
- **Structured data → text:** the doctors' schedule (XLSX) is converted into plain sentences before embedding so that retrieval works on tables too.
- Temperature 0.2, `<think>` blocks stripped from the output, per-user session memory.

| Architecture | Answers in Telegram after the knowledge base was updated |
|---|---|
| ![RAG architecture](images/rag-architecture.jpg) | ![RAG answers in Telegram](images/rag-telegram-answers.jpg) |

When a question isn't covered by the documents, the agent says so and points to the reception desk instead of inventing an answer. After a new document is uploaded, the same question gets the updated facts.

## Run it

1. Self-hosted n8n, Ollama (`bge-m3`, `qwen3:4b-instruct`), Qdrant (`localhost:6333`).
2. Import JSON files from `workflows/` into n8n.
3. Create your own credentials (Telegram bot, Google, MongoDB, Qdrant, Ollama, Gemini) and replace `YOUR_ID` / `YOUR_CHAT_ID` placeholders. Credentials and IDs are removed from this repository.
