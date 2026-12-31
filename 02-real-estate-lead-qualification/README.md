# Real Estate Lead Qualification Agent

A conversational **n8n** workflow that qualifies real estate leads on Telegram, scores them internally without showing the score, logs confirmed answers to Google Sheets and routes the follow-up.

## Demo

[▶ Watch the demo video](assets/demo.mp4)

## Workflow ([lead-qualification-agent.json](workflows/lead-qualification-agent.json))
![Workflow](assets/workflow.png)

`Telegram Trigger` → `If (allowed chat.id)` → `AI Agent (Gemini + Memory + Sheets tool)` → `Telegram Reply`

## How It Works
1. Only the allowed `chat.id` passes the `If` node.
2. The agent collects missing details one at a time: property type, buy or rent, new or resale, first purchase, timeline, budget, name, email and phone.
3. It summarizes the answers, asks for confirmation, then appends a row to the sheet.
4. Scores of 80 or above are asked for their availability; lower scores are told a team agent will follow up.

## Tech Stack
n8n · Google Gemini (`gemini-3.5-flash-lite`) · Buffer Window Memory (15) · Google Sheets · Telegram Bot API

## Setup
1. Import the JSON into n8n.
2. Add credentials: Telegram, Google Gemini, Google Sheets.
3. Set your own `chat.id` in the `If` node (it is `0` here) and your Sheet ID.
4. Give `Sheet1` these headers: `Property Type`, `Buy or Rent`, `New or Resale`, `First Property Purchase`, `Timeline`, `Budget Range`, `Name `, `Email`, `Score ` (two have a trailing space).
5. Activate the workflow.

## Known Limitations
- The phone number is collected but not saved: the sheet tool has no `Phone Number` column.
- The prompt names tools (`sheet_save_lead`, `google_sheet_data`) that differ from the actual node name.
- The maximum score in the prompt's table is 90; its example also adds a "No loan" item that is not in the table.
- The LLM computes the score; a Code node would make it deterministic.
