---
name: voice-stress-test
description: Set up and run stress tests against voice AI agents using constitutions (rule sets), simulated callers, and automated grading. Creates test scenarios, defines scoring rules, runs diagnosis, and generates actionable reports.
user_invocable: true
---

# Voice AI Stress Testing

Run simulated test calls against a voice AI agent, grade them against a constitution of rules, and generate reports explaining exactly what went wrong and how to fix it.

## When to use this skill

- `/stress-test` — Run a diagnosis against an agent
- `/stress-test init` — Set up a new stress testing system from scratch
- `/stress-test add-scenarios` — Add new test scenarios for an agent
- `/stress-test add-rules` — Add new rules to the constitution
- `/stress-test report` — Regenerate reports from cached results

## How the system works

1. **Constitution** (config/constitution.js) — Rules the agent must follow. Two types: deterministic (checked by code) and LLM-judged (checked by Claude).
2. **Scenarios** (config/scenarios.js) — Fake callers with different personas, goals, and scripts.
3. **Diagnosis** (scripts/diagnose.js) — Orchestrates: create call → simulate caller → grade transcript → cluster violations → generate reports.
4. **Graders** — Four parallel graders: deterministic (code), LLM judge (Claude CLI), outcome (call-level), audio (pacing).
5. **Reports** — summary.md + per-violation markdown files with transcripts, analysis, and fix suggestions.

## Cost model

- **Simulated caller**: Claude Haiku API (~$0.01/call)
- **LLM judge**: Claude CLI (subscription, $0 API cost)
- **TTS**: OpenAI ($0.02/call, optional — text mode is free)
- **Agent minutes**: ~1 min per scenario on Ultravox
- **Deterministic grading**: Free (local code)

To minimize cost: use text mode (no TTS), use `--skip-tests` to regenerate reports from cache.

## Commands

### `/stress-test` — Run a diagnosis

Ask the user:
1. Which agent to test (need the Ultravox agent ID)
2. Which constitution key to use (check config/constitution.js for available keys)
3. How many scenarios (or "all")

Then run:
```bash
STAGING_AGENT_ID={agent_id} node scripts/diagnose.js --agent {constitution_key}
```

This takes 3-5 minutes per scenario. Monitor progress with `tail -5` on the output file.

After completion, read `reports/summary.md` and present the results to the user in plain English:
- Composite score
- How many passed
- Top violation clusters (what broke, how often, which scenarios)
- Dimension score averages

If the user wants details on a specific violation, read `reports/{rule-id}.md`.

### `/stress-test init` — Set up from scratch

For a brand new project that doesn't have the testing infrastructure yet:

1. **Check prerequisites:**
   - Node.js installed
   - Claude CLI installed and working (`claude -p "hello"`)
   - Ultravox API key
   - Anthropic API key (for Haiku)

2. **Create the directory structure:**
   ```
   training/
     config/
       constitution.js
       scenarios.js
     graders/
       deterministic.js
       llm-judge.js
       outcome.js
       scoring.js
       audio.js
     callers/
       simulated-caller.js
       text-caller.js
     lib/
       claude.js
       ultravox-api.js
     scripts/
       diagnose.js
     reports/
     .env
     package.json
   ```

3. **Read the reference doc** at `training/docs/stress-testing-reference.md` for the full architecture and code patterns. If this file doesn't exist, check the Ultravox project at `c:\Users\leoge\OneDrive\Documents\AI Activity\VSCODE\Ultravox\training\` for a working reference implementation.

4. **Start with the constitution.** Ask the user:
   - What agent are they testing?
   - What are the hard rules? (sentence limits, word limits, banned phrases)
   - What are the soft rules? (tone, empathy, accuracy)
   - What dimensions should be scored?

5. **Then write scenarios.** Read the agent's prompt first. Ask the user:
   - What types of callers does this agent handle?
   - What are the happy paths?
   - What are the objections/edge cases?
   - Write 8-15 scenarios covering the spread.

6. **Copy the graders and infrastructure** from the reference implementation. The graders are agent-agnostic — they work on any transcript against any constitution.

### `/stress-test add-scenarios` — Add new scenarios

1. Read the existing scenarios for the agent
2. Read the agent's prompt to understand what it does
3. Ask the user what gaps they want to cover
4. Write new scenarios following the existing format
5. Add them to config/scenarios.js

### `/stress-test add-rules` — Add new rules

1. Read the existing constitution
2. Ask the user what behavior they want to enforce or prevent
3. Determine if it's deterministic (can be checked by code) or LLM-judged (needs AI)
4. Add to the universal rules (if it applies to all agents) or agent-specific section
5. For deterministic rules, check that the grader supports the `check` type

### `/stress-test report` — Regenerate reports

Run without making new calls:
```bash
node scripts/diagnose.js --agent {key} --skip-tests
```

Useful after changing the constitution — re-grades cached transcripts with new rules.

## Writing good rules

**Be specific.** "Tone should be warm" is vague. "Tone must stay warm and steady regardless of caller mood. Frustrated callers get acknowledgement before problem-solving." is specific.

**Include exemptions.** "Never ask two questions in one turn (confirmation questions like 'Was that X?' are exempt)" prevents false positives.

**Describe what NOT to flag.** "Conversational reassurances like 'we'll get you sorted' are NOT violations" stops the judge from being overly strict.

**Use real examples in descriptions.** The LLM judge grades better when it has concrete examples of good and bad behavior.

## Writing good scenarios

**Use real caller archetypes.** Base them on actual calls your agent gets, not hypothetical edge cases.

**Make the callerScript natural.** It's the first thing the fake caller says. Write it like a real person talks, not a test script.

**callerBehavior guides the rest of the call.** After the first turn, Claude generates responses based on this field. Be specific: "Asks pointed questions, tests Steve's conversational ability, needs convincing" is better than "skeptical."

**failIf should be specific.** "Gets the price wrong" is better than "makes mistakes."

## Report style

Reports should be written in plain English. No jargon. Third-grade reading level. Spell out what went wrong with exact transcript quotes. Include what the agent SHOULD have said instead. These reports get handed to AI prompt editors (like Blocky) who need clear, actionable instructions.

Bad: "The agent violated the knowledge-base-only rule with a fabricated integration claim."

Good: "Steve told the caller 'We integrate directly with ServiceM8.' The knowledge base never mentions ServiceM8. He made it up. He should have said 'I'm not sure about ServiceM8 specifically — our team can walk you through integrations in the consultation.'"
