# How Splitwise handles shared expenses

[Documentation](README.md) · Research reviewed 26 December 2026 · [Product requirements](02-prd.md)

The useful distinction for SplitBuys is between **a bill**, **a proposed transfer** and **a payment someone reports having made**. A bill establishes who contributed and who consumed. A transfer suggestion can change whenever the ledger changes. A reported payment changes the ledger itself.

## From invitation to settlement

| Step | Splitwise behavior | Implication for SplitBuys |
|---|---|---|
| Bring people together | Groups suit repeated expenses such as a trip or shared home. One-off bills can also live outside groups. [Getting started](https://kb.splitwise.com/getting-started/how-do-i-use-splitwise) | Keep a reusable group for a gathering. A direct bill between friends would require a new flow. |
| Enter a purchase | Capture the total, date, payer and participants. Equal division is the starting point. Exact amounts, percentages, relative shares and adjustments accommodate different contributions. [Split methods](https://kb.splitwise.com/balances-and-expenses/what-are-different-ways-i-can-split-an-expense) | Show the resulting amount per person before saving. Payer and participant are independent choices. |
| Review obligations | A friendship can span several groups and one-off transactions. A single total may hide offsetting amounts. [Dashboard balances](https://kb.splitwise.com/balances-and-expenses/can-you-help-me-understand-my-dashboard-balances-on-the-web-app) | Keep the group breakdown accessible from Friends. A zero combined total need not mean each group is closed. |
| Simplify | The group setting can change counterparties. Member totals stay fixed. New expenses and payments prompt recalculation. Changes to the setting appear in activity. [Simplify Debts](https://kb.splitwise.com/balances-and-expenses/what-is-simplify-debts) | Explain why the recommended recipient might never have paid for the sender directly. |
| Settle | Users can record external payments. Splitwise also describes payment integrations with regional availability. [Settlement options](https://kb.splitwise.com/getting-started/how-do-i-use-splitwise) | SplitBuys records the user's report. Copying a UPI ID or sharing a plan gives no evidence of payment. |
| Reconcile | Users can check underlying transactions when a balance looks surprising. Turning simplification off after payments can bring back confusing pairwise debts. [Checking balances](https://kb.splitwise.com/balances-and-expenses/how-can-i-double-check-my-balances) and [settings guidance](https://kb.splitwise.com/balances-and-expenses/what-is-simplify-debts) | Start with a read-only explanation of the calculation. Switching accounting modes mid-trip needs separate design. |

## Worked trip ledger

Asha buys dinner for ₹900, divided equally among Asha, Bo and Chen. Bo pays ₹600 for a cab shared equally by Bo and Chen. Record amounts below in rupees for readability. Positive means receivable.

| Entry | Asha | Bo | Chen | Check |
|---|---:|---:|---:|---:|
| Dinner | +600 | −300 | −300 | 0 |
| Cab | 0 | +300 | −300 | 0 |
| Net before payments | +600 | 0 | −600 | 0 |
| Chen pays Asha ₹250 | −250 | 0 | +250 | 0 |
| Outstanding | +350 | 0 | −350 | 0 |

The original obligations are Bo → Asha ₹300, Chen → Asha ₹300 and Chen → Bo ₹300. Bo's incoming and outgoing amounts cancel. Chen can pay Asha ₹600 directly. If only ₹250 changes hands, record exactly ₹250. The next suggestion is ₹350. After that payment all three balances are zero and trip spending is still ₹1,500.

## What “minimum transactions” can mean

Splitwise [describes a goal of minimizing transfers](https://kb.splitwise.com/balances-and-expenses/what-is-simplify-debts). Its public explanation does not specify an implementation or prove optimality for every group. The analysis below concerns SplitBuys and the general mathematical problem.

1. **Pairwise cancellation** combines opposing debts for the same two people. It can leave a chain like the trip example.
2. **Group netting** permits rerouting. Matching the largest debtor with the largest creditor clears at least one person's balance per step and at least two on the last step. With n nonzero members this takes at most n − 1 payments when n is positive.
3. **Fewest payments** asks for a globally optimal set of transfers. Finding the most disjoint zero-sum blocks gives that minimum. The general problem is computationally hard. See the [debt-clearing research paper](https://arxiv.org/abs/1111.3663) and the [algorithm and proof for SplitBuys](05-lld.md#proposed-exact-planner).

### A case where the difference matters

| Member | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| Net in ₹ | −8 | −7 | −5 | +12 | +8 |

| Strategy | Ordered transfers | Count |
|---|---|---:|
| Current largest-first | A → D 8, B → E 7, C → D 4, C → E 1 | 4 |
| Minimum | A → E 8, B → D 7, C → D 5 | 3 |

Three people owe money, so at least three transfers must originate. The second plan meets that lower bound. Both plans move ₹20. This comparison assumes anyone in the group can pay any other member, with no per-payment cap or fees. Splitting a large payment to meet a provider limit changes the real-world count.

## Further features worth evaluating

- [Currencies](https://kb.splitwise.com/balances-and-expenses/how-can-i-manage-a-friendship-or-group-with-multiple-currencies) are tracked separately by default. Conversion is an explicit operation. SplitBuys should keep INR-only arithmetic until it can preserve currency, precision and exchange-rate history.
- [Recurring expenses](https://kb.splitwise.com/balances-and-expenses/how-can-i-manage-recurring-expenses) have a schedule and optional advance notices. Rent is a stronger use case than a one-night dinner. A recurrence needs its own duplicate protection.
- [Splitwise Pro](https://kb.splitwise.com/pro/what-is-splitwise-pro) describes receipt scanning, item assignment, default splits, transaction import, search and conversion. These suggest separate user problems. SplitBuys already has search. Manual item assignment can be evaluated independently of image processing or bank access.

The linked product sources establish reference behavior only. The [feature audit](03-feature-audit.md) uses the checked-out SplitBuys source for implementation claims.
