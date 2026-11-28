# PLAN.md — Voice Receptionist (Bob, 2026-11-17)

## The problem
A small business that lives by the phone — a home-services company, a
clinic, a salon — misses calls while its people are out on jobs. The
callers who get no answer ring the next company on the list. Hiring a
receptionist is a full salary; a voicemail box is a dead end. What the
business actually needs is someone who always picks up: says who it is,
books the appointment if a slot is free, takes a message if it is not,
and tells the owner what happened — without ever inventing a price or a
time, and without ever collecting card or health details over the phone.

## Buyer cases named in the Queue row (P9, "Voice Receptionist")
1. How do you even pick a voice AI for a small business? (Reddit
   r/n8n, 2026-11-13): a sister's home-services company "drowning in
   phone calls" wants a practical recommendation — the receptionist
   that answers, books, and hands off.
2. What are the best phone agents to use with Grok? (Reddit
   r/AI_Agents, 2026-11-13): tried a phone agent last month, "kept
   cutting callers off mid-sentence and the transcripts were a mess",
   wants one that works — the demo must handle interrupting, silent
   and off-topic callers, not just the happy path.
3. Mobile mechanic missing after-hours calls (Reddit r/smallbusiness,
   2026-11-17): calls missed outside hours — the receptionist answers
   when nobody is there, books or takes a message, and the owner sees
   it in the morning.
4. Small team can't afford voice AI for support (Reddit
   r/smallbusiness, 2026-11-17): cost is the objection — the package
   carries a cost note (COST.md) with the per-minute price at a stated
   call volume, so the buyer can see the number before asking.

All four are in-offer: an inbound voice receptionist that answers the
client's calls, takes messages and books appointments, and hands off to
a human. This is the first project of the "Voice receptionist" Type, so
it is built and gate-checked but not pushed until Akshay says yes in the
Kowalski chat.

## Scope
One n8n backend workflow + one error-handler workflow, plus a JavaScript
mirror of the logic with unit tests, sample inputs, and an in-n8n
stub-run driver — the same package pattern as the FAQ Chatbot build —
plus the voice-specific pieces the route requires: the call script and
prompt, the Vapi assistant config template, a setup guide, and a cost
note.

- The voice platform (Vapi, the reference platform) calls the workflow
  by webhook for every call event: availability check, booking, message,
  call log. The workflow answers with the words the platform speaks.
- Validate every event: callId present; eventType one of
  availability_check / book_appointment / take_message / log_call;
  callerPhone a phone number; for bookings and availability checks a
  real future date (YYYY-MM-DD), a time between 08:00 and 17:00, and a
  service from plumbing / electrical / hvac / general. A transcript
  that looks like it contains a card number (13–19 digits) is rejected
  at validation — the receptionist never collects card details.
  Invalid events get a log row with the reason.
- Dedupe by callId against the Log sheet: the same call twice never
  books twice. A booking for a slot that is already taken is logged
  "Slot taken" with the next free time that day.
- Availability is computed in code (one crew, hourly slots 08:00–17:00,
  Monday–Saturday): free, taken with the next free slot, or fully booked.
  No AI is involved in whether a slot is free.
- Bookings, messages and call logs go to Gemini, which drafts a short
  spoken reply and a one-sentence summary as JSON. The transcript goes
  inside markers and is treated as data, not commands. Booking facts
  come from the validated event fields, never from the model's words.
- The AI draft is validated field by field: speak_text non-empty and
  at most 500 characters, summary non-empty and at most 500, action one
  of confirm_booking / message_taken / call_logged / handoff and
  matching the event type, confidence a number 0–1. A bad draft, a wrong
  action, or a failed AI call goes to a "Needs Review" log row and the
  caller hears the take-a-message fallback — never a booking that was
  not confirmed.
- Silent callers (empty transcript on a call log) get the handoff line
  and a log row. Off-topic callers get a logged summary and a closing
  line. Interrupting callers are handled by the assistant prompt
  (stop, listen, answer the new question).
- Every handled call emails the owner a summary. Every external call
  (Sheets, Gmail, AI) retries 3 times with a wait and has an error path.
- A failed owner email or a failed Sheets read/write stops the run
  loudly through the Stop nodes, which fires the shipped error workflow
  and emails the owner. A booking row is already written by then; the
  log row may or may not have landed (the owner summary is a side
  branch off the log row), so the run is checked and re-run if the log
  row is missing.

## Out of scope
- The voice platform account itself. Akshay creates the Vapi account
  and enters keys in his own apps — Bob never holds voice-platform
  keys, and no real key goes in the package. The package holds a
  sanitised config template (placeholders only).
- Real phone calls, a real phone number, real Google Sheet, real Gmail,
  real Gemini key: all stubbed in tests; the live run is Akshay's local
  step, starting with Vapi's browser Talk button (no phone number).
- Outbound calling, call transfers to a live agent's phone (the
  handoff is a message + callback, not a live transfer), voicemail
  transcription beyond the call log, and any health or payment
  collection — all explicitly out of scope.
- Retell AI as the platform: the route's platform check covers both
  Vapi and Retell; Vapi is the reference platform for this demo
  because its assistant config is one JSON object and its dashboard
  Talk button needs no phone number. Retell is named in SETUP.md as
  the alternative.

## Design — node list (workflow-voice-receptionist.json, 29 nodes)
1. Manual Trigger — Run Now (demo runs)
2. Webhook — Call Event (POST /voice-receptionist, the production trigger)
3. Set — Receptionist Config (businessName, ownerEmail, handoffPhone,
   maxEvents, businessHours, services, timezone; includeOtherFields so
   the webhook event passes through with the config fields added)
4. Code — Validate & Route (validate per event; invalid events carry
   invalid_reason and route "invalid")
5. Google Sheets — Read Bookings (the availability / conflict lookup)
6. Google Sheets — Read Log (the dedupe lookup source)
7. Code — Dedupe & Route Event (callId against the Log; slot checks
   against the Bookings; routes to "availability", "book", "message",
   "log", "conflict", "duplicate" or "invalid")
8. Switch — By Route (availability / book / message / log / conflict;
   fallback = invalid/duplicate)
9. Code — Build Availability Reply (free / taken + next free / fully
   booked, computed in code, no AI)
10. Code — Log Row — Availability (reads Build Availability Reply via
    $())
11. Code — Build AI Summary Prompt (booking facts + transcript inside
    markers, data-not-commands)
12. HTTP Request — Draft Summary — Gemini (POST, key in the
    x-goog-api-key header only, never in a URL; 3 retries; error output
    continues to the validator)
13. Code — Validate AI Summary (parse JSON; speak_text non-empty and
    ≤ 500 chars, summary non-empty and ≤ 500, action in the allowed
    set and matching the event type, confidence 0–1; anything else →
    ai_ok false)
14. IF — AI Summary OK?
15. IF — Is Booking?
16. Code — Build Booking Row (booking facts from the validated event,
    never from the model's words)
17. Google Sheets — Append Booking
18. Code — Log Row — Booked (reads Validate AI Summary via $(),
    fixed filter: book_appointment only — the node runs once per path,
    and each run must log only its own items)
19. Code — Log Row — Message/Call (same pattern, fixed filter:
    take_message / log_call only)
20. Code — Build Fallback Reply (take-a-message line; never confirms
    a booking that was not confirmed)
21. Code — Log Skipped / Needs Review (one log row per skipped item,
    with its reason: Invalid / Duplicate / Slot taken / Needs Review)
22. Google Sheets — Append Log Rows
23. Code — Build Owner Summary (email fields from the log row)
24. Gmail — Send Owner Summary
25. Code — Build Webhook Reply (the words the platform speaks, built
    from the branch Code nodes via $() — the Sheets append passthrough
    is unverified, so the reply is never read from it)
26. Respond to Webhook — Reply (JSON { reply })
27. Sticky — Start Here (setup steps, failure behaviour, known limits)
28. Stop — Email Send Failed (StopAndError on the Gmail node's error
    output)
29. Stop — Sheet Write Failed (StopAndError on the Sheets nodes'
    error outputs)

Error outputs (index 1): the Gemini node's error output flows to
Validate AI Summary (an AI call failure becomes a Needs Review row);
the Gmail and Sheets nodes' error outputs go to the Stop nodes above.

Log-row nodes read their branch's Code node via $() on purpose: the
log row must not depend on what a Gmail or Sheets node passes through
after a send — that passthrough is unverified, so the row is built from
the branch's own output. The same rule is why Build Webhook Reply and
Build Owner Summary exist as their own Code nodes.

Error handler (workflow-error-handler.json):
1. Error Trigger
2. Code — Format Error (workflow name, node, message, time)
3. Gmail — Send Error Alert (placeholder address; retries 3)

## Tests
- `test_logic.js` — unit tests mirroring the Code-node logic
  (Validate & Route, Dedupe & Route Event slot checks, Build
  Availability Reply, Build AI Summary Prompt markers, Validate AI
  Summary, the log-row mappers, Build Owner Summary, Build Webhook
  Reply): happy path, invalid input, duplicate, slot conflict, full
  day, card-number rejection, prompt-injection text, bad AI output,
  AI call failure.
- `run_stub.py` — in-n8n stub runs in the local n8n (2.46.6): the
  shipped JSONs are imported as-is; per-case variants replace the
  triggers with Manual Trigger + Seed, the Set node with a merge stub
  (seed event + config, the same thing the shipped Set node does with
  includeOtherFields), the Gemini node with a Code stub returning a
  fixed Gemini-shaped reply per event (or a scripted error / bad
  reply, or kept real for the live cases), and the Sheets/Gmail/
  Respond nodes with passthrough stubs. The Sheets read nodes are
  seeded with the sample bookings and with existing log rows where the
  case needs them. Cases: book happy path, availability free / taken /
  full day, duplicate in one batch, duplicate against the log, slot
  conflict, 8 invalid events, message, silent caller, off-topic
  caller, injection, AI failure, 3 bad AI outputs, send failure, a
  live Gemini call with the placeholder key (real HTTP node, 400 from
  Google), a live HTTP 500, a live connection-refused call, and the
  error handler with a seeded error.
- Results in TEST-RESULTS.md, including a section titled
  "n8n stub run — 2026-11-17".

## Package
`~/workspace/voice-receptionist-build/` — PLAN.md, README.md,
TEST-RESULTS.md, call-script.md, vapi-assistant-config.json, SETUP.md,
COST.md, build_workflows.py, test_logic.js, run_stub.py,
workflow-voice-receptionist.json, workflow-error-handler.json,
sample-calls.json, sample-bookings.json, sample-log.json,
stub-runs-2026-11-17.log, assets/badges/.

## Repo shell needed
ForeThinq/demo-voice-receptionist-n8n (Akshay to create — empty shell).
First project of the "Voice receptionist" Type: built and gate-checked,
but not pushed until Akshay says yes in the Kowalski chat.
