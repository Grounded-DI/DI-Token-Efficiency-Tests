# Grounded DI token efficiency, fresh three-offer comparison

December 25, 2026. A new synthetic three-offer shopping case used a hard $215 all-in budget, twelve months of recurring costs, and unknown shipping on Offer B. The prompt stated explicitly that a cost **at or below** $215 qualifies. FastPath Family 2.0 calculated offer totals locally. A separate integer-cent calculation and offline receipt replay matched the result.

Each arm ran three times in balanced order on GPT-6.2 Sol Medium with the same task, output limit, and no tools. Direct received raw offers. Full handoff received the raw offers plus the verified local results. Compact handoff received a verified summary with the known totals and limits but **without the requested shipping thresholds**. The model had to derive those thresholds. Private evidence retains the complete prompts, raw inputs, hashes, local code, provider receipts, and each answer.

| Arm | Accepted | Input tokens | Cached input | Cache writes | Reasoning tokens | Other output tokens | Tool charges | Estimated API cost | Cost per accepted answer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct | 3/3 | 3,321 | 2,208 | 1,104 | 59 | 493 | $0 | $0.0085188 | $0.0028396 |
| Full handoff | 3/3 | 4,155 | 2,764 | 1,382 | 0 | 495 | $0 | $0.0086994 | $0.0028998 |
| Compact handoff | 3/3 | 1,269 | 0 | 0 | 0 | 499 | $0 | $0.0075280 | $0.0025093 |

Compact handoff cost **13.5% less than full handoff** and **11.6% less than direct** in this sample, with all nine answers passing the same frozen acceptance rule. Compact used 69.5% fewer input tokens than full handoff. Total estimated API spending across all nine calls was **$0.0247462**.

The verified totals were Offer A $203 and eligible, Offer B $179 in known costs with shipping unknown, and Offer C $227 and over budget. The cheapest overall decision remained on hold. All nine answers correctly gave $23.99 as B's maximum shipping to remain strictly cheaper than A, $24 as the tie, and $36 as B's maximum shipping to stay at or below the budget. No purchase was made or authorized.

Reported reasoning was zero for all full and compact calls, while direct used 59 reasoning tokens across three calls. These reported counts exclude the local calculation. Cache behavior differed by arm, so this small study cannot establish a general cost ranking. The estimated charges use $2 per million ordinary input tokens, $0.10 per million cached reads, applicable cache-write rates, and $10 per million output tokens including reasoning. Local computing, electricity, engineering, infrastructure, and subscription costs were excluded. No production software was changed or result published.
