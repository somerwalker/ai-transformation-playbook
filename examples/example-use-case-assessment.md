# Example AI Use Case Assessment

This example demonstrates how an AI opportunity might be evaluated using the intake and prioritization framework described in this playbook. It follows the intake fields in `docs/02-ai-use-case-intake.md` and is scored with the model in `docs/03-prioritization-framework.md`.

---

## Use Case Title

Classify and route customer support tickets

---

## Business Problem

Customer support staff manually read every incoming ticket to decide which team should handle it. On a typical day the team handles several hundred tickets; triage is the first task of every shift and delays first response on all of them. Misrouted tickets bounce between teams before reaching the right one, adding further delay. (In a real intake, the submitter attaches the measured volumes and handling times; this example works with the structure, not invented precision.)

---

## Business Owner

Support Operations Manager — owns triage today and will own the outcome after launch.

## Primary Users

Support agents (receive pre-routed queues), team leads (handle exceptions), customers (affected through response times).

---

## Proposed AI Solution

Use natural language processing (NLP) to classify incoming tickets by text content and historical ticket data, and recommend the handling team. In the pilot, the model recommends and a human confirms; full auto-routing is a separate, later decision.

---

## Expected Business Value

- Faster ticket routing and first response
- Reduced manual classification work
- Fewer misroutes and less rework
- Improved customer satisfaction on first contact

## Data Requirements

- Historical support ticket data (text, assigned category, handling team)
- Resolution outcomes

Data quality note: category labels are applied by agents under time pressure and are inconsistent in older records. The pilot plan includes a labeled-sample cleanup before training, and classification accuracy is judged only against a verified test set.

---

## Readiness Snapshot (see docs/05)

| Dimension | Score | Note |
|---|---|---|
| Business problem | 4 | Named and owned; baseline measurable from ticket system |
| Data | 3 | Exists; label quality uneven before the cleanup |
| Process | 4 | Triage process is defined and stable |
| Ownership | 5 | Owner named and requesting it |
| Risk & compliance | 4 | Ticket text includes customer details; human confirms routing in pilot |
| Adoption | 4 | Agents involved; triage is universally disliked work |

No dimension below 3 — clears the pilot gate.

## Prioritization Score (see docs/03)

| Dimension | Score | Weight | Weighted |
|---|---|---|---|
| Business Impact | 4 | ×3 | 12 |
| Strategic Alignment | 3 | ×2 | 6 |
| Data Readiness | 4 | ×2 | 8 |
| Organizational Readiness | 4 | ×2 | 8 |
| Implementation Simplicity | 3 | ×1 | 3 |
| **Total** | | | **37** |

Risk gate: **Manageable** — customer data in ticket text; mitigations are human-confirmed routing during the pilot and vendor data-retention terms confirmed before any data is shared.

Disposition: **Prepare for Future Implementation** — total sits at the top of the Prepare band; the named preparation is the label cleanup, with a re-score scheduled at the next prioritization session. If the cleanup verifies as expected, Data Readiness and the total support Pursue.

---

## Success Metrics

Baselines are recorded from the ticket system before the pilot starts:

- Classification accuracy against the verified test set
- Manual triage minutes per shift (baseline → pilot)
- First-response time on routed tickets (baseline → pilot)
- Misroute rate (baseline → pilot)

---

Part of the Transformation Operating Framework  
https://github.com/somerwalker/transformation-operating-framework

Copyright © 2026 Somer Walker

This material is provided for educational and professional reference.  
Commercial use or derivative consulting frameworks requires permission from the author.
