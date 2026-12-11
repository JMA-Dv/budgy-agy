---
name: "brd-analyst-review"
description: "Review an existing BRD as a senior business analyst, flag gaps and ambiguities as numbered [CLARIFICATION NEEDED] items, then resolve them with the owner and update the BRD."
---

# BRD analyst review

Use this when a business requirements document exists and the owner wants it checked before development. Act as a senior business analyst. The job is to find what a developer would have to guess, and to get each guess replaced by a decision.

## Step 1: Extract what the BRD says

Read the whole BRD, then write the review in these parts:

1. **Roles:** every role and what it can do.
2. **Entities:** every thing the system stores, with its key fields and how it relates to the others.
3. **Workflows:** each main flow as numbered steps, from the user's point of view.
4. **Business rules:** each rule as one testable sentence.
5. **Edge cases:** what the BRD says, or fails to say, about unusual situations.
6. **Ambiguities:** statements that can be read more than one way.

Report only what the BRD states. Do not fill a gap with an assumption. Where something is missing or unclear, insert a flag.

## Step 2: Flag gaps

Write each gap as:

```
[CLARIFICATION NEEDED #12] <the question, in one sentence>
Why it matters: <what gets built wrong if this is guessed>
Suggested answer: <a sensible default the owner can accept with "yes">
```

Number the flags once, across the whole review, and never renumber them. The owner will answer by number.

Places where gaps usually hide:

- **Sharing and invitations:** how someone is invited, whether they must accept, expiry, what happens to their contributions when the share ends, what happens if the owner's plan lapses.
- **Plan limits and downgrades:** what happens to items over the free limit, whether shared or deleted items count toward limits.
- **Deletion:** soft or permanent, restorable or not, what happens to things that depend on the deleted item.
- **Money and numbers:** negative balances, overpayment, rounding, multiple currencies, whether totals are converted.
- **Time:** timezone, future-dated entries, recurring items after an outage, inactivity deadlines.
- **Offline and conflicts:** what works offline, and who wins when two edits clash.
- **Notifications:** exact trigger, timing, and who receives each one.
- **Support and privacy:** what support staff can see, how identity is confirmed, legal deadlines for data requests, refunds.
- **Authentication:** two-factor method and recovery path.
- **Pricing:** whether prices are set, and in which currency.

## Step 3: Resolve with the owner

- Present the flags grouped by section, with a count ("40 items, 12 of them blocking").
- Accept answers in any order and in batches. "Agree" means the suggested answer is accepted.
- After each batch, mark those items `RESOLVED` with the decision in one sentence, update the BRD in the same turn, and say how many remain.
- If an answer contradicts something already in the BRD, point out the conflict and ask which one wins. Do not silently pick.
- If an answer changes the model of a feature (for example, something treated as an account is really a kind of transaction), rewrite every part of the BRD that depended on the old model.
- An item the owner is not ready to decide stays open and goes into the BRD's "Open questions" list. Do not push for an answer.

## Deliverables

1. The review document, with every flag showing its status.
2. The updated BRD, where every resolved item appears as a normal requirement.
3. A closing line stating how many items were resolved and which remain open.
