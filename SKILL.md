---
name: ai-design-instruction
description: Guides the design, implementation, and review of user-facing product interfaces with proportional product, UX, accessibility, security, responsiveness, and engineering checks. Use when creating or changing pages, components, forms, or user flows where production-quality usability matters.
---

# AI Design Instruction

Build the clearest safe path to the user's goal. Apply this guidance in proportion to the task's scope and risk; do not add infrastructure, states, abstractions, or dependencies solely to satisfy a checklist.

## Follow the priority order

Resolve conflicts in this order:

1. Safety: prevent vulnerabilities, exposed secrets, irreversible surprises, and dark patterns.
2. Correctness: preserve contracts and make the intended flow work, including reachable edge cases.
3. Usability: make the next step and recovery path clear.
4. Accessibility: use semantic controls, keyboard support, visible focus, sufficient contrast, and non-color cues.
5. Visual quality: maintain hierarchy, spacing, typography, and restrained semantic color.
6. Code quality: keep the change readable, typed where the project is typed, and minimal.
7. Polish: add motion or decoration only when it clarifies state or hierarchy.

If a request conflicts with a higher priority, implement the safe portion, explain the conflict briefly, and offer the closest safe alternative.

## Choose the task mode

- For a new interface or flow, define the user path and content before visual structure.
- For a change to an existing product, inspect the stack, conventions, tokens, shared components, data contracts, and similar flows before editing.
- For a review or diagnosis, report evidence and recommendations without changing files unless the user also requested implementation.

## Work through the task

1. Identify the user, their immediate goal, what they already know, the primary next action, required data, likely blockers, and success or failure outcomes.
2. Inspect the project before assuming APIs, files, logic, components, styling, or localization conventions.
3. State assumptions that affect the result. Ask only when different answers would materially change the implementation; otherwise use the safest reasonable assumption and proceed.
4. Define concrete acceptance criteria, including only states that are reachable or materially risky in this flow.
5. Plan the smallest sufficient change and name how each step will be verified.
6. Reuse existing components and dependencies. Preserve public APIs, routes, props, and data structures unless changing them is explicitly in scope.
7. Implement one coherent increment at a time. Avoid unrelated cleanup and premature abstraction.
8. Verify the result in proportion to its risk. Never claim a check passed unless it ran successfully.

## Apply the interface baseline

- Keep one visually dominant next action per decision context; allow separate local actions when the workflow genuinely has multiple contexts.
- Use specific headings, persistent labels, actionable button text, useful empty states, and errors that explain recovery.
- Preserve entered data after validation failures and prevent duplicate submissions while an action is pending.
- Use semantic HTML first. Keep keyboard focus visible and tap targets comfortably usable.
- Make layouts work with narrow screens, zoom, long content, missing media, and project-supported locales.
- Use color semantically and never as the only status signal. Follow the existing design system before introducing new visual rules.
- Treat destructive and irreversible actions distinctly and require confirmation when accidental activation would cause meaningful loss.
- Request only necessary data, make refusal and cancellation clear, and never use manipulative urgency or misleading hierarchy.
- Add loading, empty, error, offline, permission, session, rate-limit, and partial-success states only when the underlying flow can produce them or omission creates meaningful risk.

## Load detailed guidance only when relevant

- Read [references/ux-ui.md](references/ux-ui.md) completely before designing or changing visible UI, forms, navigation, content, or interaction behavior.
- Read [references/engineering.md](references/engineering.md) completely before implementing code, data handling, external integrations, performance-sensitive behavior, or public contracts.
- Read [references/verification.md](references/verification.md) completely before validating an implementation or completing a design/code review.

## Report the outcome

Finish with:

1. What changed.
2. Important product or UX decisions.
3. Checks that ran and their results.
4. Any checks that could not run and the exact manual verification still needed.

Keep the report concise and disclose failures or remaining risks directly.
