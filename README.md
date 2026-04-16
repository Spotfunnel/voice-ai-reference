# Voice AI Server — Reference Architecture

This document describes the architecture and patterns used to build voice AI tools for Ultravox agents with Telnyx telephony. Use this as a blueprint to build your own server — do NOT modify the existing Teleca server.

---

## Overview

The server is a Node.js Express app deployed on Railway. It provides HTTP endpoints that Ultravox agents call as tools during live phone conversations. The server handles:

1. **Business hours check** — returns current time and whether the office is open
2. **Warm transfer** — conference bridge with press-1 accept, AMD voicemail detection
3. **YouTube SMS** — fuzzy-match video titles, send via Twilio
4. **Number info SMS** — send available number links + walkthrough video
5. **Call-ended email summary** — webhook from Ultravox, GPT analysis, Outlook email via n8n

---

## Stack

- **Runtime:** Node.js + Express
- **Hosting:** Railway (auto-deploys from GitHub)
- **Telephony:** Telnyx (TeXML for call control, SIP for audio)
- **Voice AI:** Ultravox (agent platform, tool calling, webhooks)
- **SMS:** Twilio
- **Email:** n8n workflow -> Microsoft Outlook
- **Analysis:** OpenAI GPT-4o-mini

---

## Environment Variables

```
# Telnyx
TELNYX_API_KEY=           # Telnyx v2 API key
TELNYX_ACCOUNT_SID=       # Telnyx account SID (for TeXML API)
TELNYX_TEXML_APP_ID=      # Your TeXML application ID
COMPANY_NUMBER=           # Your Telnyx inbound number (e.g. +61...)

# Ultravox
ULTRAVOX_API_KEY=         # For fetching transcripts and call details

# OpenAI
OPENAI_API_KEY=           # For GPT call analysis

# Twilio (SMS)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_FROM_NUMBER=       # Your Twilio SMS-capable number

# Email
EMAIL_RECIPIENT=          # Primary email recipient (e.g. ceo@company.com)
EMAIL_SUPPORT=            # Support inbox (e.g. support@company.com)
N8N_EMAIL_WEBHOOK=        # n8n webhook URL for sending emails

# Server
CALLBACK_BASE_URL=        # Your Railway public URL (e.g. https://my-server.up.railway.app)
CONNECT_TIMEOUT_MS=37000  # Overall transfer timeout (ms)
PORT=4500

# Transfer targets (override defaults)
TRANSFER_MEL=+61...
TRANSFER_ANNA=+61...
TRANSFER_SALES=+61...
TRANSFER_ACCOUNTS=+61...
```

---

## Endpoint Reference

### 1. GET /current-time

Returns the current time in the business timezone with a business hours flag.

**Request:** No body required.

**Response:**
```json
{
  "time": "10:30 am",
  "date": "15 April 2026",
  "day": "Wednesday",
  "hour": 10,
  "minute": 30,
  "isBusinessHours": true,
  "timezone": "Australia/Brisbane"
}
```

**Business hours logic:**
```js
const isBusinessHours = (hour > 8 || (hour === 8 && minute >= 30)) 
  && hour < 17 
  && dayOfWeek >= 1 && dayOfWeek <= 5;  // Mon-Fri
```

**Ultravox tool config:**
- Type: GET (no parameters)
- Timeout: 10s
- The agent calls this BEFORE the greeting to determine transfer availability

---

### 2. POST /transfer

Initiates a warm transfer via Telnyx conference bridge with press-1 accept.

**Request body:**
```json
{
  "caller_phone": "+61412345678",
  "call_sid": "v3:abc123...",
  "from_number": "+61272542091",
  "target": "sales"
}
```

- `caller_phone` — CLID from Telnyx (static param, auto-injected via `{{caller_phone}}`)
- `call_sid` — Telnyx call SID (static param, auto-injected via `{{call_sid}}`)
- `from_number` — the agent's own number (static param, default in tool def, override per agent)
- `target` — who to transfer to (dynamic param, agent decides based on conversation)

**Response:**
```json
{ "connected": true, "confRoom": "room-123", "transferredTo": "Sales team" }
// or
{ "connected": false, "reason": "No answer (timed out)" }
// or
{ "connected": false, "reason": "Voicemail detected (machine_start)" }
```

**Transfer flow:**

```
1. Server receives /transfer from Ultravox tool call
2. Server makes Telnyx outbound call to staff number
   - From: agent's number
   - To: staff number
   - Url: /transfer-answer (plays Gather)
   - StatusCallback: /transfer-status
   - AsyncAmdStatusCallback: /transfer-amd
   - MachineDetection: Enable (Premium mode)
3. Staff phone rings (up to 25s Telnyx ring timeout)
4. If voicemail answers → /transfer-amd fires with answeredBy=machine_start
   → server resolves transfer as failed, hangs up staff call
5. If human answers → /transfer-answer plays "Press 1 to connect"
   - Staff presses 1 → /transfer-response fires
   - Server puts staff into Conference room
   - Server redirects caller's Telnyx call into same Conference
   - Both parties connected
6. If staff doesn't answer or doesn't press 1 → timeout/decline
   → server resolves transfer as failed
7. Server timeout (37s) is the safety net
```

**Supporting TeXML endpoints:**
- `POST /transfer-answer` — returns TeXML `<Gather>` for press-1
- `POST /transfer-response` — handles digit press, bridges conference
- `POST /transfer-status` — handles Telnyx status callbacks
- `POST /transfer-amd` — handles async AMD (voicemail detection)
- `POST /join-conference` — returns TeXML `<Conference>` for caller's side

**AMD voicemail detection:**
Only fail on confirmed machine values: `machine_start`, `machine_end_beep`, `machine_end_other`, `fax`. Do NOT treat `unknown` as voicemail — it kills real human calls.

---

### 3. POST /send-sms

Sends a YouTube walkthrough video link via Twilio SMS.

**Request body:**
```json
{
  "title": "IVR Menu Configuration",
  "recipient_phone": "+61412345678",
  "caller_phone": "+61412345678"
}
```

- `recipient_phone` — the number the caller provided verbally (dynamic param, preferred)
- `caller_phone` — CLID fallback (static param)
- `title` — fuzzy-matched against a video title map (dynamic param)

Server priority: `recipient_phone > caller_phone > phone`

**Fuzzy matching:** Normalise input (lowercase, strip non-alphanumeric), compute word overlap against video titles. Match threshold: 50%.

**dry_run mode:** If `req.body.dry_run` is truthy, returns the match without sending SMS. Use for testing.

---

### 4. POST /send-number-info

Sends available numbers link + walkthrough video in one SMS.

**Request body:**
```json
{
  "number_type": "1300",
  "recipient_phone": "+61412345678",
  "caller_phone": "+61412345678"
}
```

- `number_type` — enum: `"1300"` or `"1800"` (dynamic param)
- `recipient_phone` / `caller_phone` — same priority as /send-sms

---

### 5. POST /call-ended

Webhook endpoint for Ultravox `call.ended` event. Processes transcripts and sends email summaries.

**Flow:**
```
1. Ultravox fires call.ended webhook
2. Server responds 200 immediately
3. Checks dedup (processedCalls Set + inFlightCalls Map)
4. Filters: skip calls < 15s or transcripts < 20 words
5. Fetches transcript + call details from Ultravox API in parallel
6. Determines agent name from agentId (for multi-agent setups)
7. Sends transcript + Ultravox AI summary to GPT-4o-mini for analysis
8. GPT extracts: caller name, business, category, summary, action taken, phone collected, follow-up needs
9. Resolves caller phone: GPT-collected > clean CLID > Unknown (filters known company numbers)
10. Builds HTML email with formatted summary
11. Routes to appropriate recipients based on category
12. Sends via n8n webhook -> Outlook
13. Marks call as processed (only after successful email send)
```

**Dedup strategy:**
- `processedCalls` Set — marks successfully completed calls (prevents duplicate emails)
- `inFlightCalls` Map — marks actively processing calls (prevents concurrent processing)
- On success: add to processedCalls, remove from inFlightCalls
- On failure: only remove from inFlightCalls (allows Ultravox retry to recover)
- Short/filtered calls: add to processedCalls immediately (won't change with retry)

---

## Ultravox Tool Configuration

### Creating tools in Ultravox

Tools are created via the Ultravox API (`POST /api/tools`) and then attached to agents via `selectedTools` in the agent's `callTemplate`.

**Key concepts:**
- `staticParameters` — auto-injected by Ultravox from template context (e.g. `{{caller_phone}}`, `{{call_sid}}`). The model never sees these.
- `dynamicParameters` — the model fills these based on the conversation (e.g. `target`, `title`, `recipient_phone`).
- `parameterOverrides` — set on the agent's `selectedTools` entry. Override static param values per-agent (e.g. different `from_number` per agent).

### Tool definition example (warm transfer):

```json
{
  "name": "warmTransfer",
  "definition": {
    "description": "Transfer a caller to staff via conference bridge...",
    "dynamicParameters": [
      {
        "name": "target",
        "location": "PARAMETER_LOCATION_BODY",
        "schema": {
          "type": "string",
          "enum": ["mel", "anna", "sales", "accounts"],
          "description": "Who to transfer to"
        },
        "required": true
      }
    ],
    "staticParameters": [
      { "name": "caller_phone", "location": "PARAMETER_LOCATION_BODY", "value": "{{caller_phone}}" },
      { "name": "call_sid", "location": "PARAMETER_LOCATION_BODY", "value": "{{call_sid}}" },
      { "name": "from_number", "location": "PARAMETER_LOCATION_BODY", "value": "+61XXXXXXXXXX" }
    ],
    "http": {
      "baseUrlPattern": "https://YOUR-SERVER.up.railway.app/transfer",
      "httpMethod": "POST"
    },
    "modelToolName": "warmTransfer",
    "timeout": "38s"
  }
}
```

### Agent selectedTools entry:

```json
{
  "toolId": "YOUR-TOOL-UUID",
  "nameOverride": "warmTransfer",
  "parameterOverrides": {
    "caller_phone": "{{caller_phone}}",
    "call_sid": "{{call_sid}}",
    "from_number": "+61XXXXXXXXXX"
  },
  "descriptionOverride": "Transfer a caller to staff..."
}
```

**The `parameterOverrides` on the agent are CRITICAL.** Without them, `{{caller_phone}}` and `{{call_sid}}` template variables don't resolve — they get sent as literal strings, breaking SMS and transfers.

---

## Telnyx Setup

### TeXML Application

Each agent needs its own TeXML app so Ultravox can route calls to the correct agent.

1. Create TeXML app in Telnyx Mission Control
2. Set Voice URL to: `https://app.ultravox.ai/api/agents/{YOUR_AGENT_ID}/telephony_xml`
3. Voice Method: POST
4. Assign your Telnyx number to this app
5. Enable HD Voice on the number

### Ultravox Telephony Config

```
POST https://api.ultravox.ai/api/telephony_configs/telnyx
{
  "accountSid": "YOUR_TELNYX_ACCOUNT_SID",
  "apiKey": "YOUR_TELNYX_API_KEY",
  "publicKey": "YOUR_TELNYX_PUBLIC_KEY",
  "applicationSid": "YOUR_TEXML_APP_ID",
  "callCreationAllowAllAgents": true,
  "requestContextMapping": {
    "From": "caller_phone",
    "CallSid": "call_sid"
  }
}
```

The `requestContextMapping` maps Telnyx inbound webhook fields to Ultravox template context variables. This is how `{{caller_phone}}` and `{{call_sid}}` get their values.

### Ultravox Webhook (call-ended)

```
POST https://api.ultravox.ai/api/webhooks
{
  "agentId": "YOUR_AGENT_ID",
  "url": "https://YOUR-SERVER.up.railway.app/call-ended",
  "events": ["call.ended"]
}
```

One webhook per agent. Both can point to the same server URL — the server determines which agent handled the call from the Ultravox call details.

---

## Recommended Timeouts

| Setting | Value | Why |
|---------|-------|-----|
| Business hours tool | 10s | Simple GET, should be instant |
| Warm transfer tool | 38s | Must cover ring (25s) + gather (8s) + bridge |
| SMS tools | 15s | Twilio API call + fuzzy match |
| Telnyx ring timeout | 25s | How long staff phone rings |
| Gather timeout | 8s | How long staff has to press 1 |
| Server connect timeout | 37s | Safety net, fits within tool timeout |
| AMD detection | 5000ms | MachineDetectionTimeout in milliseconds |

---

## Gotchas and Lessons Learned

1. **Ultravox PATCH wipes fields.** A PATCH on `callTemplate` replaces ALL fields. Always include everything.

2. **`parameterOverrides` are mandatory.** Without them on the agent's `selectedTools`, template variables like `{{caller_phone}}` don't resolve.

3. **AMD `unknown` is NOT voicemail.** Only fail on `machine_start`, `machine_end_beep`, `machine_end_other`, `fax`. Treating `unknown` as machine kills real human calls.

4. **`bodyContentType` for Outlook must be uppercase `"HTML"`.** Lowercase `"html"` sends raw HTML tags as text.

5. **Telnyx `MachineDetectionTimeout` is in milliseconds.** Not seconds. `5` = rejected. `5000` = correct.

6. **CLID is unreliable.** Telnyx routing can stamp the company's own number over the real caller ID. Always collect the phone number verbally via `recipient_phone` dynamic parameter.

7. **SMS tools need `recipient_phone` as dynamic param.** The agent asks "What number should I send that to?" and passes it directly. `caller_phone` is fallback only.

8. **Dedup must happen AFTER success, not before.** Marking calls as processed before the email sends means transient failures (API down, rate limit) permanently lose emails.

9. **Conference room names must be safe strings.** Generate server-side with timestamp + random chars. Never accept user input in conference names.

10. **Multiple agents sharing tools:** Use `from_number` static param with per-agent `parameterOverrides` so each agent's transfers show the correct caller ID to staff.
