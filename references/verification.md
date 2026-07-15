# Verification Reference

Choose checks according to the files changed, the available project tooling, and the risk of failure. A documentation-only change does not require browser QA; a payment or authentication flow requires deeper verification than a cosmetic adjustment.

## Establish evidence

1. Inspect the final diff and confirm every changed line belongs to the request.
2. Run the repository's documented formatting, lint, type, test, and build commands that cover the change.
3. Exercise the changed user path using the most realistic environment available.
4. Record failures honestly and distinguish new failures from verified pre-existing failures.

Do not install broad tooling or invent commands merely to make the checklist look complete.

## Functional checks

- The primary path reaches the promised result.
- Reachable loading, empty, validation, failure, retry, disabled, and success states behave correctly.
- Duplicate activation does not create duplicate consequential work.
- User input survives recoverable errors where practical.
- Null, partial, long, missing, and localized content does not break the flow.
- Public routes, props, APIs, and stored data remain compatible unless intentionally changed.

## Interface checks

- The main goal and next action are evident without explanatory documentation.
- Labels remain visible, errors identify what to fix, and action text describes the result.
- Visual hierarchy, spacing, typography, icons, and semantic colors match the product.
- Narrow and wide layouts handle long content, zoom, missing images, and supported locales.
- Pending feedback does not hide real progress or trap the interface indefinitely.
- Destructive actions are distinct, appropriately confirmed, and not visually encouraged.

## Accessibility checks

- Semantic elements expose correct names, roles, values, and relationships.
- Keyboard order is logical; focus is visible and returns predictably after overlays close.
- Status and validation feedback is available without relying on color alone.
- Contrast, zoom, reflow, target size, and reduced motion are acceptable for the supported interface.
- Images have appropriate alternative text treatment.
- Modals and menus open, focus, dismiss, and announce predictably.

Use automated accessibility checks as support, not as a replacement for keyboard and screen-reader-oriented inspection.

## Security and resilience checks

- Untrusted input is validated at trust boundaries and safely rendered.
- Secrets and sensitive values do not appear in client bundles, logs, fixtures, screenshots, or commits.
- Server-side authorization protects privileged reads and mutations.
- Retry, timeout, offline, and partial failure cannot create misleading success or duplicate irreversible work.

## Final report

Name the exact commands and meaningful manual paths that were checked. If the environment prevents browser, device, assistive-technology, integration, or production-like verification, list the remaining manual check precisely.
