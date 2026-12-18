# AI Use Case Intake Framework

This framework provides a structured process for capturing and documenting AI opportunities so they can be evaluated consistently and aligned with business priorities.

Organizations often receive AI ideas from many sources: executives, product teams, engineering groups, and operations leaders. They also arrive from outside — vendor pitches, conference demos, and tools bundled into platforms the organization already owns.

Without a structured intake process, ideas are evaluated inconsistently, the loudest voice wins, and initiatives move forward without clear alignment to business goals. A formal intake framework ensures that every opportunity is documented the same way and enters the same evaluation path. Intake is not a gate designed to slow ideas down; it is how an idea becomes legible enough to decide on.

## How Intake Works

1. **Submit.** Anyone can submit an idea using the intake template. One intake form per idea — a submission that bundles three ideas gets split into three.
2. **Completeness check.** The Program Lead reviews the submission within an agreed window (five business days is a workable default). Incomplete submissions go back to the submitter with specific gaps named, not a general rejection.
3. **Evaluation queue.** Complete submissions enter the prioritization cycle (see 03) and are scored at the next scheduled review — not ad hoc, and not in the order they arrived.
4. **Disposition.** Every submission receives one of the four prioritization outcomes (Pursue, Prepare, Monitor, Do Not Pursue) with the reasoning recorded. The submitter is told the outcome either way. An idea that disappears into silence teaches people to route around the process.

## Key Intake Information

Each AI opportunity should capture the following information. The intake template (`templates/ai-use-case-intake-template.md`) carries these fields; what follows is what a usable answer looks like for each.

- **Use case title** — a plain-language name that describes the work, not the technology. "Classify and route support tickets," not "NLP initiative."
- **Business problem being addressed** — the problem stated without a solution in it. Who has the problem, how often, and what it costs today in time, errors, or missed work. "We should use AI for X" is not a problem statement.
- **Business owner or sponsor** — one named person who owns the outcome and will still own it after launch. A team or a department cannot be an owner.
- **Primary users or stakeholders** — who will use the output, whose workflow changes, and who can block adoption if they are not brought in early.
- **Expected business impact** — the improvement expected, stated measurably where possible, and how it will be verified. This becomes the baseline conversation in 07.
- **Required data sources** — what data the idea depends on, where it lives, who owns it, and whether it is accessible and usable today — not in theory.
- **Estimated implementation complexity** — a rough size (small / medium / large) with the main driver named: integration, data preparation, model work, or workflow change.
- **Operational readiness** — whether the process this touches is defined and stable enough to automate or augment. Automating a broken process produces a faster broken process.
- **Compliance or regulatory considerations** — personal data, regulated data, customer-facing output, or decisions affecting people. Flag early; these shape what is permissible, not just what is possible.
- **Success metrics** — two or three measures that would prove the idea worked, named at intake so the pilot can be judged against them later.

## What Intake Catches

A consistent intake process does its most valuable work before any money is spent:

- **Duplicates.** Two groups pursuing the same idea under different names.
- **Solution-first ideas.** A tool in search of a problem — the problem field comes back empty or circular.
- **Orphan ideas.** No business owner willing to be named. These do not proceed, however good the technology looks.
- **Data fantasies.** The idea depends on data that does not exist, is not accessible, or is not clean enough to use.
- **Shadow commitments.** A vendor pilot already promised to a team before anyone evaluated it.

## Benefits of Structured Intake

A consistent intake process helps organizations:

- evaluate opportunities objectively
- avoid duplicate initiatives
- align AI work with strategic priorities
- identify risks early in the lifecycle
- improve transparency in decision making

Structured intake is the first step toward disciplined AI execution.

---

Part of the Transformation Operating Framework  
https://github.com/somerwalker/transformation-operating-framework

Copyright © 2026 Somer Walker

This material is provided for educational and professional reference.  
Commercial use or derivative consulting frameworks requires permission from the author.
