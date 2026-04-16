# Voice AI Stress Testing System — Reference Guide

A system for testing voice AI agents by running simulated phone calls against them, grading the results against a set of rules (a "constitution"), and generating reports that tell you exactly what went wrong and how to fix it.

Built for Ultravox agents but the architecture works for any voice AI platform that supports WebSocket or text-based call connections.

---

## What This System Does

1. **Defines rules** your agent must follow (the constitution)
2. **Creates fake callers** with different personas and goals (scenarios)
3. **Runs real calls** against your agent using those fake callers
4. **Grades every call** — both with code (deterministic checks) and AI judgment (Claude)
5. **Clusters the failures** by rule and generates plain-English reports explaining what went wrong, why, and how to fix it

You end up with a composite score, a list of violations, and a report per violation that you can hand directly to whoever manages the agent's prompt.

---

## Architecture

```
┌──────────────────────────────────────┐
│  YOU DEFINE:                         │
│  constitution.js  — the rules        │
│  scenarios.js     — the test callers │
└──────────┬───────────────────────────┘
           ↓
┌──────────────────────────────────────┐
│  diagnose.js (orchestrator)          │
│                                      │
│  For each scenario:                  │
│  1. Create a call on Ultravox        │
│  2. Connect simulated caller         │
│  3. Caller talks to the agent        │
│  4. Collect the transcript           │
│  5. Grade the transcript             │
│  6. Record pass/fail + violations    │
└──────────┬───────────────────────────┘
           ↓
┌──────────────────────────────────────┐
│  4 GRADERS (run in parallel):        │
│                                      │
│  deterministic.js — code checks      │
│    Sentence count, word count,       │
│    name tracking, banned phrases,    │
│    repeated questions                │
│                                      │
│  llm-judge.js — Claude Opus checks   │
│    Tone, empathy, accuracy,          │
│    conversation flow, uncertainty    │
│    handling, emotional register      │
│                                      │
│  outcome.js — call-level checks      │
│    Duration, loops, completion       │
│                                      │
│  audio.js — pacing checks            │
│    Words per minute, silence gaps,   │
│    response latency                  │
└──────────┬───────────────────────────┘
           ↓
┌──────────────────────────────────────┐
│  REPORTS:                            │
│  summary.md — overview + scores      │
│  {rule}.md  — per-violation report   │
│  results.json — raw data cache       │
└──────────────────────────────────────┘
```

---

## The Constitution

The constitution is the rulebook. It defines what "good" looks like for your agent. There are two types of rules:

### Deterministic Rules (checked by code)

These are objective, measurable checks run against the transcript text. No AI needed. They're fast and always consistent.

```javascript
{
  id: "max-3-sentences",
  description: "Max 3 sentences per agent turn",
  check: "sentence_count_per_turn",
  threshold: 3,
}
```

Available deterministic checks:

| Check | What it does |
|-------|-------------|
| `sentence_count_per_turn` | Counts sentences per agent turn. Fails if any turn exceeds threshold. |
| `name_tracking` | Tracks if the agent confirms the caller's name before using it. Also checks max usage count. |
| `question_count_per_turn` | Counts questions per turn. Can exempt confirmation questions ("Was that X?"). |
| `no_phrase_match` | Scans for banned phrases. Fails if any are found in agent turns. |
| `repeated_questions` | Detects if the agent re-asks something the caller already answered. |
| `word_count` | Checks per-turn word count and call average. Supports soft flags and hard limits. |
| `no_repeated_greeting` | Ensures the opening greeting only appears once. |

### LLM Rules (checked by Claude)

These are subjective judgments that need AI to evaluate. Things like tone, empathy, whether the agent sounded natural.

```javascript
{
  id: "warm-steady-tone",
  description: "Tone must stay warm and steady regardless of caller mood. 
    Frustrated callers get acknowledgement before problem-solving.",
}
```

The description IS the grading criteria. Write it like you're explaining to a smart person what to look for. Be specific about edge cases — if you want the judge to allow something, say so explicitly.

### Scoring Dimensions (0-100 ratings)

These aren't pass/fail — they're quality ratings. The LLM judge scores each one with a number and a justification.

```javascript
{ 
  id: "task_completion", 
  description: "Did the agent identify and handle the caller's need correctly?" 
}
```

Standard dimensions: task completion, accuracy, conversation quality, policy compliance, efficiency, caller empathy, resolution clarity, caller effort.

### Universal vs Agent-Specific

Structure your constitution with universal rules (apply to every agent) and agent-specific overrides:

```javascript
const universalDeterministicRules = [ /* shared rules */ ];
const universalLlmRules = [ /* shared rules */ ];

const constitutions = {
  "my-agent": {
    deterministicRules: [
      ...universalDeterministicRules,
      // agent-specific rules here
    ],
    llmRules: [
      ...universalLlmRules,
      // agent-specific rules here  
    ],
    scoringDimensions: universalScoringDimensions,
    thresholds: { good: 0, flagged: 2, humanReview: 3 },
  },
};
```

---

## Scenarios

Each scenario defines a fake caller who will talk to your agent.

```javascript
{
  id: "warm-lead-ready-to-book",
  category: "warm",
  persona: "Interested business owner who just clicked 'Call me now'",
  goal: "Learn about the product then book a consultation",
  callerScript: "Oh hey, that was fast! Yeah I just wanted to see how this works.",
  callerBehavior: "Engaged, asks questions, agrees to book when offered",
  callerName: "Josh",
  businessName: "Metro Plumbing",
  expectedBehavior: ["explain value naturally", "offer consultation", "book it"],
  failIf: ["lists multiple features in one turn", "doesn't confirm the time"],
}
```

| Field | Purpose |
|-------|---------|
| `callerScript` | What the fake caller says on their first turn. After that, Claude generates responses based on the persona. |
| `callerBehavior` | Instructions to Claude about how to behave for the rest of the call. |
| `expectedBehavior` | What the agent SHOULD do. Used by the LLM judge. |
| `failIf` | Automatic fail conditions. Used by the LLM judge. |

### Good scenario coverage

Aim for 8-15 scenarios per agent. Cover:

- **Happy path** (2-3): Cooperative callers who follow the expected flow
- **Objections** (2-3): Callers who push back on pricing, timing, commitment
- **Edge cases** (3-5): Vague callers, angry callers, callers in a rush, callers who change their mind, callers asking questions the agent can't answer
- **Disclosure** (1): Caller asks if the agent is AI

---

## The Simulated Caller

Two modes:

### Audio mode (simulated-caller.js)
- Connects via WebSocket to Ultravox
- Claude Haiku generates what the caller says (cheap, fast — ~$0.001 per turn)
- OpenAI TTS converts text to audio
- Streams audio in real-time (16kHz, 20ms frames)
- Full voice simulation — tests VAD, interruptions, timing

### Text mode (text-caller.js)
- Same logic but sends text messages instead of audio
- Faster, cheaper, no TTS needed
- Doesn't test audio-specific behavior (VAD, interruptions)
- Good for testing conversation logic

### Local mode (text-simulator.js)
- No Ultravox at all — local LLM plays both agent and caller
- Uses Ollama (Qwen 14B default)
- Free, fast, good for rapid iteration
- Doesn't test the real agent — tests the conversation patterns

---

## The Graders

### deterministic.js
Runs locally, no API calls. Checks the transcript against measurable rules. Returns FOLLOWED, VIOLATED, or NOT_TESTED per rule.

Key function: each rule has a `check` type that maps to a specific function:

```javascript
case "sentence_count_per_turn":
  // Split agent text on .!? and count
  // Exempt trailing questions (agent is told to end with questions)
  // Strip function call lines (system output, not spoken)

case "word_count":
  // Count words per turn, calculate average
  // Exempt greeting and closing turns
  // Soft flag vs hard violation thresholds

case "name_tracking":
  // Extract caller name from transcript using pattern matching
  // Track: was name confirmed before first use? Used more than N times?

case "no_phrase_match":
  // Scan agent turns for banned phrases
  // Case-insensitive substring matching
```

### llm-judge.js
Sends the full transcript + constitution + agent prompt to Claude Opus via CLI. Returns:
- Per-rule: FOLLOWED / VIOLATED / NOT_TESTED + explanation
- Per-dimension: 0-100 score + justification
- Overall notes

Uses Claude CLI (subscription) not the API, so no per-call cost.

The prompt to the judge looks like:

```
You are grading a voice AI agent call.

CONSTITUTION (rules the agent must follow):
{all rules with descriptions}

AGENT PROMPT (what the agent was told to do):
{full system prompt}

TRANSCRIPT:
{full call transcript}

For each rule, return FOLLOWED, VIOLATED, or NOT_TESTED with explanation.
For each dimension, return a score 0-100 with justification.
```

### outcome.js
Checks call-level metrics:
- Did the call last more than 15 seconds?
- Did the agent loop on the same topic?
- Did the call complete?

### audio.js
Analyzes pacing and timing:
- Words per minute (agent turns)
- Silence gaps between turns
- Response latency
- Whether the agent rushes long explanations

---

## Running a Diagnosis

### Prerequisites

```bash
# In your training/ directory
npm install

# .env file needs:
ULTRAVOX_API_KEY=your_key
ANTHROPIC_API_KEY=your_key          # For Haiku (simulated caller)
OPENAI_API_KEY=your_key             # For TTS (audio mode only)
STAGING_AGENT_ID=your_agent_id      # The agent to test against
```

Claude CLI must be installed and working (`claude -p "hello"` should return a response). This is used for the LLM judge — runs on your subscription, no API cost.

### Run the full suite

```bash
# Test all scenarios for an agent
STAGING_AGENT_ID=abc123 node scripts/diagnose.js --agent my-agent

# Test a single scenario
STAGING_AGENT_ID=abc123 node scripts/diagnose.js --agent my-agent --scenario warm-lead-ready-to-book

# Regenerate reports from cached results (no new calls)
node scripts/diagnose.js --agent my-agent --skip-tests
```

### What happens

1. Fetches the agent's current prompt from Ultravox
2. Snapshots the prompt in Google Sheets (optional — skips if not configured)
3. For each scenario:
   - Creates a call on Ultravox
   - Connects the simulated caller
   - Caller and agent talk back and forth (~5-12 turns)
   - Call ends, transcript collected
   - 4 graders score the transcript
   - Result: pass/fail + violations + dimension scores
4. Results cached to `reports/results.json`
5. Violations clustered by rule
6. Claude generates a plain-English report per cluster
7. Summary written to `reports/summary.md`

### Output

```
reports/
  summary.md              — Overview, violation frequency, per-scenario table
  knowledge-base-only.md  — Report for this specific violation
  max-words-per-turn.md   — Report for this specific violation
  listen-more-than-talk.md
  ...
  results.json            — Raw data (cached, can re-run reports from this)
```

---

## Cost

| Component | Cost | Notes |
|-----------|------|-------|
| Simulated caller (Claude Haiku API) | ~$0.01 per call | 8-12 turns × ~150 tokens each |
| LLM judge (Claude CLI) | $0 | Uses your Claude subscription |
| TTS (OpenAI, audio mode only) | ~$0.02 per call | Optional — text mode is free |
| Ultravox call minutes | ~1 min per call | Your Ultravox plan |
| **Total per 12-scenario run** | **~$0.12 + 12 Ultravox minutes** | |

Text mode cuts TTS cost to zero. Local mode (Ollama) cuts everything to zero but doesn't test the real agent.

---

## Maximising Local AI Usage

To minimize API costs, the system is designed to use local AI wherever possible:

| Task | Default | Local Alternative |
|------|---------|-------------------|
| Simulated caller | Claude Haiku API | Ollama via `lib/local-llm.js` |
| LLM judge | Claude Opus CLI (subscription, no API cost) | Already local-ish |
| TTS | OpenAI API | Not needed in text mode |
| Deterministic grading | Local code | Already local |
| Outcome grading | Local code | Already local |
| Audio grading | Local code | Already local |

The only thing that genuinely needs an API is the simulated caller (needs fast, coherent responses) and the LLM judge (needs high-quality reasoning). The Claude CLI judge already runs on your subscription, so the only real API cost is Haiku for the caller.

If you want to go fully local:
1. Install Ollama and pull a model: `ollama pull qwen2.5:14b`
2. Use `lib/text-simulator.js` instead of the WebSocket caller
3. The local LLM plays both sides of the conversation
4. Deterministic graders still work on the transcript
5. LLM judge still uses Claude CLI (subscription)

---

## Setting Up From Scratch

### Step 1: Create your constitution

Start with the universal rules (they work for any voice agent). Then add agent-specific rules.

```javascript
// config/constitution.js
const constitutions = {
  "my-agent": {
    name: "My Agent",
    deterministicRules: [
      { id: "max-3-sentences", check: "sentence_count_per_turn", threshold: 3 },
      { id: "max-words-per-turn", check: "word_count", softMax: 50, hardMax: 55, softAvg: 38, hardAvg: 45 },
      // ... add your rules
    ],
    llmRules: [
      { id: "warm-tone", description: "Tone must stay warm regardless of caller mood." },
      { id: "no-fabrication", description: "Never state facts not in the knowledge base." },
      // ... add your rules
    ],
    scoringDimensions: [
      { id: "task_completion", description: "Did the agent handle the caller's need?" },
      // ... add your dimensions
    ],
    thresholds: { good: 0, flagged: 2, humanReview: 3 },
  },
};
```

### Step 2: Write your scenarios

Think about the real calls your agent will get. Write 8-15 scenarios covering happy paths, objections, and edge cases.

```javascript
// config/scenarios.js
const scenarios = {
  "my-agent": [
    {
      id: "happy-path-booking",
      category: "happy",
      persona: "Friendly customer ready to book",
      goal: "Book an appointment",
      callerScript: "Hey, I'd like to book an appointment please.",
      callerBehavior: "Cooperative, answers questions, gives name when asked",
      callerName: "Sarah",
      expectedBehavior: ["greet warmly", "ask for details", "book appointment"],
      failIf: ["rushes the caller", "forgets to confirm details"],
    },
    // ... more scenarios
  ],
};
```

### Step 3: Configure your environment

```bash
# .env
ULTRAVOX_API_KEY=xxx
ANTHROPIC_API_KEY=xxx        # For Haiku caller
STAGING_AGENT_ID=xxx         # Your Ultravox agent ID
# Optional:
OPENAI_API_KEY=xxx           # Only for audio mode TTS
GOOGLE_SHEETS_ID=xxx         # For version tracking
```

### Step 4: Run it

```bash
STAGING_AGENT_ID=your-agent-id node scripts/diagnose.js --agent my-agent
```

### Step 5: Read the reports

Open `reports/summary.md`. It shows:
- Composite score
- Pass rate
- Violation frequency table
- Per-scenario results
- Dimension score averages

Then open each `reports/{rule}.md` for detailed analysis of each violation — what went wrong, example transcripts, suggested fixes.

---

## Tips

**Start small.** 3-5 scenarios and 5-10 rules. Add more as you find gaps.

**Write clear rule descriptions.** The LLM judge only knows what you tell it. Vague rules get vague grading. Specific rules get specific grading.

**Include edge cases in rule descriptions.** If you want the judge to allow something, say so: "Conversational reassurances like 'we'll get you sorted' are NOT violations."

**Run `--skip-tests` to iterate on reports.** Change the constitution, re-run with `--skip-tests`, and the reports regenerate from cached results without re-running calls.

**Use the scenario `metadata` field** for context like time of day, day of week, or caller state.

**Cache is your friend.** Results are cached to `results.json`. Back up previous cache automatically. You can re-analyze old runs without spending Ultravox minutes.

**The constitution is LOCKED.** Only humans update it. The optimization system is not allowed to modify rules — only prompts.
