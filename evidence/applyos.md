# ApplyOS: separating eligibility, scoring and AI assistance

[Case study](https://tomiwao.com/work/applyos)

I built ApplyOS after seeing inconsistent job recommendations and AI assistants confidently inventing missing candidate facts. The system separates eligibility from fit and keeps the candidate in control of submission.

```mermaid
flowchart TD
 A[Role and confirmed candidate facts] --> B[Extract structured signals]
 B --> C{Deterministic eligibility}
 C -->|Hard exclusion| D[Block]
 C -->|Uncertain| E[Preserve fit and request clarification]
 E -->|Resolved facts| C
 C -->|Eligible| F[Versioned fit score]
 F --> G[Evidence-backed preparation]
 G --> H[Candidate reviews]
 H --> I[Candidate submits at employer site]
```

## Decision: keep uncertainty separate from fit

A role can fit someone well while sponsorship or another requirement remains unclear. The engine preserves the fit assessment for uncertain roles but holds execution until the missing fact is resolved. A confirmed hard exclusion blocks progression. Scoring uses versioned deterministic arithmetic; models support extraction and phrasing without deciding eligibility or inventing confirmed facts.

## Evaluation

A calibration against 171 hand-labelled roles improved feed-level precision from 59% to 89%. The broader product dataset covered 2,412 discovered roles for 21 candidates. These are separate populations; the precision result refers to the labelled calibration, not a job placement or interview rate.

## Synthetic test cases

| Role information | Candidate information | Expected policy behaviour |
| --- | --- | --- |
| Sponsorship unmentioned | Requires sponsorship | Uncertain; request clarification, preserve fit |
| Existing authorisation mandatory | Explicitly lacks authorisation | Ineligible; block progression |
| Requirement clearly satisfied | Confirmed matching fact | Continue to fit assessment |

These are illustrative cases, not the actual evaluation dataset or production rubric. No candidate records, private prompts, scoring weights or source code are included. The historical aggregate result is reported from my project record; the original labelled dataset is not published here.

## Limits

The model can misclassify source text; deterministic rules only work on the inputs available. The candidate must inspect evidence and submit the employer form themselves. The architecture description is not a claim that every workflow has been independently audited.
