# LLM evaluation — methods, evidence and limitations

[Home](../README.md) · [NPC memory](npc-memory.md) · [Development log](development-log.md)

The following evidence summarizes separate historical experiments. No fresh inference or test execution was performed to prepare this portfolio. Development measurements are not independently reproduced unless explicitly reported as such; reviewer type is unspecified for some historical records.

## Live-model gameplay

### Expanded 48-turn workload (December 31, 2026)

Development reports record three GPT-backed playthroughs reaching endings in the expanded 48-turn game. A follow-up reports two completed sessions with 375 and 387 recorded model calls. These may overlap the three playthroughs and must not be counted as two additional completions. The observed workload motivated an increase to the default inference allowance; it does not demonstrate that the new allowance suffices for all strategies.

The reports do not establish the exact live-play build or model identifier, generation settings, token totals, latency or cost for these sessions. No controlled comparison with the historical 36-turn Gemini sessions, independent reproduction, or inference rerun after the budget change is documented. No model-quality, autonomy, or release claim follows from completion alone.

### Historical 36-turn workload

Three developer-reported Gemini browser sessions completed 36 turns each on December 17–18, 2026.

| Session | Model calls | Estimated cost | Actions | Mean / p95 action wait |
| --- | ---: | ---: | ---: | ---: |
| A | 268 | $0.2477 | 72 | 1.25 / 3.17 s |
| B | 250 | $0.2404 | 70 | 1.32 / 4.44 s |
| C | 245 | $0.2234 | 69 | 1.19 / 3.03 s |

Separate December 16 scripted-player run: 36 turns, 250 model calls, $0.2350 estimated cost, mean/p95/max player-turn waits 1.9/4.0/8.4 seconds, 5.2 minutes cumulative model-call time. Different snapshot and timing method; not directly comparable. Neither experiment was independently reproduced on the current integrated baseline. Estimated costs are not invoices. Action counts include no-turn actions, and waits are not pure inference latency.

## Local memory representation pilot (December 6)

Quantized 35B-class MoE model through Ollama; two personas, four paired scenarios, six preparation and twelve comparison calls. All 18 completed without retries or paid calls.

| Representation | Exact recall | Explicit source | Both |
| --- | ---: | ---: | ---: |
| Conversation history | 2/4 | 3/4 | 2/4 |
| Structured JSON | 3/4 | 3/4 | 3/4 |
| Natural-language projection | 2/4 | 1/4 | 1/4 |

Two blinded reviewers agreed on 96/96 scoring cells (12 responses × 8 criteria); agreement is not accuracy. Four paired scenarios, repeated exposure and input length differences prevent a robust superiority claim. The preparation harness independently reproduced 75/75 offline tests; this does not establish semantic success. Full details: [historical research record](archive/2026-12-30/docs/development-roadmap.md#memory-representation-and-source-attribution).

## Failure analysis (December 5)

- Initial acceptance run stopped at call 6 of 50 after a recall failure. A separate 24-call diagnostic produced 0/6 then 5/6 exact recall with changed question wording, below the 6/6 target.
- Formal retest stopped at 38 of 72 calls. Modified question conditions yielded 3/6 and 6/6 exact recall, but only 1/6 combined recall and explicit attribution each.
- Following a memory-pressure interruption, an independent diagnostic rerun completed 20/20 responses; exact recall 4/16, explicit source 2/8, both 1/8. No retries, remote calls or technical failures. Omitted explicit attribution is not proof of an internally incorrect source.

The acceptance gate remained failed and formal isolation testing was incomplete. See [original diagnostic record](archive/2026-12-30/README.md#live-npc-recall-failure-analysis--2026-12-05).

## Local model comparison

Anonymized 35B-, 12B- and 1.2B-class candidates had warm short-response medians of 1.347, 1.921 and 0.290 seconds, respectively (20 samples each). Time to first token medians were 0.297, 0.169 and 0.025 seconds (19 samples each). Runtime, quantization, templates and cache conditions differed; this is not a controlled speed ranking. Separate synthetic dialogue probes revealed output-length truncation and weak persona differentiation. Valid JSON did not guarantee authorized or grounded actions. [Original model comparison](archive/2026-12-30/README.md#local-npc-model-comparison--research-records-consolidated-2026-12-19).

## Proposed fixed-build evaluation

1. Prepare spoiler-free synthetic cases with explicit facts, recipient knowledge and expected permissions.
2. Freeze case version, model identifier, prompts, sampling settings, context limits and resource budget.
3. Run identical isolated sessions across models, including no-player and repeated-start controls.
4. Score exact recall, explicit source, persona consistency, knowledge-boundary violations and valid committed actions separately. Use blinded scoring, distinguish human from AI reviewers, and disclose disagreement.
5. Record call attempts, latency quantiles, tokens, estimated cost, completion, refusal and failure categories.
6. Publish sanitized aggregates, methodology, reproducible examples and limitations where safe.

This protocol is proposed. No Grok run, controlled current-build cross-model benchmark, public executable harness or statistical generalization is claimed.
