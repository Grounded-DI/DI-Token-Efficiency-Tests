# Verified handoff experiments — December 25, 2026

Three separate synthetic shopping comparisons tested whether a compact, verified local handoff could reduce estimated API cost while preserving the requested answer. Each study used GPT-6.2 Sol Medium, three attempts per arm in balanced order, the same output limit and tools within that study, and a frozen acceptance rule. The arms were direct GPT, raw input plus verified local result, and a compact source-bound handoff. The [earlier ten-study portfolio](../../Grounded_DI_Ten_Study_Public_Efficiency_Report_Verifiable.pdf) and [December 24 experiment](../2026-12-24-grounded-di-token-efficiency/README.md) used different workloads and should be read separately.

| Study | Frozen-rubric acceptance (direct / full / compact) | Estimated API cost (direct / full / compact) | Compact versus full |
| --- | --- | --- | --- |
| [Single-offer household appliance](family-handoff.md) | 0/3 · 3/3 · 3/3 | $0.006186 · $0.006752 · $0.005064 | 25.0% lower |
| [Three-offer budget comparison](three-offer-handoff.md) | 1/3 · 3/3 · 3/3 | $0.0106745 · $0.0104751 · $0.0077960 | 25.6% lower |
| [Fresh three-offer comparison](fresh-three-offer.md) | 3/3 · 3/3 · 3/3 | $0.0085188 · $0.0086994 · $0.0075280 | 13.5% lower |

The first study reported zero reasoning tokens in all nine calls. In the second, direct, full, and compact used 224, 128, and zero reported reasoning tokens respectively. In the third, the corresponding counts were 59, zero, and zero. Reasoning tokens are part of output tokens; cached input is a subset of input, and token-class prices affect cost. No study establishes that a compact handoff always reduces reasoning.

Two studies exposed wording ambiguities in the direct prompts. The single-offer direct answers failed a frozen field definition that the direct prompt had not made explicit. In the first three-offer study, two direct answers used a strict reading of “under budget”; under that reading all three were substantively consistent. The frozen scores remain reported, but neither result establishes an accuracy advantage over direct GPT. The fresh three-offer study had 3/3 accepted in every arm; cache behavior differed by arm.

These are nine-call, synthetic experiments with no customer-workload sampling. Costs are estimated API charges, including reported token classes and any tool charges, with zero tool charges in these three studies. Local computation, electricity, engineering, infrastructure, and subscriptions are excluded. Public summaries retain the findings and limits; the raw prompts, inputs, code, request identifiers, and provider receipts remain private. This limits outside reproduction.

[SHA-256 manifest](SHA256SUMS.txt) covers the newly published research files.
