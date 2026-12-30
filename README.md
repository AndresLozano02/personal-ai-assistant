# Personal AI Assistant (Telegram + WhatsApp)

A multi-agent assistant (called Felipe) built in n8n. I talk to it on Telegram (text, voice notes or photos) and it handles reminders, notes, calendar, email drafts, expenses and WhatsApp messages.

## Problem

Small daily tasks are spread across many apps. I wanted one chat that understands a plain request and sends it to the right tool, with guard rails around messaging other people.

## How it works

```mermaid
flowchart LR
  TG[Telegram: text, voice, photo] --> R[Router agent]
  R --> RT[Reminders and tasks]
  R --> NK[Notes and knowledge]
  R --> CA[Calendar]
  R --> EM[Email drafts]
  R --> FI[Finance]
  R --> WC[Web and weather]
  R --> RS[Restaurants]
  R --> AU[Automations]
  R --> CO[Contacts and outreach]
  CO -->|send now| AP{Approval on Telegram}
  AP --> TW[WhatsApp via Twilio]
  CO -->|scheduled| TW
  IN[Incoming WhatsApp] --> CR[Contact responder agent]
  CR --> TW
  CR --> NT[Notify / escalate to me]
```

- **Router + sub-agents.** A router agent delegates to specialised sub-workflows, each with its own prompt and tools.
- **Access control.** Only Telegram users listed in a data table can use the bot, and repeated updates are ignored.
- **Voice and images.** Voice notes are transcribed with Whisper; photos (receipts, for example) are read with Claude.
- **WhatsApp with guard rails.** When I ask it to send a message right away, it asks for approval on Telegram first. Scheduled messages and automatic replies go out without that step. Incoming messages from known contacts are answered by a responder agent that notifies me and escalates money, scheduling and commitments. Unknown numbers get no reply.
- **24-hour window.** If a contact is outside WhatsApp's window, it sends an approved template and queues the real message until they answer.
- **Scheduled jobs.** Morning agenda, unread email digest, reminders, scheduled sends and follow-ups.
- **Cost tracking and errors.** Model usage is logged to a data table and failures are reported to Telegram.

Current limits: the automations agent only stores rules (it does not run them yet), and invoice records do not generate a PDF.

The assistant's prompts are written in Spanish.

## Tools

n8n, n8n Data Tables, LLM agents (DeepSeek via Fireworks, Claude), OpenAI Whisper, Telegram Bot API, Twilio WhatsApp, Gmail, Google Calendar, Firecrawl, Open-Meteo, OpenTable data via Parse.

## Setup

1. Import the files in `workflows/` into n8n.
2. Create the data tables: `pa_users`, `pa_conversations`, `pa_contacts`, `pa_wa_messages`, `pa_outbox_messages`, `pa_message_templates`, `pa_reminders`, `pa_tasks`, `pa_lists`, `pa_notes`, `pa_documents`, `pa_projects`, `pa_expenses`, `pa_payments`, `pa_invoices`, `pa_automations`, `pa_api_usage`. Column names are visible in each Data Table node.
3. Replace every `ID_OF: <workflow name>` value by selecting that workflow in the node.
4. Replace the `YOUR_...` placeholders and the sample phone numbers.
5. Add your own credentials. None are included in this repository.

These are sanitized exports: credentials, IDs, hosts, phone numbers and real names were removed or replaced, and a few personal shortcuts were left out.
