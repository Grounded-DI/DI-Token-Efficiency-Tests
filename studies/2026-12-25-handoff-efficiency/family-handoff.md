# Grounded DI handoff efficiency study

December 25, 2026. One frozen synthetic household appliance offer was assessed by the FastPath Family 2.0 local checker and replayed offline. The task required arithmetic and a short buyer explanation. GPT-6.2 Sol Medium received the same task, output limit, and no external tools in three workflows. Each workflow ran three times in rotating order. The only prompt difference was the supplied evidence payload. Direct received raw offer data. Full handoff received raw data plus the verified local result. Compact handoff received a summary with the verified result and material limits. The raw input, exact prompts, implementation, and provider receipts are retained privately.

| Workflow | Accepted / calls | Input tokens | Cached input | Reasoning tokens | Other output tokens | Tool charges | Estimated API cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct | 0/3 | 1,263 | 0 | 0 | 366 | $0 | $0.006186 |
| Full handoff | 3/3 | 1,596 | 0 | 0 | 356 | $0 | $0.006752 |
| Compact handoff | 3/3 | 777 | 0 | 0 | 351 | $0 | $0.005064 |

**Observed result.** Compact handoff cost 25.0% less than full handoff for this three-run sample, with both meeting all acceptance checks. Its input count was 51.3% lower. The estimated total for all nine calls was $0.018002. All nine calls completed. There were no cache hits or tool calls. All nine reported zero reasoning tokens, so this study measures input and other output cost rather than reasoning-token reduction.

The frozen rubric defined “known subtotal” as all known costs over the stated horizon. Each direct answer instead reported the upfront amount in that field while correctly giving the recurring charges, remaining budget, unknown landed total, HOLD status, and WAIT recommendation. Those three responses failed the frozen field-level rule. The direct prompt did not define the term explicitly, so this difference also exposes a prompt ambiguity. It does not establish that local calculation generally improves model accuracy.

The local checker reported a known subtotal of $177.88, twelve $5.49 charges totaling $65.88, $22.12 of room before shipping, and an unknown landed total. It held the decision because shipping was unknown. The offline replay reproduced the same result and receipt hash. All full and compact responses preserved that conclusion and explained that a shipping quote is needed before deciding.

The estimated charges apply the model rates of $2 per million ordinary input tokens and $10 per million output tokens, with cached-token rates applied if observed. See the [model pricing reference](https://developers.openai.com/api/docs/models/gpt-6.2-sol). Local computing, electricity, engineering, infrastructure, and subscription costs are excluded. This single synthetic case with three repeats per arm does not establish a general savings rate. No production runtime was changed.
