# Olive & Flame AI Restaurant Support & RAG Pipeline

An end-to-end **n8n** system that ingests restaurant menu PDFs from Google Drive into a Supabase pgvector knowledge base and serves customers on Telegram with a routed, tool-calling AI agent.

## Demo

[▶ Watch the demo video](assets/demo.mp4)

## Workflows

### 1. Menu Uploader ([menu-uploader.json](workflows/menu-uploader.json))
![Menu uploader](assets/menu-uploader.png)

`Google Drive Trigger` → `Set File ID` → `Download Menu File` → `Extract from PDF` → `Supabase Vector Store (insert)`, with `Gemini Embeddings` and a `Recursive Character Text Splitter (500/50)`.

Chunks are stored in the `documents` table with `file_id`, `file_name` and `source: "menu_drive"` metadata.

### 2. Support Bot ([support-bot.json](workflows/support-bot.json))
![Support bot](assets/support-bot.png)

`Telegram Trigger` → `Router LLM Chain + Structured Output Parser` → `Switch` → `Questions / Orders / General prompt` → `AI Agent (Gemini + Memory + Tools)` → `Telegram Reply`

The router classifies each message as `questions_expert`, `orders_expert` or `generalist` (up to 3 tries). Memory keeps a window of 10 per `chat.id`.

## Agent Tools
All three routes share one agent, so every tool is available to each; the role prompt guides which are used.

| Tool | Purpose |
|---|---|
| `restaurant_knowledge_base` | Retrieval over the `documents` table |
| `generate_order_id` | Random 4-digit order ID (uniqueness is not checked) |
| `orders_sheet_read_tool` | Look up an order by `Order ID` |
| `orders_sheet_write_tool` | Add a new order with status `In Kitchen` |
| `orders_sheet_cancel_tool` | Set status to `Cancelled` |

## Tech Stack
n8n · Google Gemini (`gemini-3.5-flash-lite` + embeddings) · Supabase · Google Drive · Google Sheets · Telegram Bot API

## Setup
1. Import both JSON files into n8n.
2. Add credentials: Google Drive, Google Sheets, Supabase, Google Gemini, Telegram.
3. Replace every `REPLACE_WITH_YOUR_ID` with your Drive folder, menu file and Sheet IDs.
4. Create the Supabase `documents` table and `match_documents` function, matching the Gemini embedding dimensions.
5. Give `Sheet1` these columns: `Time`, `Item`, `Price`, `Order ID`, `Name`, `Phone Number`, `Address`, `Status`.
6. Activate both workflows.

## Known Limitations
- The uploader always downloads one fixed file, not the newly added one. For dynamic ingestion, set the download node's File ID to `{{ $json.file_id }}`.
- Re-running the uploader inserts duplicate chunks.
- The general prompt is minimal.
