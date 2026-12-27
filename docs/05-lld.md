# Low-level design

[Documentation](README.md) · [High-level design](04-hld.md) · [Feature audit](03-feature-audit.md)

Sections 1–7 describe revision `18c1d93`. Sections 8–10 are proposals and verification plans. Source locations are relative to [Java packages](../backend/src/main/java/com/splitbuys/backend/) and [web source](../web/src/).

## 1. HTTP contracts

All paths below follow `/api/v1`. Replace `G` with `/groups/{groupId}`. The user API accepts JSON and a bearer token after sign-in. The server derives the actor from authentication. A body naming a payer supplies a ledger participant. It never sets the signed-in actor. See [web client](../web/src/lib/api.ts) and [ledger controller](../backend/src/main/java/com/splitbuys/backend/ledger/LedgerController.java).

| Method and path | Request and result |
|---|---|
| POST `/auth/request-otp`, POST `/auth/verify-otp` | Email, then email and code. Verification returns `token` and `user`. Defaults are ten minutes, 30 seconds between sends, five attempts and 30-day JWT lifetime. |
| GET, PUT, DELETE `/me` | Profile, update `name`, or confirm deletion with `email`. Successful deletion returns 204. |
| PUT, DELETE `/me/upi` | Set normalized `upiId` or clear it. Returns updated profile. |
| POST, GET `/groups` | Create with nonblank `name` up to 80 characters and return 201, or list memberships with own balances. |
| GET, PUT, DELETE `G` | Member detail, rename, sole-member deletion. |
| POST `G/invite/regenerate`, GET `/invites/{token}`, POST `/invites/{token}/join` | Rotate token, preview, join. `GroupService` generates 18 random bytes encoded as unpadded URL-safe Base64. |
| DELETE `G/members/me`, DELETE `G/members/{memberId}` | Leave or remove a settled member. Last departure purges the group. |
| GET, POST `G/expenses` | Page of bills, or create with `ExpenseRequest` and return 201 with `ExpenseDto`. |
| GET, PUT, DELETE `G/expenses/{expenseId}` | Fetch, replace inputs, delete. Child lookup includes the group. |
| GET `G/history`, GET `G/expenses/{expenseId}/history`, POST `G/history/{historyId}/undo` | Group history page, newest 50 changes to one bill, or resulting history event. |
| GET, POST `G/expenses/{expenseId}/comments`, DELETE `G/comments/{commentId}` | Thread, create with `text`, author-only removal. Up to 500 characters, 200 comments per bill and 100 per author in 24 hours. |
| GET `G/balances`, GET `G/summary` | Member nets, plan and total spend. Summary returns `totalPaise`, `mySharePaise` and category totals. |
| GET, POST `G/settlements`, DELETE `G/settlements/{settlementId}` | Payment page, create payment with 201, or remove an existing record. |
| POST `G/reminders` | `toUserId` identifies the debtor. Returns `delivered`, `amountPaise` and nullable `nextAllowedAt`. |
| GET `/me/friends`, GET `/me/activity` | Shared-group friend summaries and personal activity page. |
| GET `/me/spending`, GET `/me/spending/{month}` | Six-month category series and `yyyy-MM` detail in IST. Reject future or more than 24 months back. |
| GET `/push/config`, POST, DELETE `/push/subscriptions` | Enabled flag and public key. Register an endpoint with browser keys or unregister by endpoint. |
| GET, POST `/admin/backups` | List or create PostgreSQL backups using separate `X-Admin-Token`. No HTTP restore route. |

**Paging.** Expenses, settlements and group history use opaque `cursor` plus `limit` (1–100, default 50, web requests 30). Fetch limit + 1 IDs ordered by descending creation time then ID, fetch the selected rows with related data and rebuild the ID order. Return `{items, nextCursor}` with a null terminal cursor. Reset pagination when `q` or `category` changes. Expense search text is limited to 100 characters.

**Personal activity.** Restrict to current groups and entries involving the viewer as payer, participant, sender or recipient. Merge expense and settlement stamps by descending time, type and ID. Hydrate only the selected page. With a search or category filter, skip payments. See [ActivityService](../backend/src/main/java/com/splitbuys/backend/ledger/ActivityService.java).

**Errors.** `common/web/GlobalExceptionHandler` maps errors to problem JSON with `code`, `detail` and `requestId`. Validation returns 400, invalid authentication 401, missing or inaccessible groups 404, conflicts 409, throttling 429 and dependency failures 502. Unexpected errors use generic 500 responses. Refresh a conflict before retrying an edit. A timeout on an unkeyed write requires checking server state.

## 2. Logical data model

[SQLite migrations](../backend/src/main/resources/db/migration/sqlite/) reach V10 and [PostgreSQL migrations](../backend/src/main/resources/db/migration/postgresql/) reach V9 at this revision. Version numbers differ because SQLite has an additional early integrity migration. Both target the same business model.

```mermaid
erDiagram
    APP_USER ||--o{ GROUP_MEMBER : joins
    EXPENSE_GROUP ||--o{ GROUP_MEMBER : contains
    EXPENSE_GROUP ||--o{ EXPENSE : records
    APP_USER ||--o{ EXPENSE : pays
    EXPENSE ||--|{ EXPENSE_SHARE : allocates
    APP_USER ||--o{ EXPENSE_SHARE : owes
    EXPENSE_GROUP ||--o{ SETTLEMENT : records
    APP_USER ||--o{ SETTLEMENT : sends
    APP_USER ||--o{ SETTLEMENT : receives
    EXPENSE_GROUP ||--o{ EXPENSE_HISTORY : keeps
    EXPENSE_GROUP ||--o{ EXPENSE_COMMENT : contains
    EXPENSE_GROUP ||--o{ PAYMENT_REMINDER : scopes
    APP_USER ||--o{ PUSH_SUBSCRIPTION : registers
    APP_USER ||--o{ IDEMPOTENCY_KEY : owns
```

The diagram shows principal relationships. Actor references and the email-based OTP table are detailed below. Suggested transfers have no persistent table.

| Table | Keys, fields and lifecycle |
|---|---|
| `app_user` | ID, unique email, name, optional UPI, deletion timestamp. Closed users retain a row to preserve references. `UserDto` exposes ID, email and name to its recipients. `ProfileDto` includes private fields. |
| `expense_group`, `group_member` | Group ID, version, name, creation time and unique invite token. Composite membership key `(expense_group_id, members_id)` with reverse member index. No owner column. |
| `expense` | ID, version, group, creator, payer, description, amount, split type, category, creation time. Index on group and creation time. |
| `expense_share` | ID, expense, user and owed paise. Indexed by expense and user. Orphan removal replaces shares on edit. Expense deletion cascades to shares. |
| `settlement` | ID, group, creator, from user, to user, paise and creation time. Indexed by group and creation time. Independent of expense IDs. |
| `expense_history` | Group, logical expense ID, actor, action, time, before/after JSON and `restored_as`. History survives bill deletion. Snapshots reference user IDs. Group/time/ID and group/expense/ID indexes support two views. |
| `expense_comment` | Group, logical expense ID, author, text and creation time. Thread and author indexes support reads and caps. Restoration moves the thread. |
| `payment_reminder` | Group, sender, debtor, amount and time. Pair/time and sender/time indexes support cooldowns. |
| `otp_code` | Email, protected code value, attempts, creation and expiry. Email/time lookup can precede account creation. |
| `idempotency_key` | Unique user/key pair, operation fingerprint, response and creation time. Cleanup uses age. |
| `push_subscription` | Unique endpoint, owning user and browser key material. Remove obsolete devices on provider response. |

## 3. Expense creation and division

Example `POST /api/v1/groups/42/expenses` with header `Idempotency-Key: trip-dinner-0001`. IDs are fictional.

```json
{
  "description": "Dinner",
  "amountPaise": 10000,
  "payerId": 7,
  "splitType": "EQUAL",
  "category": "FOOD",
  "splits": [{"userId": 7}, {"userId": 11}, {"userId": 19}]
}
```

```mermaid
sequenceDiagram
    participant W as ExpenseForm
    participant C as LedgerController
    participant L as LedgerService
    participant I as IdempotencyService
    participant D as Database
    participant P as PushNotifier
    W->>C: POST expense and key
    C->>L: Authenticated actor, group, validated request
    L->>I: once with user, key, scope and input
    I->>D: Read replay record
    alt Same fingerprint already committed
        I-->>L: Return original DTO
    else New request
        I->>L: Execute create within transaction
        L->>L: Require membership and calculate shares
        L->>D: Save expense, shares and CREATED history
        L->>L: Publish ExpenseAdded
        L-->>I: ExpenseDto
        I->>D: Save replay response
        L->>D: Commit transaction
        L-->>P: After-commit event
    end
    L-->>C: ExpenseDto
    C-->>W: 201 and response
```

`ExpenseRequest` requires a nonblank description up to 120 characters, amount from 1 to 100,000,000,000 paise, payer, split type and a nonempty list. The payment amount uses the same bounds. A missing category defaults to OTHER on create and retains the old category on edit. Options are FOOD, GROCERIES, TRAVEL, STAY, UTILITIES, ENTERTAINMENT, SHOPPING and OTHER.

`LedgerService.revise` validates group membership and unique participant IDs in input order. The payer can be outside the split. [SplitCalculator](../backend/src/main/java/com/splitbuys/backend/split/SplitCalculator.java) uses checked integer arithmetic.

| Mode | Wire value per user | Calculation and rejection rule |
|---|---|---|
| EQUAL | Omit `value` | Give each selected member weight one. |
| EXACT | Integer paise | Each between zero and total. Require sum equal to total. |
| PERCENT | Decimal percent, e.g. 12.50 | Convert exactly to 1,250 basis points. Require 0–10,000 per entry and sum 10,000. |
| SHARES | Integer weight | Allow 0–1,000,000 each and require a positive total weight. |

For a proportional split, let T be total paise and W the sum of weights. Start each share at `floor(T × weight / W)`. Sort by descending `(T × weight) mod W`, stable in request order. Give one paisa to each of the first `T − sum(floors)` entries. Omit zero shares. The example yields 3,334, 3,333 and 3,333 paise. Member 7 is owed 6,666 paise. Complexity is O(p log p) time and O(p) space for p participants. Exact amounts need only linear validation.

`ExpenseDto` returns ID, description, amount, payer, creator, creation time, split type, category and calculated user shares. Original ratios cannot in general be reconstructed from rounded paise. Current unequal edits start in exact mode.

## 4. Balance and payment engine

[NetBalances](../backend/src/main/java/com/splitbuys/backend/ledger/NetBalances.java) combines four aggregates keyed by group and user. For each member i use integer paise throughout.

```text
net[i] = purchasesPaid[i] - allocatedShares[i]
       + settlementsSent[i] - settlementsReceived[i]

groupSpent = sum(expense.amountPaise)
```

A positive balance means the member should receive money. Each expense adds its total once and deducts the same amount via shares. Each settlement increases the sender's net and decreases the recipient's net equally. Therefore a complete group vector sums to zero. A sum of zero alone does not imply settlement. Every individual entry must be zero.

[BalanceService](../backend/src/main/java/com/splitbuys/backend/ledger/BalanceService.java) projects the aggregate onto current members with missing values defaulted to zero. [DebtSimplifier](../backend/src/main/java/com/splitbuys/backend/split/DebtSimplifier.java) puts positive credits and absolute debts in two max-heaps, breaking ties by smaller user ID. Pop one of each, transfer the smaller magnitude and reinsert any residual. Stop when either heap empties. With k nonzero members, a balanced input requires at most max(0, k − 1) transfers, O(k log k) time and O(k) extra space after scanning members. It does not validate that both heaps ended empty.

`BalancesResponse` contains `balances[{user,netPaise}]`, `settleUp[{from,to,amountPaise,upiId}]` and `totalSpentPaise`. Only the sender viewing the suggested transfer receives the payee's UPI ID when available. The [web UPI helper](../web/src/lib/upi.ts) applies a ₹1,00,000 display threshold. This is client behavior, not a universal provider guarantee.

Example `POST /api/v1/groups/42/settlements` with a new `Idempotency-Key` after user 11 pays ₹20 to user 7 outside the app.

```json
{"fromUserId": 11, "toUserId": 7, "amountPaise": 2000}
```

| Member | Before in paise | Change | After |
|---|---:|---:|---:|
| 7 | +6,666 | −2,000 | +4,666 |
| 11 | −3,333 | +2,000 | −1,333 |
| 19 | −3,333 | 0 | −3,333 |

The next plan asks 19 to pay 7 ₹33.33 and 11 to pay 7 ₹13.33. Spending remains ₹100. `SettlementDto` records ID, fromUser, toUser, amountPaise, createdBy and createdAt. The service checks two distinct current members, without requiring the actor to be either or the amount to match a suggestion. Deleting the row reverses its accounting effect on the next read.

**Consumers.** `FriendService` signs viewer-outgoing edges negative and incoming edges positive within each shared group. Include co-members with no direct edge as zero. `ReminderService` recalculates and looks for debtor → actor. Reject a missing edge with `NOTHING_OWED`. Enforce one per sender/debtor/group in 24 hours and 20 per sender over 24 hours. If no device is reachable, return false without consuming cooldown. True indicates dispatch was requested. Delivery runs asynchronously.

## 5. History, deletion and concurrency

| Action | Current transaction behavior |
|---|---|
| Create | Save live expense and CREATED snapshot. |
| Replace | Snapshot before revision. Replace the share collection. Record EDITED only on a meaningful snapshot change. |
| Delete | Record DELETED with previous state and remove live expense. |
| Undo edit | Require live expense and latest history entry. Revalidate original payer and participants. Apply previous snapshot and append REVERTED. |
| Undo deletion | Require an unrestored deletion and eligible members. Create a new expense, mark `restored_as`, move comments and append RESTORED. |
| Leave or remove | Require the target's net to be zero. Last departure purges group history, reminders, comments, expenses, shares and payments. |
| Close account | Confirm email, check every group separately, leave all, remove identity fields and clear codes, replay records and push subscriptions. Active-account validation rejects old tokens. |

Group and expense entities have optimistic versions. Overlapping persistence conflicts can yield `CONCURRENT_MODIFICATION`. A client that submits after another transaction has already finished can still overwrite a newer change because the update body has no expected version. Restoration uses a newly created row, which can also change the reporting month.

## 6. Client synchronization and replay

- `api.groupData` issues parallel requests for group, expenses, settlements and balances. `queries.ts` prefixes query keys with user ID. `queryClient.ts` uses 10-second freshness and a one-day persistence maximum for opted-in successful queries. History and activity are fetched separately.
- `mutations.ts` and `optimistic.ts` handle provisional changes, rollback and refetch. A provisional payment adjusts sender and recipient and reduces the matching suggestion. Only the server recomputes the full plan.
- `http.ts` has a 20-second per-attempt deadline. GET, HEAD and keyed writes can retry once after one second on transient transport failures or 502/503/504. Never infer failure solely from a lost reply.
- Group, expense and settlement creation accept an optional `Idempotency-Key` matching `[A-Za-z0-9_-]{8,64}`. [IdempotencyService](../backend/src/main/java/com/splitbuys/backend/common/idempotency/IdempotencyService.java) fingerprints scope and serialized request. Same user/key and fingerprint returns saved response. Different input returns `IDEMPOTENCY_KEY_REUSED`. A competing insert can return `REQUEST_IN_PROGRESS` and roll back. Replay retention is approximately 24 hours, subject to cleanup.
- On a network or server failure, a new expense can enter the local outbox. Flush one user's waiting entries oldest first with their original keys. A 500 keeps that entry pending and continues. Other temporary errors halt the run. Permanent refusals stay visible for discard. Storage failure can leave only an in-memory copy. No equivalent durable settlement queue was found.

## 7. Notifications

`ExpenseAdded`, `PaymentRecorded` and `ReminderSent` are published inside transactions. `PushNotifier` listens after commit and queues work on an in-process executor. Recipient selection uses group membership for expenses, the payment pair for settlements and the debtor for reminders, with message-specific filtering. Subscription endpoints are validated. Gone devices are removed. The service worker posts refresh messages to open windows and displays the notification. Dropped or delayed pushes leave the ledger unchanged.

## 8. Proposed exact planner and integration

### Proposed exact planner

**Contract.** An unrestricted, single-group INR input consists of unique user IDs and signed paise. Reject any absent member with nonzero ledger balance, invalid aggregate or nonzero sum before planning. Remove zeroes and sort by user ID. Return ordered transfers plus method and optimality metadata. The proposed cutoff is k ≤ 16 nonzero members, subject to benchmarks. An empty vector returns an empty exact plan.

**Why the optimum is k − b.** Let b be the largest number of disjoint nonempty zero-sum blocks partitioning the k members. In any settlement graph each connected component must sum to zero, since all its payments stay inside it. A component of size s needs at least s − 1 edges to connect it. Thus at least k − b transfers are necessary. Conversely, run the current heap matcher independently inside each block of a maximum partition. The total is at most k − b, meeting the bound. See [research and counterexample](01-splitwise-research.md#a-case-where-the-difference-matters).

**Subset dynamic program.** A permutation with b zero-sum prefixes defines b consecutive blocks by cutting after each such prefix. Every zero-sum partition can be ordered this way. For each subset maximize the number of zero-sum prefixes by choosing its last member. This avoids enumerating every partition explicitly.

```text
sum[0] = 0
best[0] = 0
for mask from 1 through (1 << k) - 1:
    j = lowest set bit index in mask
    sum[mask] = checkedAdd(sum[mask without j], net[j])
    i = member in mask maximizing best[mask without i]
        break ties by smaller user ID
    best[mask] = best[mask without i] + indicator(sum[mask] == 0)
    last[mask] = i

walk full mask backwards using last, removing one bit at a time
reverse the collected IDs to recover the permutation
cut a block each time its running sum returns to zero
run deterministic heap matching inside each block in order
verify transfer count equals k - best[full mask]
replay on a copy and require all residuals to be zero
```

Time is O(k × 2^k) and space O(2^k). For k = 16 there are 65,536 states and 524,288 candidate last-member checks. A long sum array plus two int arrays needs about 1 MiB of primitive payload per concurrent computation. Check the cutoff **before** constructing bit masks or allocating arrays. For larger inputs use deterministic greedy and label the result simplified. The minimum guarantee covers logical transfers with unrestricted pairs and amounts. Fees, blocked pairs and provider caps are separate constraints.

### Integration contract

1. Introduce one pure planning entry point in `split`. Both `BalanceService` and `FriendService` pass the same validated roster and policy. Reminders continue to derive from balances. Add private UPI data only after planning.
2. Extend the balances response with optional `planMethod` (`EXACT` or `GREEDY`), `optimal`, `policyVersion` and `ledgerRevision`. Legacy responses use neutral wording. Show “Minimum payments” only for a proven exact result. Never describe an invalid vector as fully settled.
3. Compute policy deterministically for a group. Avoid request-specific timeouts silently returning different recipients in Friends and Balances. If the eligible set is too expensive across groups, adjust the shared threshold before general release or cache by group, revision and policy version. Never share enriched viewer data across users.
4. When a plan changes, invalidate derived queries and check open forms. Recompute reminders on submit. Preserve all existing expense and settlement records.

## 9. Proposed changes for accounting integrity

| Risk | Design change | Failure contract |
|---|---|---|
| Corrections after departure | Serialize monetary writes and membership changes using one group revision. Recompute affected nets inside the transaction after flush. Check every former member individually plus zero sum. Read aggregates under a consistent snapshot or retry when the revision changes. | Roll back and return 409 `FORMER_MEMBER_BALANCE`. Existing invalid groups need operator review. |
| Stale edits | Return entity version with reads and require expected version on edit/delete. Include share-only changes when advancing it. | 409 `STALE_EXPENSE` with refetch and comparison before resubmission. |
| Payment changed | Include the viewed ledger revision and policy version on suggested payments. Compare against current plan before writing. Require explicit review for overpayment or a custom pair. | 409 `PLAN_CHANGED`. Preserve the typed actual amount for review. Replays of committed operations must resolve before stale-plan checks after authorization. |
| Missing correction audit | Append `settlement_history` with group, logical payment ID, actor, action, timestamp, reason and original values in the same transaction as a creation or correction. | Roll back both changes together. Corrections must never count twice in aggregate queries. |
| Old pending create | Persist a unique client operation ID per actor beyond replay cleanup, including a deletion marker. Until then hold old uncertain submissions for review. | Return prior outcome or require reconciliation. Never silently reinsert a deleted expense. |
| Changed split semantics | Persist ordered original inputs and purchase date separately from creation timestamp. For old bills use exact saved shares and label the date fallback. | Recalculate only on deliberate changes. Show each final rounded share before confirmation. |

These changes require paired Flyway migrations wherever storage changes. Deploy additive reads first, update both clients and API contracts, backfill verifiable fields only, then enforce new write preconditions. Include backup and restore coverage for each new table. The solver itself requires no persisted transfer rows.

## 10. Verification plan

| Level | Cases and expected result |
|---|---|
| Pure allocation | 1 paisa across three equal users awards the first user one paisa. 10,000 paise at 33.33%, 33.33%, 33.34% yields 3,333, 3,333, 3,334. Reject 99.99% totals, duplicate IDs, all-zero weights and overflow. |
| Plan invariants | Random balanced vectors with zeroes, repeated weights and shuffled input. Require deterministic order, positive transfers, no self-edge, zero residual per user, sum of transfers equal to total credits and count at most max(0, k − 1). Reject unbalanced vectors. |
| Exactness | Compare small k ≤ 8 against exhaustive enumeration of zero-sum partitions. Verify the five-person fixture returns three, all-zero returns zero, a chain collapses, and k = 16 and 17 select the documented methods. |
| Persistence | Run migrations from clean and previous schemas for both databases. Verify history, comments, departure checks, replay races, simultaneous edits, payment correction and rollback. Use the [risk scenarios](03-feature-audit.md#reproducible-risk-scenarios). |
| API and client | Verify signed nets, payer-only UPI, filtered activity, cursor ties, expired sessions, replay conflicts, disabled push, stale payment review and failed optimistic rollback. Reconcile Friends and reminders against the same plan. |
| End-to-end | Complete the [PRD walkthrough](02-prd.md#end-to-end-acceptance-walkthrough) on two independent sessions. Reconnect an offline device, sign out, switch identity and confirm no prior private data appears. |
| Load and recovery | Compare greedy and exact latency and allocation at the threshold, including many groups and concurrent requests. Restore a known backup in isolation and rerun ledger assertions. |

Baseline test entry points are [backend tests](../backend/src/test/java/com/splitbuys/backend/), [frontend tests](../web/src/lib/) and [CI](../.github/workflows/ci.yml). New acceptance cases above are proposed work.
