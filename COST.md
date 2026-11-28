# Cost note — Voice Receptionist

Prices checked 2026-11-17. Prices change — re-check vapi.ai/pricing
before quoting a client.

## The platform: Vapi (reference platform)

Vapi charges a **$0.05 per minute hosting fee** and passes the other
parts through at the provider's price, with no markup:

| Part (per minute) | Price |
| --- | --- |
| Vapi hosting | $0.05 |
| Transcription (Deepgram) | $0.0095 – $0.0099 |
| Model (OpenAI, the range Vapi lists) | $0.0077 – $0.0452 |
| Voice (ElevenLabs) | $0.0146 – $0.0238 |
| Telephony | Free on a Vapi number; $0.008–$0.014 on Twilio |

**Typical all-in: $0.082 – $0.129 per minute** (Vapi's own example,
as read on its pricing page by independent trackers on 28 Oct and
2–3 Nov 2026). Pay-as-you-go has no subscription and includes $5 of
free credit, 4 concurrent calls, 1 phone number. Core is $29/month
(10 concurrent calls, 5 numbers); Pro carries a $999/month minimum.

## At a stated call volume

A small home-services business taking about **125 calls a month at 4
minutes each — 500 minutes a month**:

| | Per month |
| --- | --- |
| Vapi hosting alone (500 × $0.05) | $25.00 |
| All-in, typical (500 × $0.082–$0.129) | **$41 – $65** |

The Gemini summary drafts in the backend workflow are negligible at
this volume: a call summary is roughly 1,000–2,000 tokens, and
`gemini-3.5-flash-lite` is $0.30 per million input tokens / $2.50 per
million output tokens — under a cent per call.

## What this does not include

- The phone number, if the client brings their own via Twilio
  ($0.008/min inbound, $0.014/min outbound).
- The owner's time reading the summaries and calling back the
  Needs Review items — that is the point of the demo, not a cost to
  hide.
- Retell AI, the alternative platform, publishes $0.07–$0.31 per
  minute all-in; the same 500 minutes would be roughly $35–$155.
  Vapi is the reference platform for this demo because its config is
  one JSON object and its dashboard Talk button needs no phone number.

## The line for a client

"About $40–$65 a month at 125 calls, no subscription, $5 of free
credit to try it — and every call is logged in your Sheet, so you can
see exactly what it did."
