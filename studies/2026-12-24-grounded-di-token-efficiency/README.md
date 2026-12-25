# Grounded DI token efficiency experiments — December 24, 2026

Two studies of ten synthetic questions using GPT-6.2 Sol Medium and local Grounded DI calculations. The paired model experiment used one run per condition. The later local delivery study reused the same ten questions.

| Workflow in the paired study | Accepted answers | Reported reasoning tokens | Estimated token charges | Estimated hosted sessions | Estimated API cost |
| --- | ---: | ---: | ---: | ---: | ---: |
| Direct GPT with optional hosted Python | 10/10 | 1,308 | $0.057551 | 8 × $0.03 | $0.297551 |
| Native calculation plus GPT | 10/10 | 3,555 | $0.045706 | 0 | $0.045706 |
| Native calculation plus GPT and Family 2.0 instructions | 10/10 | 6,761 | $0.152406 | 0 | $0.152406 |

The native calculation plus GPT path had **84.6% lower estimated API cost including hosted sessions** and **20.6% lower estimated token charges** than direct GPT. Its pooled reported reasoning count increased. On one recurring-cost question, reported reasoning fell from 14 to zero tokens with matching accepted answers. That is one observation with no repeated trial.

The local delivery follow-up reproduced all ten structured results with **zero remote API calls**. It passed 168 budget boundary tests and rejected 40 deliberately altered test records. Zero remote API charges do not mean zero operating cost. Local computation costs are excluded from every comparison.

## Study files

- [Paired comparison report](di92/RESULTS.md)
- [Individual paired results](di92/pairs.csv)
- [Local delivery report](local-delivery/offline-results.md)
- [Local budget boundary results](local-delivery/boundary.csv)

These estimates apply to the selected synthetic questions and pricing assumptions in the reports. They do not establish a company-wide savings rate or production qualification. The [earlier ten-study report](../../Grounded_DI_Ten_Study_Public_Efficiency_Report_Verifiable.pdf) used different matched cohorts.

#GroundedDI #TokenEfficiency
