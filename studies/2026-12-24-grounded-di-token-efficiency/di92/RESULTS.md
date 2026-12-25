# Grounded DI | Ten synthetic questions on GPT-6.2 Sol Medium | December 24, 2026

The recurring-cost question cleared the threshold. On a $200 budget the $100 item, $12 fee, $8 shipping and twelve $7.15 charges totaled $205.80. All three returns matched exactly, including BLOCKED and NONE for action authority. The direct model used 14 reasoning tokens, the native Family checker plus a short model handoff used 0, and the handoff with the full Family card used 22. This was a 100% reduction of 14 reported reasoning tokens in one comparison. The native calculation happened locally. No money was spent on an item.

Across 10 synthetic questions all 30 responses passed exact JSON grading. Of 20 paired comparisons, 18 had positive direct counts. One cleared 92%. Missing shipping started at zero and stayed at zero on both comparisons. On the eight weather, water and math questions the best reduction was 18.71% (155 to 126, irregular water trend). No repeated trials. The direct baseline is shared between the two comparisons for each question.

| Sol Medium workflow | Reasoning | All remote tokens | Token estimate | Hosted sessions | Total estimate |
|---|---:|---:|---:|---:|---:|
| Direct | 1,308 | 18,399 | $0.057551 | 8 | $0.297551 |
| Native plus short handoff | 3,555 | 7,185 | $0.045706 | 0 | $0.045706 |
| Native plus Family card | 6,761 | 47,703 | $0.152406 | 0 | $0.152406 |

Combined estimated spend was $0.495663. The short handoff reduced estimated token-only cost by 20.6% and estimated cost including hosted sessions by 84.6% relative to direct. Its pooled reasoning count increased by 171.8%. The full card increased pooled reasoning by 416.9%. No cache hits were reported. No inference about general production performance follows.

## How to read the comparisons

Each question ran once per workflow. Direct GPT had optional hosted Python. Both Grounded DI workflows supplied the raw inputs and the locally computed answer to the model. In pairs.csv, native means the short reporting instruction, and family adds the FastPath Family 2.0 operating instructions. Negative reductions mean more reported reasoning tokens. Blank percentages indicate zero direct reasoning tokens.

The estimates use $2 per million ordinary input tokens, $2.50 for short cache writes, $5 for extended cache writes, $0.10 for cached reads and $10 per million output tokens including reasoning. Eight hosted sessions at an assumed $0.03 each accounted for $0.24 of the direct estimate. Local computing costs are excluded. Reported reasoning tokens exclude local and hosted Python computation. These figures describe this sample only.
