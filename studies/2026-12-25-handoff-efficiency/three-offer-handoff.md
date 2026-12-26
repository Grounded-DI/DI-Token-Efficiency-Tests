# Grounded DI three-offer handoff study

December 25, 2026. One frozen synthetic comparison used three household-appliance offers, 12 months of recurring charges, a hard $190 all-in budget, and an unknown shipping fee on Offer B. An isolated FastPath Family 2.0 checker assessed each offer. An independent integer-cent calculation and offline replay agreed. The model task required the known totals, an eligible offer, the cheapest-offer decision, three shipping thresholds, and a short explanation.

Each arm ran three times in balanced order with GPT-6.2 Sol Medium, the same output limit, and no tools. Direct received all raw records. Full handoff received the same records plus verified local results. Compact handoff received a verified summary retaining the material numbers and limits. Exact prompts, raw inputs, code, provider receipts, and request identifiers remain in the private audit package.

| Arm | Frozen-rubric accepted | Input tokens | Cached input | Cache writes | Reasoning tokens | Other output tokens | Tool charges | Estimated API cost | Cost per accepted answer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Direct | 1/3 | 3,294 | 2,190 | 1,095 | 224 | 546 | $0 | $0.0106745 | $0.0106745 |
| Full handoff | 3/3 | 4,128 | 2,746 | 1,373 | 128 | 547 | $0 | $0.0104751 | $0.0034917 |
| Compact handoff | 3/3 | 1,368 | 0 | 0 | 0 | 506 | $0 | $0.0077960 | $0.0025987 |

**Observed comparison.** Compact handoff used 66.9% fewer input tokens and cost 25.6% less than full handoff. Both passed every frozen acceptance check. Compact reported zero reasoning tokens on each of its three calls. Its cost per accepted answer was $0.0025987 versus $0.0034917 for full handoff. Across all nine attempts the estimated API cost was $0.0289456.

The local results were A $187.00 and eligible, B $160.00 in known costs with shipping unknown, and C $203.00 and over budget. The cheapest overall offer remained unresolved. B would be strictly cheaper than A with shipping of at most $26.99, tie A at $27.00, and remain within the $190 cap at shipping of at most $30.00. No purchase occurred or was authorized.

**Direct-arm ambiguity.** Two direct answers gave $29.99 as the largest shipping charge “under” budget and explicitly recognized that $30.00 would equal the $190 cap. The frozen rubric interpreted the hard cap as allowing equality and required $30.00. The direct prompt used “under budget,” which permits a stricter reading. Under that reading all three direct answers are substantively consistent, making its cost per accepted answer $0.0035582. The frozen-rubric scores above are retained, and this wording issue prevents an accuracy claim against the direct arm.

The estimated costs use the [GPT-6.2 Sol model rates](https://developers.openai.com/api/docs/models/gpt-6.2-sol) of $2 per million ordinary input tokens, $0.10 per million cached reads, applicable cache-write rates, and $10 per million output tokens. Reasoning tokens are included in output. Reported cache behavior differed among arms. Local computation, electricity, engineering, infrastructure, and subscriptions are excluded. One synthetic case with three calls per arm does not establish a general savings rate or energy efficiency. No production software was modified or study published.
