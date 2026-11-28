# Setup guide — Voice Receptionist

What to do, in order, to take this demo from the repo to a first live
test call. Nothing here needs a real key until step 2, and no key ever
goes into the repo.

## 0. What you need

- A Vapi account (Akshay creates it himself at vapi.ai). The free
  credit is $5.
- A Google account for the Sheet and the owner-summary emails.
- A Gemini API key (Google AI Studio), for the summary drafts.
- n8n, local or cloud, with the webhook reachable from the internet
  (Vapi has to call it). A local n8n behind a tunnel works for the
  first test; a hosted n8n is the honest setup for a client.

## 1. Import the workflows into n8n

1. Import `workflow-error-handler.json` first. Open it, copy its
   workflow ID from the URL.
2. Import `workflow-voice-receptionist.json`. Open Settings and paste
   the error-handler ID into the Error Workflow field, replacing
   `REPLACE_WITH_ERROR_WORKFLOW_ID`. The exported file cannot carry
   the real ID — it belongs to your n8n instance.
3. In the error handler, replace `YOUR_EMAIL@example.com` with the
   owner's address.

## 2. Create the Google Sheet

1. Create a Sheet with two tabs, `Bookings` and `Log`.
2. Bookings columns: Call ID | Caller Name | Phone | Service | Date |
   Time | Status | Summary | Run Date.
3. Log columns: Call ID | Caller | Phone | Event | Service | Date |
   Time | Status | Reason | Detail | Run Date.
4. Replace `YOUR_GOOGLE_SHEET_ID` in every Sheets node with the
   Sheet's ID, and connect your Google account in the Sheets nodes.

## 3. Set the business in the Config node

Open `Set — Receptionist Config` and set: `businessName`,
`ownerEmail` (who gets the call summaries), `handoffPhone` (the
on-call number — the shipped value `+91-00000-00000` is a test
number; replace it), `businessHours`, `services`,
`timezone`. Booking hours are 08:00–17:00, Monday–Saturday; the
validation rules in the workflow enforce that.

## 4. Gemini

Replace `YOUR_GEMINI_API_KEY` in the `HTTP Request — Draft Summary —
Gemini` node with your own key. It goes in the `x-goog-api-key`
header only, never in a URL. Model: `gemini-3.5-flash-lite` (GA,
verified 2026-11-17 against Google's model docs; the named
replacement for `gemini-3.1-flash-lite`, which shuts down
2027-05-07).

## 5. Create the Vapi assistant

Two ways; the dashboard is the first-test route.

**Dashboard (first test):**
1. In Vapi, create an assistant. Paste the system prompt from
   `call-script.md` (it is the same text as in
   `vapi-assistant-config.json`, model.messages[0].content).
2. Set the first message to the disclosure line in `call-script.md`,
   word for word.
3. Pick a voice and a transcriber (the template uses ElevenLabs and
   Deepgram, the same parts as the cost note).
4. Set the assistant's Server URL to this workflow's Webhook URL
   (the `Webhook — Call Event` node, POST /voice-receptionist) and
   enable the `end-of-call-report`, `status-update` and `tool-calls`
   server messages.
5. Press the dashboard **Talk** button: a browser test call, no phone
   number needed. Say you want to book a plumber, then check the
   Sheet: one booking row, one log row, one owner email.

**API / CLI (repeatable):**
- The template in `vapi-assistant-config.json` is the shape to send:
  create the assistant, then export it (`GET
  https://api.vapi.ai/assistant/{id}`, or `vapi assistant get
  <id>`) and compare it with the template.
- Before any exported config goes near a repo, sanitise it: remove
  every credentials block and apiKey field, orgId and any other
  account IDs, and any server URL, header value, or secret. List the
  removed field names only — never their values. The template in this
  package already has placeholders in every one of those places.

**Retell AI (alternative platform):** agents are created and read as
JSON through the API (`create-agent` / `get-agent`); the get-agent
response is the export. Retell's web-call page documents browser
calls with no phone number. Same sanitise rule applies.

## 6. The first real phone test

1. In Vapi, attach a phone number (a Vapi number, or your own via
   Twilio) to the assistant.
2. Call it from a test number. Book a slot, leave a message, stay
   silent for 15 seconds, ask about the weather.
3. Check the Sheet after each call: booking row, log rows with
   reasons, owner emails. Anything marked Needs Review is answered by
   hand.

## What the workflow does on each call

The platform calls the webhook with one event per call. The workflow
validates the event, checks the Bookings sheet, drafts a short summary
with Gemini, validates the draft, writes the booking and log rows,
emails the owner, and answers the platform with the words to speak.
Full flow, failure behaviour and known limits are in the sticky note
inside the workflow and in the README.

## If something goes wrong

- **No booking row after a call:** check the Log tab for the reason
  (Invalid / Slot taken / Needs Review) and the n8n execution log.
- **Owner email never arrives:** check the error-handler alert in the
  owner's inbox — a failed send fires it. The booking row is already
  in the Sheet.
- **The assistant says something wrong:** the summary draft is the
  first suspect. Check the log row's Detail field, then the prompt in
  `call-script.md`. The model is only allowed the facts in the event
  and the transcript.
- **A real phone number lands in the repo:** stop. Do not edit the
  tested files — tell Akshay, and let the pre-push scan (Kowalski)
  hold the upload.
