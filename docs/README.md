# SplitBuys documentation

**Start with the [feature audit](03-feature-audit.md)** to see what is already built and which changes to prioritize. For the settlement algorithm, start with the [five-person example](01-splitwise-research.md#a-case-where-the-difference-matters), then read the [proposed exact planner](05-lld.md#proposed-exact-planner).

| Document | Question it answers |
|---|---|
| [01 · Splitwise research](01-splitwise-research.md) | How do shared bills, settlement and debt simplification work? Which reference features apply here? |
| [02 · Product requirements](02-prd.md) | Who uses SplitBuys, what should they be able to do and how will we know it works? |
| [03 · Feature audit](03-feature-audit.md) | Which requirements are implemented, partial, open or optional? What evidence and test scenarios support that assessment? |
| [04 · High-level design](04-hld.md) | How do the browser, API, storage, external services and deployment environments fit together? |
| [05 · Low-level design](05-lld.md) | What are the HTTP contracts, database relationships, transaction rules, algorithms and test cases? |

## Key findings

- SplitBuys already supports four allocation modes, partial repayments, UPI detail sharing with the payer, spending insights, expense history and offline expense submission.
- The current planner reduces payments but cannot guarantee the fewest transfers. The proposed solver proves the minimum for small unrestricted groups. Friends and reminders must use the same plan.
- Prioritize [correction, replay and stale payment scenarios](03-feature-audit.md#reproducible-risk-scenarios) before expanding the feature set.

## How to interpret the review

The baseline is the local checkout of [SplitBuys at 18c1d93](https://github.com/dev-aayushvats/splitbuys/tree/18c1d93) on 26 December 2026. Evidence comes from static review of source, migrations, tests and deployment files. No production access or runtime test results are assumed. The research note links to public sources. The PRD, delivery order, quality targets and proposed design changes are recommendations for team review.

Requirement IDs connect the PRD to the audit. When a feature changes, update the relevant audit row with the revision and test evidence, then revise the design if the contract or storage changed. Use a Mermaid-capable Markdown viewer for the diagrams.
