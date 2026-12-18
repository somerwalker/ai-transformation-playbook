# Example AI Initiative Prioritization Matrix

Organizations often identify multiple AI opportunities. A prioritization matrix helps leaders select initiatives based on business value and implementation readiness, using the weighted model in `docs/03-prioritization-framework.md`.

---

## Evaluation Criteria

Each initiative is scored 1–5 on five dimensions, weighted by importance, with risk handled as a gate rather than a score:

- Business Impact (×3)
- Strategic Alignment (×2)
- Data Readiness (×2)
- Organizational Readiness (×2)
- Implementation Simplicity (×1) — higher means simpler
- Risk gate: Clear / Manageable / Blocking

Maximum weighted total: 50.

---

## Example Scoring Matrix

| Use Case | Impact ×3 | Alignment ×2 | Data ×2 | Readiness ×2 | Simplicity ×1 | Total | Risk Gate |
|---|---|---|---|---|---|---|---|
| Ticket Classification | 4 → 12 | 3 → 6 | 4 → 8 | 4 → 8 | 3 → 3 | **37** | Manageable |
| Sales Forecasting | 5 → 15 | 4 → 8 | 3 → 6 | 3 → 6 | 2 → 2 | **37** | Manageable |
| Document Automation | 3 → 9 | 3 → 6 | 4 → 8 | 4 → 8 | 4 → 4 | **35** | Clear |

Each score carries one line of evidence in the session record (for example: "Sales Forecasting, Data = 3: pipeline data complete, but stage definitions differ between the two sales teams").

---

## Reading the Result

Ticket Classification and Sales Forecasting tie at 37. The tie-break rule (see 03) applies: Organizational Readiness first, then Data Readiness. Ticket Classification (Readiness 4, Data 4) goes ahead of Sales Forecasting (Readiness 3, Data 3).

All three land in the Prepare band (28–37) in this example — a realistic outcome for a first scoring cycle. Prepare is not a soft rejection: each item leaves the session with the specific preparation named and a re-score date.

---

## Prioritization Categories

**Pursue Immediately** (38–50, gate Clear or Manageable)
High value and strong readiness. Enters pilot planning in the current cycle.

**Prepare for Future Implementation** (28–37)
Promising initiatives that require additional data or preparation. The preparation and re-score date are named in the session.

**Monitor and Reevaluate** (18–27)
Ideas worth revisiting when a named trigger occurs — a strategy change, a data source coming online, a capability maturing.

**Do Not Pursue** (below 18, or risk gate Blocking)
Initiatives that currently offer limited value or present unacceptable risk as proposed. The reasoning is recorded in the decision log.

---

Part of the Transformation Operating Framework  
https://github.com/somerwalker/transformation-operating-framework

Copyright © 2026 Somer Walker

This material is provided for educational and professional reference.  
Commercial use or derivative consulting frameworks requires permission from the author.
