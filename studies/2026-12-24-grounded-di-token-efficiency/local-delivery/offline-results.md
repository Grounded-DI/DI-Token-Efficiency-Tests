# When the answer is already computed

**The ten structured results were ready before any model call.** Local software regenerated all ten and passed separate numerical and formatting checks. The resulting data matched all 30 accepted JSON objects from the earlier DI92 run. Equality is by field and value, with no requirement for identical whitespace.

| Path for the same ten outputs | Remote tokens | Estimated token charges | Estimated hosted sessions | Estimated API total |
|---|---:|---:|---:|---:|
| Earlier direct GPT with optional Python | 18,399 | $0.057551 | $0.240000 | $0.297551 |
| Earlier local result plus model | 7,185 | $0.045706 | $0 | $0.045706 |
| Earlier local result plus Family card and model | 47,703 | $0.152406 | $0 | $0.152406 |
| New local computation and JSON delivery | 0 | $0 | $0 | $0 |

The closest comparison removes only the final reporting call from the earlier short handoff. That call cost an estimated $0.045706 across ten cases, about $0.00457 per answer. This is the available API saving before any additional local overhead. The other two rows are alternative baselines and cannot be added to that figure. Earlier charges were recomputed from stored usage. The new offline trial involved no API use. Local costs are excluded.

Five runs of the ten-case local batch took a median 0.110 seconds including process startup and checks. All 40 deliberately altered fixtures were rejected. A separate 168-case budget sweep yielded 80 blocked, 44 on hold and 44 supported outcomes, all as expected. None granted purchase authority. These tests do not constitute production qualification.

**Routing recommendation.** Return a local result directly when the required output is a structured record, the source and calculation have passed checks, and all required fields are available. Preserve unknown values and authorization limits. For interpretation and follow-ups, evaluate the model separately. A lookup of a frozen answer is only a regression test. Production must calculate on the actual input.
