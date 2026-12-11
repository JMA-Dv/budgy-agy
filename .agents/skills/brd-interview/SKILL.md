---
name: "brd-interview"
description: "Build a business requirements document (BRD) for an app or product by interviewing the user one section at a time, summarizing each section, then writing the BRD and a later-version backlog."
---

# BRD interview

Use this when someone wants a business requirements document for a product idea and wants to get there by answering questions. The goal is a BRD a developer could build from without coming back to ask what the owner meant.

## How the interview runs

Cover four sections, in this order, one at a time:

1. User roles and permissions
2. Core features and workflows
3. Business rules and constraints
4. Integration requirements

For each section:

1. Ask 5 to 8 numbered questions. Numbering matters because people answer as "1. yes 2. no 3. ...".
2. Where a sensible default exists, offer it inside the question ("Should X work like Y? I'd suggest yes because ...") so the person can just agree.
3. After the answers, ask only the follow-ups that the answers opened up. Two or three is normal. Do not re-ask what was answered.
4. Write a short summary of the section and ask for confirmation. Move to the next section only when the person agrees or corrects it.

Never ask about more than one section in the same message. Never skip the summary.

## What to ask in each section

**1. User roles and permissions**

- Who uses it: one person, many separate customers, teams, businesses?
- What roles exist, and what can each one see, create, edit, delete, and export?
- Is data private by default? Can it be shared, with whom, at what granularity, and for how long?
- Can a share be revoked, and is the other person told?
- How do users sign in? Is two-factor authentication optional or required? How is an account recovered?
- Can any admin or support role see user data?

**2. Core features and workflows**

- What are the main things a user creates and manages (the entities)?
- What does the user do on day one, and what do they do every day after?
- Is data entered by hand, imported, or synced from other systems?
- What reports or exports are needed, and in which formats?
- What notifications and reminders exist, and who controls their timing?
- Which platforms come first (iOS, Android, web)? Must it work offline?

**3. Business rules and constraints**

- Limits, calculations, and what happens at the edges (negative values, overpayment, expiry, deletion).
- Can records be edited or deleted after the fact? Is deletion soft or permanent?
- The business model: free, paid, freemium. What exactly does each plan include, and what happens on downgrade?
- Currency, language, timezone, and regional formatting.
- Privacy law for the target market, data retention, and inactivity rules.

**4. Integration requirements**

- Authentication provider, payments or app store billing, push notifications, storage or export targets, analytics, support channel, and any third-party data sources.
- For each one: is it in the first version or later?

## Rules learned from doing this

- **Restate the user's model when they correct you.** If the person says an item is not what you assumed (for example "a loan is not an account, it is an expense that comes back"), rewrite that item in their terms, confirm it, and check everything that depended on the old assumption.
- **Keep later-version ideas out of the BRD.** When the person says "later", "for now", or "v2", move the item to a separate backlog file and leave a one-line pointer in the BRD. The BRD describes version 1 only.
- **Free versus premium needs exact numbers.** Record the limit for every plan-gated feature, what happens to data over the limit (hidden, read-only, or deleted), and what happens on downgrade.
- **If the scope turns into two products, split.** Write one BRD per product, state how the products relate (separate logins, data, and subscriptions or not), and split the backlog the same way.
- **Do not invent decisions.** Anything the person has not decided goes into an "Open questions" checklist at the end, not into the body as fact.
- **Plain language.** Short sentences, no jargon the owner did not use, tables for anything with rows and columns (permissions, plans, account types, integrations).

## The BRD layout

```
# <Product name> — Business Requirements
Last updated: <date> · Owner: <name>

## Overview
One paragraph on what it is, then bullets: target users, market, v1 scope, business model.

## 1. User roles and permissions
Permission table (capability by role), sharing rules, authentication, support access.

## 2. Core features and workflows
Main workflow as numbered steps, entity types table, feature list, notifications.

## 3. Business rules and constraints
Plans table, rules list (one bolded topic per bullet), privacy and data retention.

## 4. Integration requirements
Integration table (integration, purpose).

## Open questions
Checklist. Mark resolved items as RESOLVED with the answer, leave undecided ones unchecked.
```

## Deliverables

1. The BRD as a document the person can read and comment on.
2. A backlog file named `<product>-v2-backlog.md` with everything deferred, grouped by section.
3. If the person asks for Markdown, a `<product>-brd.md` file that matches the document exactly.

Whenever a later decision changes something (hosting, limits, scope), update the BRD and every copy of it in the same turn so they never disagree.

## After the BRD

Offer two follow-ups, once: an analyst review that hunts for gaps and ambiguities, and a non-functional requirements document. Use the `brd-analyst-review` and `nfr-document` skills for those when they are available.
