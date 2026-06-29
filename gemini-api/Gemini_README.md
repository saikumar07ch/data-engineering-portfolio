# Gemini API - Data Engineering Assistant

Hands-on usage of Google's Gemini API for data engineering use cases.

## What it covers

- Connecting to Gemini API using the `google-genai` SDK
- Single-turn API calls for data engineering questions
- Multi-turn conversations with context memory
- Structured JSON output for pipeline configuration
- Real-world GCP scenarios (Pub/Sub to BigQuery, error handling, monitoring)

## How to run

1. Get a free Gemini API key at https://aistudio.google.com/apikey
2. Open the notebook in Google Colab
3. Store your key using Colab Secrets (key icon in sidebar) as `GEMINI_API_KEY`
4. Run all cells

## Key concepts

- **API key security** — never hardcode keys; use environment variables or Colab Secrets
- **Model selection** — Flash for speed/cost, Pro for complex reasoning
- **Multi-turn context** — `client.chats.create()` maintains conversation history
- **Structured output** — prompting for JSON enables downstream automation

## Real-world applications

- Auto-generate data dictionaries and pipeline documentation
- Classify or score data records in real-time pipelines
- Generate SQL, Cypher or Dataflow pipeline code
- Analyse pipeline errors and suggest fixes
