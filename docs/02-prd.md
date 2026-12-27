# SplitBuys product requirements

[Documentation](README.md) · Draft for team review · 26 December 2026 · [Implementation status](03-feature-audit.md)

## Product outcome

A friend organizing dinner should be able to invite the table, enter a bill once, let each person check their share and close the gathering with as few payments as practical. A group on a longer trip should be able to do the same after several purchases, corrections and partial repayments.

The release priorities below are recommendations based on the [research](01-splitwise-research.md) and repository review. They describe desired behavior, including work still to be done. The team has yet to approve priorities, thresholds and launch criteria.

### People and jobs

| Person | Job | Successful outcome |
|---|---|---|
| Organizer | Start a gathering and share a link in chat | Everyone joins the correct ledger without needing access to other groups |
| Person who paid | Attribute the purchase and exclude people who opted out | The group can verify the bill down to the last paisa |
| Participant | Check a surprising amount or challenge an entry | They can reconstruct the calculation, discuss it and see corrections |
| Debtor or creditor | Settle all or part of a balance | Each knows the counterparty, what was recorded and what remains |
| Operator | Protect access and recover data | A restore exercise reproduces the ledger and member totals |

One person can fill several roles. Groups use a trust model with equal member permissions. An operator has a separate administrative interface.

## Scope and priorities

**P0** is the proposed release gate for reliable INR group accounting. **P1** improves transparency and convenience, including the exact minimum feature. **P2** covers extensions that should be validated separately. Existing features must continue working even when their priority is lower. A release promoted as guaranteeing minimum payments must satisfy SET-3.

The baseline is a phone-first browser app for signed-in members, one group per shared context, one payer per expense and external payment recording. Money custody, bank verification, lending, automatic collection, advertisements and subscription billing are outside the proposed release.

## Functional requirements and acceptance criteria

### Join and manage a group

| ID | Priority | Required behavior and observable acceptance |
|---|---|---|
| ACC-1 | P0 | Sign in by email code, choose a name, return to the intended invite and sign out. An expired, wrong or reused code cannot grant access. Enforce request and attempt limits. |
| ACC-2 | P0 | Users can edit their name, save or remove their UPI ID and close their account with email confirmation. Closure blocks while **any** group balance is nonzero. On success invalidate access, remove personal profile fields and preserve other members' ledger references. |
| GRP-1 | P0 | Create, list and rename groups. A member can share or rotate a link. Show group name and member count before joining. Repeat joins create one membership. Old links stop working after rotation. |
| GRP-2 | P0 | Only members may read group data or change entries. Members can leave or remove another member only at zero net. Only the final member can delete the group. Warn before loss of group history. |
| GRP-3 | P0 | After departure, later corrections must keep former members at zero. Reject a change that would reopen a former balance and explain how to resolve it. Test concurrent departure and posting. |

### Record and correct purchases

| ID | Priority | Required behavior and observable acceptance |
|---|---|---|
| EXP-1 | P0 | Capture description, INR amount, one member payer, category and a nonempty subset of members. Attribute the action to the signed-in user independently of payer. Reject zero, negative, duplicate participants and unknown users. |
| EXP-2 | P0 | Offer equal, exact amounts, percentages and weighted shares. Require exact amounts to match the total and percentages to total 100. Allocate indivisible paise deterministically. Display a complete per-person preview matching the saved result. |
| EXP-3 | P0 | Members can edit or delete a bill and inspect actor, time and before/after amounts. Undo only eligible edits. Restore a deletion once with its discussion. A stale edit must prompt review before replacing newer data. |
| EXP-4 | P1 | Choose a purchase date separately from the recorded time. Preserve original percentage or weight inputs on reopen. Editing only the description leaves the allocation unchanged. |
| EXP-5 | P1 | Comment on a bill and delete one's own comments. Enforce length and volume limits. Discussion has no monetary effect. |

### Understand balances and settle

| ID | Priority | Required behavior and observable acceptance |
|---|---|---|
| BAL-1 | P0 | Show per-member signed net, personal group totals and total spent. Use explicit “owes”, “is owed” and “settled” text. Payments change net balances and leave total spending intact. Unloaded pages count toward totals. |
| BAL-2 | P1 | For any member explain purchases paid, own shares, payments sent and received. Link to contributing entries. Explain rerouting when the suggested payee differs from the original payer. |
| SET-1 | P0 | Suggest positive transfers from debtors to creditors within one group. Applying the entire plan clears every member. Recompute after every ledger change. An empty valid plan shows everyone settled. Inconsistent data must surface an error. |
| SET-2 | P0 | Share the suggested plan without UPI IDs. Permit a full or partial external payment record with sender, recipient and actual amount. Show recipient UPI only to the assigned payer. Opening or copying details never records a payment. |
| SET-3 | P1 | For up to 16 nonzero members, propose the fewest unrestricted transfers and identify the result as exact. Above the agreed bound label the plan simplified. Same input and policy yield the same ordered transfers everywhere. See [algorithm](05-lld.md#proposed-exact-planner). |
| SET-4 | P0 | Require review if a suggestion has changed or payment exceeds the recommended amount. Keep a trace of corrections including actor and reason. Distinguish a user record from independent payment confirmation. Prevent duplicate retries of one action. |
| SET-5 | P1 | Let a member record an actual transfer outside the suggested pairs. Show both resulting balances before confirmation. Reject self-payments and outsiders. |
| SOC-1 | P1 | Show friends derived from current groups with per-group amounts. Two opposite balances in different groups can sum to zero without clearing either group. |
| SOC-2 | P1 | A creditor can nudge a debtor on a current transfer. Respect opt-in and cooldown, offer a manual message when unreachable, and avoid claiming proof of receipt. |

### Find entries and keep working

| ID | Priority | Required behavior and observable acceptance |
|---|---|---|
| INS-1 | P1 | Browse group history and personal activity with pagination. Filter expenses by description and category. Distinguish no results, no activity and a failed load. |
| INS-2 | P1 | Report group spending by category and personal shares by month in India time. A reimbursement never counts as consumption. Show the source group when drilling into a month. |
| SYN-1 | P0 | A new expense entered during connection loss shows pending status. On reconnection submit with the same key. Expose refusals and recovery actions. Require reconciliation when retry safety has expired. Warn before losing a pending item. |
| SYN-2 | P1 | Install and reopen the app shell offline, identify cached data, support opt-in device alerts and refresh from the server after reconnection. Sign-out must isolate the next user. |
| OPS-1 | P0 | Restrict backup access to operators, document recovery for the production database, and verify a restore against ledger counts and balances before launch. |

### Later candidates

| ID | Priority | Scope and decision needed |
|---|---|---|
| EXT-1 | P2 | One-off friend bills and guest invitations. Decide how an unclaimed identity is verified and merged before allowing settlement. |
| EXT-2 | P2 | Multiple payers, per-person adjustments and itemized receipts. Contributions and line allocations including taxes and tips must each reconcile to the bill. Start with manual entry. |
| EXT-3 | P2 | Recurring bills and default splits. Require schedule ownership, preview, pause, end date, membership revalidation and exactly one posting per occurrence. |
| EXT-4 | P2 | Multiple currencies. Balance each group and currency independently. Require an explicit conversion rate, timestamp and rounding policy before supporting conversion. |
| EXT-5 | P2 | Export a member-authorized ledger with dates, contributions, shares and payments. Exclude private payment identifiers. Decide whether archived groups remain accessible. |

## Release quality and measurement

These proposed checks need a baseline run. No product analytics or production performance is inferred from source.

| Area | Acceptance gate or metric |
|---|---|
| Accounting | All test ledgers satisfy sum of shares = total and sum of member nets = 0 after every committed action. Replay all suggestions and assert zero residual for each member. |
| Usability | In a moderated trial, at least 8 of 10 first-time organizers complete the trip example and correctly explain the remaining balance without assistance. |
| Accessibility | Complete invite, bill entry and payment using keyboard and screen reader. Check visible focus, labelled inputs, text alongside colors, error focus and 200% zoom. |
| Responsiveness | Proposed p95 below 500 ms for warm balance reads and 1 s for expense writes under 20 concurrent users on a 20-member, 1,000-expense fixture. Include exact-planner boundary tests. Report cold starts separately. |
| Privacy | Exercise outsider, former member, unrelated member and payer roles. No cross-account cached data, OTPs in production logs, private UPI in shared plans or personal fields in metrics. |
| Durability | Rehearse backup recovery in isolation. Proposed recovery point within 24 hours and restoration within 4 hours. Set backup frequency and retention against measured restore times. |

Measure activation as new groups with two members and a first expense within 24 hours divided by groups created. Measure settlement completion among groups with outstanding balances at the start of a seven-day window that reach all-zero during it. Track reopened balances separately. For SET-3 compare exact and greedy counts on the same eligible snapshots. Use aggregate counts and timings, avoiding names, descriptions, invite links and raw balance vectors.

## End-to-end acceptance walkthrough

1. Create a trip, invite Bo and Chen, rotate the invite and confirm the old link fails for a fourth user.
2. Post the [dinner and cab](01-splitwise-research.md#worked-trip-ledger). Verify ₹1,500 spent and Chen → Asha ₹600. Confirm Bo sees no UPI identifier for that transfer.
3. Record ₹250 once, retry that request with its original key and refresh both users. Expect ₹350 outstanding. Reject Chen's attempt to leave.
4. Record ₹350, verify a zero plan and unchanged spending. Let Chen leave. Attempt a correction that would recreate Chen's debt and check GRP-3.
5. Separately run the five-person minimum example and an above-threshold fixture. Confirm labels, counts, Friends and reminders agree.

## Decisions for the team

- Confirm whether exact planning belongs in the first public release and approve a threshold after performance testing.
- Decide whether a third member can continue recording another pair's settlement, and whether recipient acknowledgement is desirable.
- Choose between blocking historical corrections involving departed people and requiring an explicit rejoin. The proposed default blocks changes that reopen debt.
- Set a policy for offline drafts on sign-out, retention of shared history and how long a closed group remains recoverable.
