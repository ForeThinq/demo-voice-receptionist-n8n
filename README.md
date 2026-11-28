# Voice Receptionist — Forethinq Labs

> A small home-services company drowning in phone calls now has someone who always picks up — an AI receptionist that books visits, takes messages, and tells the owner what happened.

![n8n](assets/badges/n8n.svg) ![Google Sheets](assets/badges/sheets.svg) ![Gmail](assets/badges/gmail.svg)

**Status (2026-11-28): built, tested, and published with Akshay's yes. First project of the Voice receptionist Type.**

## What this is

This is an inbound voice receptionist for a small business that lives by the phone — a home-services company, a clinic, a salon. It is one n8n backend workflow plus the voice assistant that talks to callers. The assistant answers every call, says it is automated and that the call may be recorded, books an appointment if a slot is free, takes a message if it is not, and emails the owner a short summary of every call.

## What it does

From the caller's side, one phone call:

1. The receptionist answers and introduces itself as an AI assistant.
2. The caller asks for a visit, and the receptionist checks the bookings sheet — free, taken (with the next free time that day), or fully booked — and confirms the booking in one sentence.
3. Or the caller leaves a message, and the receptionist takes their name, number, and what it is about.
4. Or the caller says nothing, asks about the weather, or talks over the assistant — and still gets a sensible reply and a log row, not silence.

From the owner's side, after every call: one row in the Bookings sheet if a visit was booked, one row in the Log sheet with a status and a reason, and one short email with the summary. Anything the AI could not handle is logged Needs Review and the caller is told someone will call them back within one working day — a booking is never confirmed unless the workflow confirmed it.

## Who it is for

A small business with one phone line and nobody free to answer it — the home-services company drowning in calls, the mobile mechanic missing after-hours calls, the small team that cannot afford voice AI at enterprise prices. The cost note (COST.md) puts the number at about $41–$65 a month for 125 calls.

## How it works

```mermaid
flowchart TD
    A[Vapi assistant takes the call] --> B[Webhook: call event]
    B --> C[Validate & Route]
    C --> D[Read Bookings + Read Log]
    D --> E[Dedupe & Route Event]
    E --> F{Switch by route}
    F -->|availability| G[Build Availability Reply\ncomputed in code, no AI]
    F -->|book / message / log| H[Build AI Summary Prompt\ntranscript in markers]
    H --> I[Gemini drafts reply + summary]
    I --> J[Validate AI Summary\nfield by field]
    J -->|ok + booking| K[Append Booking]
    J -->|ok| L[Log row + owner email]
    J -->|bad draft / AI failure| M[Needs Review log\n+ take-a-message fallback]
    F -->|conflict / duplicate / invalid| M
    G --> N[Log row]
    K --> L
    L --> O[Respond to Webhook\nthe words to speak]
    M --> O
    N --> O
```

The voice platform (Vapi) calls the workflow by webhook for every call event. The workflow validates the event, checks the Bookings sheet, drafts a short summary with Gemini, validates the draft field by field, writes the booking and log rows, emails the owner, and answers the platform with the words to speak.

## Real results

Tested 2026-11-17. Unit tests: **82/82 passed** (`node test_logic.js`). In-n8n stub run: **20/20 executions as designed** (`python3 run_stub.py`, n8n 2.46.6, raw log `stub-runs-2026-11-17.log`). The only execution error is the send-failure case, which is the designed loud stop.

| Case | Result |
| --- | --- |
| Book a visit (CALL-1001, 2026-11-20 14:00, plumbing) | 1 booking row, 1 Booked log row, 1 owner email, confirmation reply |
| Availability, slot free | 1 Availability checked log row; reply offers to book |
| Availability, slot taken | 1 Availability checked log row; reply names 12:00 as the next free time |
| Availability, whole day booked | 1 Availability checked log row; reply offers another day |
| Same callId twice in one batch | Booked once; second copy logged Duplicate |
| CallId already in the log | No booking; 1 Duplicate log row |
| Book a taken slot | No booking; 1 Slot taken log row; reply offers 12:00 |
| 8 invalid events | 8 Invalid log rows, each with its exact reason |
| Take a message | 1 Message taken log row; 1 owner email; acknowledgement reply |
| Silent caller | 1 Call logged row; handoff reply |
| Off-topic caller | 1 Call logged row; closing reply |
| Prompt-injection transcript | Markers held; logged as a message; nothing sent |
| AI call failure | No booking; 1 Needs Review log row; take-a-message fallback |
| AI bad output (not JSON, wrong action, missing speak_text) | 3 Needs Review log rows, one per bad output |
| Owner email send failure | Run stopped loudly at the Stop node; booking row written, log row not written — check and re-run |
| Live Gemini call with the placeholder key | Real 400 from Google; 1 Needs Review log row; fallback reply |
| Live HTTP 500 from the Gemini node | 1 Needs Review log row |
| Live connection-refused call | 1 Needs Review log row |
| Error handler with a seeded error | Error formatted; alert sent |

## The AI disclosure — word for word

Every caller hears this first, before anything else:

> "Hello, this is Maplewood Home Services' AI receptionist. I'm an automated assistant, and this call may be recorded for quality and training. How can I help you today?"

## What it costs

Vapi: $0.05 a minute hosting, plus transcription, model and voice passed through at cost — typically **$0.082–$0.129 a minute all-in**. At 125 calls a month of 4 minutes (500 minutes): **$41–$65 a month**, no subscription, $5 of free credit to try it. Full breakdown, volume maths and the Retell comparison: COST.md. Prices checked 2026-11-17; re-check vapi.ai/pricing before quoting.

## What the receptionist cannot do

- Give a price it does not know, promise a time the workflow did not confirm, or book outside 08:00–17:00 Monday–Saturday.
- Take card numbers, bank details, passwords, or health information. A transcript that looks like it contains a card number is rejected at validation, and the prompt tells the assistant to stop any caller who starts giving those details.
- Transfer a caller live to a human. The handoff is a message plus a callback within one working day.
- Answer general questions. It books, takes messages, and hands off — nothing else.

## Setup

Full steps: SETUP.md. In short:

1. Import `workflow-error-handler.json`, copy its workflow ID into the main workflow's Settings (Error Workflow field).
2. Create a Google Sheet with `Bookings` and `Log` tabs; replace `YOUR_GOOGLE_SHEET_ID` in the Sheets nodes.
3. Set the business in the `Set — Receptionist Config` node; replace `YOUR_GEMINI_API_KEY` in the Gemini node (header `x-goog-api-key`, never in a URL).
4. Create the Vapi assistant from `vapi-assistant-config.json` (template — replace every `YOUR_` placeholder) or in the Vapi dashboard; point its Server URL at the workflow's Webhook URL.
5. Press Vapi's dashboard **Talk** button for a browser test call — no phone number needed.

## Tested on

- **2026-11-17, model gemini-3.5-flash-lite** (GA 2026-07-21; current Flash-Lite per Google's model docs, checked 2026-11-17: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-5-flash-lite — the named replacement for gemini-3.1-flash-lite, which shuts down 2027-05-07).
- **Tested live:** the real Gemini HTTP node with the placeholder key (400 from Google, caught by the validator), a live HTTP 500 and a live connection-refused call through the same node; unit tests on the real logic (82/82).
- **Tested with stubbed nodes:** the Gemini call (scripted replies per event, scripted errors and bad replies), the Google Sheets read/append nodes, and the Gmail send nodes (Code passthrough stubs; one Gmail stub throws to verify the loud-stop path).
- **Still needs a live test:** a real Vapi account and assistant, a real phone number and test call, a real Google Sheet, real Gmail sends, a real Gemini key drafting a summary (the stubbed replies prove routing and validation, not the live model's wording), Akshay's local n8n import and run.

## Failure handling

- A bad AI draft, a wrong action, or a failed AI call goes to a Needs Review log row and the caller hears the take-a-message fallback — never a confirmed booking that was not confirmed.
- A slot that is already taken is logged "Slot taken" with the next free time that day. The same callId twice is logged Duplicate and never books twice.
- A failed owner email or Sheets read/write stops the run loudly through the Stop nodes, which fires the error workflow and emails the owner. A booking row is already written by then; check the execution for the log row.
- A transcript containing what looks like a card number is rejected at validation. The receptionist never collects card or health details.

## Files

| File | What it is |
| --- | --- |
| `workflow-voice-receptionist.json` | The backend workflow (29 nodes) the voice platform calls |
| `workflow-error-handler.json` | Error handler: formats the error, emails the owner |
| `vapi-assistant-config.json` | Vapi assistant config TEMPLATE (placeholders only) |
| `call-script.md` | The call script, the disclosure line, and the assistant prompt |
| `SETUP.md` | Setup guide, first test call, troubleshooting |
| `COST.md` | Cost note: per-minute price at a stated call volume |
| `PLAN.md` | The plan: problem, Buyer cases, scope, design |
| `TEST-RESULTS.md` | Test results, including the in-n8n stub run |
| `build_workflows.py` | Generates the workflow JSONs and the Vapi config from one source |
| `test_logic.js` | Unit tests mirroring the workflow logic (82/82) |
| `run_stub.py` | In-n8n stub-run driver |
| `sample-calls.json` | Sample call events (fake test data) |
| `sample-bookings.json` | Existing bookings the stub runs seed |
| `sample-log.json` | Existing log rows the stub runs seed |
| `stub-runs-2026-11-17.log` | Raw log of the in-n8n stub run |

## Known limits

- Availability is one crew, hourly slots 08:00–17:00, Monday–Saturday. Two bookings at the same time are a conflict by design; a business with two crews needs a crew column.
- Dedupe reads the whole Log sheet and matches in code, so it slows down as the sheet grows past a few thousand rows. Split it into a lookup if that matters.
- Two runs at the same second can both read the same sheet and book the same slot twice. The log shows it; de-duplicate the sheet by hand if it matters.
- In a multi-event batch the webhook reply is the first branch's reply. In production the platform calls once per call, so this never arises live.
- The AI summary is a draft: the owner reads it in the email, and anything marked Needs Review is answered by hand.
- The demo business is Maplewood Home Services, a made-up company. Swap the Config node, the call script and the prompt for the client's real business.

## Who built this

Forethinq Labs — AI automation for small businesses. One contact path: forethinq@gmail.com.
