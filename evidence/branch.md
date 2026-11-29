# Branch: design reasoning before rendering

[Live product](https://branch.neustackstudio.com/) | [Case study](https://tomiwao.com/work/branch)

I built Branch because AI-generated interfaces could look convincing while hiding important assumptions. The first working version took less than five hours. The private implementation uses React, TypeScript and Zod.

## System overview

```mermaid
flowchart TD
 A[Brief or reference] --> B[Model proposes reasoning and flow]
 B --> C{Validate structured output}
 C -->|Valid| D[Constrained React renderer]
 C -->|Invalid| E[Controlled retry or recoverable error]
 D --> F[Deterministic system checks]
 F --> G[Designer inspects and corrects]
 G --> B
```

The renderer accepts a defined vocabulary of UI blocks, not executable model-generated markup. The system distinguishes known facts from inferences, assumptions and unknowns; designer corrections can inform later generation in the same session.

## Decision: separate reasoning from rendering

A free-form HTML generator would offer more visual freedom but make consistency, accessibility and safe editing harder to govern. Branch validates structured data on the server and client and renders it with a restricted component vocabulary. Code checks contrast, touch targets, direction metadata and applicable design tokens. Invalid responses trigger a controlled retry or a recoverable error; provider failure preserves the current canvas.

## Illustrative contract

This is a synthetic example of the idea, not the private application schema or source code.

```json
{
  "evidence": [
    {"kind": "known", "statement": "A learner can save a draft."},
    {"kind": "assumed", "statement": "Drafts can be reopened on this device."}
  ],
  "screen": {"title": "Your draft", "blocks": ["heading", "action"]}
}
```

## Current limits

The initial implementation supports a constrained set of components and session-scoped corrections. Automated checks do not replace human accessibility testing, design judgment or verification of the intended workflow. Source code is private; this page describes the architecture without reproducing it.
