# AI Risk and Readiness Assessment

This assessment framework helps organizations identify risks and evaluate whether the necessary data, processes, and operational support exist to successfully implement AI initiatives.

AI initiatives introduce both technical and organizational risks. Evaluating readiness early helps organizations avoid costly failures later in the implementation lifecycle. This document is the instrument: run it at intake, again before a pilot starts, and again before production. An initiative's answers change as it matures — an assessment is a snapshot with a date on it, not a permanent verdict.

## Common Risk Areas

### Data Quality
Incomplete or inconsistent data may undermine model performance. Ask: is the data complete enough, current enough, and labeled consistently enough for the model to learn the right thing? Where did the labels come from, and would the people who made them agree with each other?

### Process Ownership
AI initiatives require clear operational owners responsible for outcomes. Ask: who owns the process today, who owns it after the AI is live, and are they the same person? If not, the handoff is a risk in itself.

### Compliance and Privacy
Sensitive data may introduce legal or regulatory considerations. Ask: what personal or regulated data is involved, what is the organization permitted to do with it, and does the vendor or model retain it? "The vendor handles that" is not an answer — name the control.

### Integration Complexity
AI solutions often need to integrate with existing systems and workflows. Ask: what does the output touch, what happens downstream when the output is wrong, and can a human catch it before a customer does?

### User Adoption
Even technically successful solutions may fail if users do not trust or adopt them. Ask: do the users know this is coming, did anyone ask them, and what happens to their work if the tool works exactly as designed? Adoption risk is highest where the tool changes what a person's job *is*, not just how they do it.

### Output Accountability (added)
When the AI is wrong, who finds out first, and who answers for it? Customer-facing and decision-shaping outputs need a named human reviewer or a defined sampling-and-audit routine. "The model is usually right" is not a control.

## Readiness Assessment

Score each dimension 1–5. Any dimension at 1 stops the initiative at the gate until it is addressed — readiness is a floor, not an average.

| Dimension | 5 — Ready | 3 — Partial | 1 — Not ready |
|---|---|---|---|
| Business problem | Named, measured, has a baseline | Named, not yet measured | Stated as a technology wish |
| Data | Exists, accessible, quality verified | Exists, cleanup or access pending | Does not exist or access blocked |
| Process | Defined, stable, owned | Defined, changing | Undefined or disputed |
| Ownership | Business owner named and committed | Owner named, time not committed | No owner |
| Risk & compliance | Reviewed, controls named | Risks identified, controls partial | Not reviewed |
| Adoption | Users involved in design | Users informed | Users unaware |

**Gate rules**

- **Into pilot:** no dimension below 3, except Data, which may be 2 if the pilot's explicit purpose is to test data readiness.
- **Into production:** no dimension below 3, and Risk & compliance at 4 or above, with output accountability named.
- Scores are recorded in the risk register with the assessor's name and date. Re-assess when the initiative changes scope, data, users, or purpose — and at least at each stage gate (see 06).

## Readiness Indicators

Organizations are more likely to succeed when they have:

- clearly defined business problems
- accessible and reliable data sources
- operational leaders responsible for adoption
- governance mechanisms for risk management

Assessing readiness early helps organizations prioritize initiatives that are most likely to succeed — and tells the others exactly what to fix before they come back.

---

Part of the Transformation Operating Framework  
https://github.com/somerwalker/transformation-operating-framework

Copyright © 2026 Somer Walker

This material is provided for educational and professional reference.  
Commercial use or derivative consulting frameworks requires permission from the author.
