# AI Initiative Prioritization Framework

This framework helps organizations evaluate AI initiatives and select projects that offer the highest value and best chance of successful implementation.

Organizations typically generate more AI ideas than they can realistically pursue. A structured prioritization framework helps leaders select initiatives that offer the highest value and the best chance of success — and just as importantly, it makes the reasoning visible, so a decision can be explained to the people whose idea was not chosen.

## Evaluation Dimensions

Score each opportunity from 1 to 5 on each dimension, using the anchors below. Score what is true today, not what might be true after a year of preparation — preparation needs are captured by the outcome category, not by inflating scores.

### Business Impact (weight ×3)
Estimated improvement in revenue, cost efficiency, productivity, or customer experience.
- **5** — Directly moves a number the organization reports and manages.
- **3** — Real improvement to a team's work; indirect effect on reported results.
- **1** — Convenience or novelty; no measurable outcome attached.

### Strategic Alignment (weight ×2)
Alignment with organizational priorities and long-term strategy.
- **5** — Named in current strategy or annual priorities.
- **3** — Supports a stated priority without being named in it.
- **1** — Unrelated to any stated priority; "interesting" is the main argument.

### Data Readiness (weight ×2)
Availability, quality, and accessibility of the data required.
- **5** — Data exists, is accessible to the team, and is known to be usable.
- **3** — Data exists but needs cleanup, access approval, or joining across systems.
- **1** — Data does not exist yet, or access is blocked.

### Organizational Readiness (weight ×2)
Availability of process owners, operational support, and change capacity.
- **5** — Named business owner, stable process, users asking for it.
- **3** — Owner exists; process or user readiness needs work.
- **1** — No owner, or the process it touches is itself unsettled.

### Implementation Complexity (weight ×1, scored in reverse)
Technical difficulty, integration requirements, and development effort. Higher score = simpler.
- **5** — Works with existing tools and data; no new integration.
- **3** — One meaningful integration or build effort.
- **1** — New platform, multiple integrations, or unproven technical approach.

### Compliance and Risk (gate, not a score)
Legal, privacy, and regulatory considerations. Risk does not average out against impact, so it is not weighted into the total. Instead it gates the outcome:

- **Clear** — No regulated data, no decisions affecting people's rights or access, output reviewed by a human before use.
- **Manageable** — Risks are known and have named mitigations and a named risk owner (see 05).
- **Blocking** — The use case as proposed cannot proceed: for example, it would make unsupervised decisions about people, or it depends on data the organization has no right to use. A blocking gate means Do Not Pursue *as proposed* — the idea may return in a reshaped form that clears the gate.

## Calculating and Categorizing

Weighted total = (Impact ×3) + (Alignment ×2) + (Data ×2) + (Readiness ×2) + (Simplicity ×1). Maximum 50.

- **Pursue Immediately** — Total 38–50, risk gate Clear or Manageable. Enters pilot planning in the current cycle.
- **Prepare for Future Implementation** — Total 28–37, or a higher total held back by one weak dimension. The outcome must name the specific preparation (data cleanup, access approval, process stabilization) and a re-score date.
- **Monitor and Reevaluate** — Total 18–27. Parked with a named trigger for revisiting — a strategy change, a data source coming online, a vendor capability maturing — not just a date.
- **Do Not Pursue** — Total below 18, or risk gate Blocking. The reasoning is recorded in the decision log so the idea is not re-litigated from scratch every quarter.

Ties are broken by Organizational Readiness, then by Data Readiness: when two initiatives score alike, the one whose people and data are ready goes first.

## Running the Cycle

- Score in a scheduled session (monthly or quarterly) with the business owner present to answer for the impact and readiness claims — never score from the paper alone.
- Scores are recorded with one line of evidence each ("Data = 3: ticket history exists, labels inconsistent before 2024"). A score without evidence is an opinion, and it will not survive the first challenge.
- Re-score Prepare and Monitor items on their named dates or triggers. Scores expire; last year's data readiness says nothing about this year's.
- The outcome of every scored item is recorded in the decision log (see 04) and communicated to the submitter.

A clear prioritization process ensures resources are focused on initiatives that deliver meaningful business value.

---

Part of the Transformation Operating Framework  
https://github.com/somerwalker/transformation-operating-framework

Copyright © 2026 Somer Walker

This material is provided for educational and professional reference.  
Commercial use or derivative consulting frameworks requires permission from the author.
