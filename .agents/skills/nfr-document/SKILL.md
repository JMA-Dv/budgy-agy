---
name: "nfr-document"
description: "Write a non-functional requirements document for an app with a BRD: availability, performance, scalability, security, and cost, each with a measurable target and the reasoning behind it."
---

# Non-functional requirements document

Use this when a product has a BRD and the owner wants non-functional requirements. Every requirement must have a number someone can measure and a reason for that number. "Fast" and "secure" are not requirements.

## Before writing

Read the BRD first. Much of security, offline behavior, and the integrations is already decided there, and the NFR document must not contradict it.

Then ask the owner only what the BRD cannot answer, in one numbered message:

1. How many users in the first year, and how many should the system be ready for?
2. Where will it be hosted: a cloud provider, or a server the owner already has? If a server, get provider, location, operating system, CPU, memory, disk, and what else runs on it.
3. Is there a monthly budget?
4. How much downtime is acceptable?

If the owner does not know, propose conservative numbers and mark them as suggested. Small, honest user estimates are better than hopeful ones, because every other target is sized from them.

## Format of every requirement

One table row per requirement:

| ID | Requirement | Target | Source | Reasoning |

- **ID:** a prefix per section and a number that never changes (AV-1, PF-1, SC-1, SE-1, CO-1). If a requirement is removed, retire its ID and do not reuse it.
- **Target:** a number with a unit and a measuring window.
- **Source:** `BRD` (already stated in the BRD), `Decided` (agreed with the owner), or `Suggested` (your proposal, still adjustable).
- **Reasoning:** one or two plain sentences on why this number and not a stricter or looser one.

## Sections

**1. Availability**

- Uptime per month, with the allowed downtime written out in hours and minutes.
- Show how uptime is calculated: (minutes in the month minus unplanned downtime) divided by minutes in the month, times 100. Say how downtime is measured (an outside monitor checking once a minute) and that announced maintenance is excluded. Include a small table comparing two or three targets and one worked example.
- Offline behavior, planned maintenance window, recovery point (how much data may be lost), recovery time (how long to restore), backups (frequency, location, retention, restore tests), background jobs after an outage, and monitoring with alert times.
- Match the target to the hosting. A single server with no failover cannot honestly promise 99.9%.

**2. Performance**

- Server response times as p50, p95, and p99, per kind of operation (simple reads and writes, small sync, large sync, exports). Explain once what p95 means.
- Server error rate.
- App experience: cold start on a mid-range device, screen load with a realistic amount of data, save time, background sync delay, push delivery time, crash-free sessions, app size.

**3. Scalability**

- Expected load table with two columns, year 1 and "must be ready for": registered users, daily active users, peak concurrent users, peak requests per second, records created per day and per year, database growth per year, largest single user.
- Show the arithmetic so the owner can change one input and see the rest follow.
- Peaks specific to the product, taken from the BRD (default reminder times, paydays, start-of-month jobs), with a multiplier and a duration.
- How it grows past the first server, and a load test that proves the targets on the real hardware before launch.

**4. Security**

- Authentication: sign-in method, two-factor rules, lockout after wrong codes, token lifetimes and storage, sign out everywhere.
- Authorization: ownership checks on every endpoint, sharing permissions enforced on the server, how fast a revoked share loses access, what support can see, audit log, rate limits.
- Encryption: in transit, at rest on the server, at rest on the device, secrets handling.
- Server hardening, when self-hosted: open ports, SSH rules, patching deadline, and isolation from anything else on the same server.
- Compliance: the privacy law named in the BRD, data-request deadlines, deletion timing including backups, breach notice, payment data, a recognized security standard, and deadlines for fixing vulnerabilities. Flag legal deadlines for a lawyer to confirm instead of stating them as certain.

**5. Cost**

- Hosting choice and, when self-hosted, a table of the server's specs plus the share of CPU and memory the app may use.
- Monthly infrastructure budget, or a note that it will be set later.
- Cost as a share of revenue, free tiers relied on, and how portable the setup is.
- What still costs money, and fixed costs outside infrastructure (developer accounts, store commission, security test, legal review).

## Assumptions to confirm

End with a checklist of every assumption the targets depend on. Mark each one `ANSWERED` with the decision once the owner confirms it, and leave the rest unchecked.

## Adjusting after feedback

- When the owner changes one input (users, uptime, budget, hosting), recompute every target that depends on it and say which rows changed.
- If the owner says the cost is too high, look first at hosting, then at the availability target, since those two drive most of the cost.
- Before a find-and-replace on a number, check where else the same number appears with a different meaning (for example 99.5% as uptime and 99.5% as crash-free sessions).
- When the owner defers something to a later version, remove the row, say so in a one-line note in that section, and add it to the v2 backlog.
- If an NFR decision changes something the BRD states (for example hosting or where data is stored), update the BRD in the same turn.
- For a second product by the same owner, reuse the same structure and shared decisions, and change only what differs between the products.

## Deliverables

1. The NFR document.
2. If the owner asks for Markdown, a `<product>-nfr.md` file that matches the document exactly.
3. A short reply listing which assumptions are still open.
