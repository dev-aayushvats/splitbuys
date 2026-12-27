# Feature coverage and remaining work

[Documentation](README.md) · [PRD](02-prd.md) · Source snapshot `18c1d93` · 26 December 2026

**Implemented** means the principal flow exists in source. **Partial** indicates a specific gap against the PRD. **Open** means no end-to-end implementation was located. **Candidate** denotes optional future scope. This is a static review of controllers, services, migrations, screens and test cases. A test name is evidence of intended coverage, not a passing result. Live deployments, data, GitHub issues and other branches were outside the review.

**Current position.** A group can already record and divide expenses, discuss changes, inspect simplified balances, share a plan and record partial payments. The next work with the largest effect on trust is keeping balances complete after corrections, handling ambiguous payments and explaining how a recipient was chosen.

## Coverage by requirement

Source names below are relative to the [backend packages](../backend/src/main/java/com/splitbuys/backend/), [backend tests](../backend/src/test/java/com/splitbuys/backend/) and [web source](../web/src/). The [LLD](05-lld.md) maps these flows to API calls.

| ID | State | Evidence and behavior | Remaining work or verification |
|---|---|---|---|
| ACC-1 | Implemented | `auth/OtpService`, `TokenService`, `Login.tsx`, `Name.tsx`, `AuthApiTest`, `OtpConcurrencyTest`. Email code and JWT session. | Exercise real delivery, expired sessions and a join link through first login. |
| ACC-2 | Implemented | `Profile.tsx`, `DeleteAccount.tsx`, `AccountService`, `AccountDeletionApiTest`, `UpiApiTest`. Per-group zero check, identity removal and token invalidation. | Verify cached sign-out and document retained history and backups for users. |
| GRP-1 | Implemented | `GroupService`, `Join.tsx`, `MembersTab.tsx`, `GroupApiTest`. Create, rename, preview, join, rotate invitation. | Test opening an invalidated link on a second device. |
| GRP-2 | Implemented | Membership check, removal, leave, sole-member delete, final departure purge. `GroupApiTest` covers outsider and balance cases. | Check confirmation copy and concurrent changes. |
| GRP-3 | Partial | Departure requires zero. Undo checks for missing participants. Ordinary expense and settlement deletion paths do not check the resulting former-member net. | Run scenario A below and enforce the invariant for every monetary write. |
| EXP-1 | Implemented | `ExpenseForm.tsx`, `ExpenseRequest`, `LedgerService.revise`, `CategoryApiTest`. One payer, selected members, eight categories and client category suggestions. | Test a payer who consumes nothing. |
| EXP-2 | Partial | `splits.ts`, `SplitCalculator` and corresponding tests implement four modes. Equal hint uses floor division. | Show actual remainder recipients and complete preview for all modes. |
| EXP-3 | Partial | `HistorySheet.tsx`, `HistoryLog`, `HistoryApiTest`. Actor snapshots, latest edit undo, one-time restoration. Server entity versions exist. | Expose the read version to clients and reject stale form submissions. |
| EXP-4 | Open | Creation time drives reports. `ExpenseForm.tsx` reopens unequal splits as exact amounts. Persisted shares hold computed paise. | Store original inputs and purchase date, handle legacy entries and test month boundaries. |
| EXP-5 | Implemented | `Comments.tsx`, `CommentService`, `CommentApiTest`. Author deletion, caps and reassignment on restore. | Verify restored thread ordering on both databases. |
| BAL-1 | Implemented | `NetBalances`, `BalanceService`, `BalancesTab.tsx`, `LedgerApiTest`. Signed totals and group spend independent of paging. | Run conservation tests across corrections and departures. |
| BAL-2 | Partial | Group lists, expense detail and personal insights provide evidence separately. | Add a member-level reconciliation with four subtotals and a routing explanation. |
| SET-1 | Partial | [DebtSimplifier](../backend/src/main/java/com/splitbuys/backend/split/DebtSimplifier.java) clears valid inputs. [Tests](../backend/src/test/java/com/splitbuys/backend/split/DebtSimplifierTest.java) cover chains and the n − 1 bound. | Validate the complete vector before planning and fail visibly on residuals. |
| SET-2 | Implemented | `BalancesTab.tsx`, `upi.ts`, `reminder.ts`, `TransferDto`, `UpiApiTest`. Share, copy, adjustable amount, record. | Recheck UPI visibility across accounts, including cached data. |
| SET-3 | Open | Both `BalanceService` and `FriendService` call the greedy simplifier. The “shortest” comment in `BalanceService` overstates the guarantee. | Introduce one shared policy, exact solver, method labels and a boundary benchmark. |
| SET-4 | Partial | Keyed settlement creation, optimistic rollback and deletion exist. No settlement correction history or plan revision in the request. | Add review on changed or excessive amounts, correction log and ambiguous retry flow. |
| SET-5 | Partial | API accepts any two distinct members. Payment sheet starts from a suggested pair. | Add a separate actual-payment entry flow with preview. |
| SOC-1 | Implemented | `Friends.tsx`, `FriendService`, `FriendsApiTest`. Per-group plan edges sum to a friend total. | Verify equal and opposite amounts and plan changes across views. |
| SOC-2 | Implemented | `ReminderService`, `PushNotifier`, `BalancesTab.tsx` and `push/PushApiTest`. Validates current pair, throttles, offers manual sharing. | Check disabled and expired device subscriptions. Distinguish dispatch from delivery. |
| INS-1 | Implemented | `ActivityService`, `ExpensesTab.tsx`, `Activity.tsx`, `PaginationApiTest`, `SearchApiTest`. Text and category filters exclude payments from filtered activity. | Exercise loading, empty and error states and ties across page boundaries. |
| INS-2 | Implemented | `SpendingService`, `InsightsService`, `InsightsCard.tsx`, `InsightsApiTest`. Group categories, personal six-month series and monthly detail in IST. | Decide how historical purchases should appear after leaving a group. |
| SYN-1 | Partial | `outbox.ts`, `OutboxSync.tsx`, `Profile.tsx` and tests. New expenses queue on connection/server failure. Sign-out warns about unsent entries. | Resolve old ambiguous submissions and surface failed device storage. |
| SYN-2 | Implemented | `sw.ts`, `queryClient.ts`, `PushSync.tsx`, `Notifications.tsx`. Cached shell, selected persisted reads and optional push. | Test installed PWA offline, upgrade, reconnect and account switching on real devices. |
| OPS-1 | Partial | `BackupService`, `RestoreRunner`, `BackupApiTest` and [deployment notes](../deploy/README.md). PostgreSQL backup primitives exist. | Demonstrate retention, independent storage and timed restore. No operational results inferred. |
| EXT-1 to EXT-5 | Candidate | Current model is group-bound, single-payer, INR and manually posted. No user-facing export flow located. | Validate demand for direct bills, items, schedules, currencies and export separately. An operator backup contains other users' data and cannot serve as member export. |

## Reproducible risk scenarios

These are proposed tests based on code paths. They have not been executed.

### A. A settled person leaves, then a payment is removed

A pays ₹100 solely for B. B pays A ₹100 and leaves at zero. A deletes the payment. The ledger now implies A +₹100 and B −₹100, while the current roster contains only A. [BalanceService](../backend/src/main/java/com/splitbuys/backend/ledger/BalanceService.java) projects onto current members. One credit and no debtor produce an empty plan, which the screen interprets as settled. Test expense deletion and edits too. Reject the correction atomically if it would reopen a departed balance. Check each former member individually because two omitted balances could cancel.

### B. A saved expense loses its response

Simulate commit followed by connection loss. Keep the device offline past the server replay cleanup, then reconnect. The [outbox](../web/src/lib/outbox.ts) retains its key but [server replay records](../backend/src/main/java/com/splitbuys/backend/common/idempotency/IdempotencyService.java) become eligible for cleanup after 24 hours. A fresh execution could duplicate the bill. Require durable client-operation identity or an explicit reconciliation step for old uncertain requests. Do not identify duplicates by description and amount alone.

### C. The suggested payment changes while the form is open

Open A → B for ₹500. Another member records ₹300. Refresh the first device with the same pair now at ₹200. The payment input initializes from the original transfer and its component key uses only the pair. The API permits positive amounts above the current suggestion. Show the changed plan and ask what actually changed hands. Two members independently recording one real payment use different keys, so ordinary replay protection cannot settle that ambiguity.

## Suggested delivery order

1. **Protect balances** — cover A–C on SQLite and PostgreSQL, test overlapping writes and stale forms, and block inconsistent plans. Exit when ledger and roster invariants hold after each operation.
2. **Make amounts explainable** — add the final share preview, four-term balance detail and settlement correction log. Verify the PRD trip walkthrough with a first-time participant.
3. **Reduce transfers** — implement SET-3 behind a consistent group policy, compare to an independent small-case oracle and measure latency on Friends as well as Balances.
4. **Prove release readiness** — run the [CI workflow](../.github/workflows/ci.yml), device tests, access checks and restore drill. Review performance and product metrics before expanding scope.

For each change, record the tested revision, database profile, expected and actual balances and any remaining exception. Mark a feature verified only against that evidence.
