# Grounded DI token efficiency research

This repository collects bounded Grounded DI comparisons. The [ten-study portfolio](Grounded_DI_Ten_Study_Public_Efficiency_Report_Verifiable.pdf) is the earlier historical and controlled-workload series. The [December 24 synthetic comparison and local-delivery replay](studies/2026-12-24-grounded-di-token-efficiency/README.md) and the [December 25 handoff studies](studies/2026-12-25-handoff-efficiency/README.md) are subsequent experiments with different tasks and denominators.

| Series | Principal observation | Scope |
| --- | --- | --- |
| Ten-study portfolio | Estimated API cost was $1.05030 direct and $0.41559 with Grounded DI, a 60.4% reduction across the selected matched cohorts. Pooled reported reasoning tokens fell from 27,283 to 2,404, while total remote tokens rose 12.7%. | 39 accepted checkpoints per path; estimates include hosted computation fees and exclude local operating costs. Displayed per-study costs are rounded, so their sum may differ from the reported pooled total by $0.00001. |
| December 24 synthetic ten-question comparison | Direct estimated API cost was $0.297551 versus $0.045706 for native calculation plus GPT, 84.6% lower including eight estimated hosted sessions. Token-only savings were 20.6%; pooled reasoning rose from 1,308 to 3,555. | 10/10 accepted per path, one run per question. One question used 14 versus zero reported reasoning tokens. [Results](studies/2026-12-24-grounded-di-token-efficiency/di92/RESULTS.md) · [paired CSV](studies/2026-12-24-grounded-di-token-efficiency/di92/pairs.csv). |
| December 24 local delivery | The ten structured results were reproduced with zero remote API calls. | [Offline report](studies/2026-12-24-grounded-di-token-efficiency/local-delivery/offline-results.md) · [168 budget-boundary cases](studies/2026-12-24-grounded-di-token-efficiency/local-delivery/boundary.csv). Forty deliberately altered test records were rejected. Local costs were excluded. |
| December 25 handoff studies | Compact verified handoffs cost 25.0%, 25.6%, and 13.5% less than full handoffs in three separate nine-call experiments. | Three repeats per arm in each study; acceptance, cache behavior, and prompt ambiguities differ. [Study index](studies/2026-12-25-handoff-efficiency/README.md). |

The matched studies used the stated GPT model and reasoning setting within each experiment, frozen synthetic inputs, local calculations or source-bound results where applicable, and explicit acceptance checks. Read each report for its tool allowance, pricing assumptions, retry accounting, and limitations. The cohorts are not interchangeable or a representative sample of customer traffic. API estimates are not invoices; local computation, electricity, engineering, infrastructure, and subscriptions are outside these comparisons. Reported token counts do not measure physical energy use.

The public release omits raw private inputs, exact prompts, provider receipts, and runtime implementation. Those omissions limit independent reproduction. No production-wide cost or capability claim follows from these studies.

#GroundedDI #TokenEfficiency
