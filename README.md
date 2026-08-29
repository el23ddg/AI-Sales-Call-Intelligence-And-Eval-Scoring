# AI Sales Call Intelligence + Eval Scoring

An n8n system with two connected parts: a pipeline that extracts structured deal signals from sales call transcripts and updates a CRM automatically, and a separate scheduled evaluation harness that scores the AI's own extraction accuracy against a hand-labeled gold dataset — field by field, not just as one vague "is it good" verdict.

**Built entirely on free-tier infrastructure** — Gemini API, self-hosted n8n, Airtable, and Google Sheets. Reproducible by anyone at zero cost.

---

## Why this project

Most AI extraction demos stop once the extraction works. This project asks the next question: *how do you know if it's actually reliable, and does it stay reliable over time?* Building an evaluation harness — a small gold-labeled dataset, an LLM-as-judge comparing extractions field by field, and a metrics log that tracks accuracy over time — is what separates "I connected an LLM to my CRM" from "I built something I could trust with real business data." This is the most differentiating piece across everything in this portfolio, precisely because almost nobody builds it.

## Architecture

### Part 1 — Core Extraction Pipeline (runs per call)

```
Call transcript submitted (form)
        ↓
Gemini: extract deal stage, buying intent, objections, competitors,
        next steps, budget, decision makers, pain points, sentiment
        ↓
Parse + validate JSON (malformed output → Slack alert, not silent failure)
        ↓
Airtable: create/update CRM record
        ↓
Google Sheets: log every extraction (this becomes Part 2's dataset)
        ↓
Slack: confirmation summary
```

### Part 2 — Evaluation Harness (runs weekly, separate workflow)

```
Schedule Trigger (weekly)
        ↓
Read hand-labeled gold dataset + AI extraction log (Google Sheets)
        ↓
Join by call_id
        ↓
Build a per-call comparison prompt (all 9 fields judged together, not one call per field)
        ↓
Batch to respect free-tier rate limits, with automatic retry on transient server errors
        ↓
Gemini-as-judge: score every field for the call in a single response
        ↓
Flatten back into per-field results, aggregate into accuracy percentages
        ↓
Log to a running metrics-over-time sheet
        ↓
Slack: weekly accuracy summary
```

## Tech stack

| Component | Tool | Why |
|---|---|---|
| Orchestration | n8n (self-hosted) | Free, unlimited executions |
| Extraction + judging | Gemini 3.6 Flash | Free tier, reliable structured JSON output |
| CRM | Airtable | Free tier, transparent — reviewers can see the raw structured output directly |
| Gold dataset + metrics log | Google Sheets | Free, simple to hand-edit and inspect |
| Notifications | Slack | Free workspace tier |

## Key design decisions

**Why field-level scoring instead of one overall "is this extraction good" judgment?**
A single quality score hides exactly where a system is weak. Scoring each of the 9 extracted fields independently means the eval can surface something like "the model is excellent at identifying deal stage but consistently weak on budget extraction" — actionable signal a single aggregate score would completely bury. The real validation run below demonstrates exactly this: `budget_mentioned` and `decision_makers_identified` scored 0% while every other field scored 100%, on the very first call evaluated.

**Why a hand-labeled gold dataset instead of trusting the model to grade itself against nothing?**
An eval harness is only as credible as its ground truth. The gold dataset (`sample-data/sales_call_gold_labels.xlsx`) was built by reading each transcript and writing down what a human believes the correct extraction is — independently, before ever looking at what the AI produced — so the comparison actually means something.

**Why the evaluation architecture changed mid-build: one Gemini call per call, not per field**
The original design scored each of the 9 fields with a separate Gemini call — 54 total calls for a 6-call gold set. In practice, this repeatedly hit Gemini's free-tier per-minute rate limit, even after adding pacing delays, a dedicated API key, and automatic retries on transient server errors. Rather than continuing to tune around the limit, the design was restructured to send all 9 fields of a single call to Gemini in one request, dropping the total from 54 calls to 6 — a 9x reduction. This wasn't just a workaround for a rate limit; it's a better design regardless of quota, since it reduces cost and latency for any real deployment. Debugging this taught a concrete lesson about API quota pooling: creating a new API key alone did not grant a separate quota allocation, since Google pools quota at the underlying project (or account) level — a detail worth knowing before assuming multiple keys mean multiple quotas.

**Why the request body is built in a Code node instead of directly in the HTTP node's expression field**
Long, multi-line prompts with embedded quotes are fragile to hand-type directly into n8n's JSON expression editor — a single stray or "smart" quote silently breaks the whole request. Building the prompt string in a Code node with a JavaScript template literal, then passing the single resulting string into the HTTP node, sidesteps this entirely and is far more robust for any prompt long enough to be worth writing.

## Current status — first successful validation run

After the redesign above, a validation run completed successfully end-to-end for the first time. The screenshot below shows real, unedited output from the metrics sheet:

| field | accuracy | correct | wrong |
|---|---|---|---|
| deal_stage_signal | 100% | 1/1 | — |
| buying_intent_score | 100% | 1/1 | — |
| objections | 100% | 1/1 | — |
| competitors_mentioned | 100% | 1/1 | — |
| next_steps | 100% | 1/1 | — |
| **budget_mentioned** | **0%** | 0/1 | 1/1 |
| **decision_makers_identified** | **0%** | 0/1 | 1/1 |
| key_pain_points | 100% | 1/1 | — |
| sentiment | 100% | 1/1 | — |

This reflects **one gold-labeled call evaluated so far**, not the complete 6-call gold set — the immediate next step is running the full batch now that the pipeline completes reliably. Even from a single call, the eval already did its job: it surfaced two fields worth investigating further (likely a prompt clarity issue around how budget figures and named decision-makers should be formatted) rather than reporting one undifferentiated "looks fine" result.

## What I'd build next

- Complete the full 6-call gold-set evaluation and investigate the `budget_mentioned` / `decision_makers_identified` scoring gap specifically
- A confidence-calibration check: have the extraction step output its own per-field confidence, then verify whether high-confidence answers really are more accurate
- A/B testing of prompt variants against the same gold set before rolling changes out
- Expanding the gold set incrementally as new real calls come in

---

Part of a broader portfolio of AI automation projects — see the [Invoice Auditor](../invoice-auditor), [Research Report Generator](../research-report-generator), and [Self-Healing Pipeline](../self-healing-pipeline).
