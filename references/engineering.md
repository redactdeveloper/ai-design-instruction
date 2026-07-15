# Engineering Reference

Apply these rules in proportion to the change. Match the existing codebase before introducing a new pattern.

## Scope and architecture

- Inspect project structure, package scripts, shared components, types, tests, data access, styling, and nearby implementations before editing.
- Touch only files required for the requested outcome. Do not reformat or refactor adjacent code.
- Reuse existing utilities and dependencies. Add a dependency only when it is necessary and its cost is justified.
- Keep UI rendering, domain rules, validation, and data access separated when that separation improves clarity; do not create abstractions for one use.
- Use clear domain names and project-consistent types. Remove only imports or code made unused by this change.
- Preserve public contracts unless their migration is explicitly part of the request.

## Data and security

- Treat user input, URLs, uploaded files, third-party responses, and rendered HTML as untrusted.
- Validate at the appropriate trust boundary and encode output for its destination. Do not bypass framework escaping without a reviewed sanitizer.
- Keep secrets and privileged tokens out of client code, logs, commits, and user-visible errors.
- Follow the project's established authentication, authorization, session, and CSRF protections. Authorization must be enforced server-side.
- Do not swallow exceptions. Return actionable user feedback while preserving diagnostic detail through the project's logging or observability system.
- Request and retain only the data required for the feature.
- Guard mutations against double submission and define idempotency when retries can duplicate consequential operations.

## Contracts and international data

- Use typed request and response contracts when the project is typed.
- Handle nullable and partial data at the boundary instead of scattering unchecked assumptions through rendering code.
- Use locale-aware formatting and existing i18n utilities. Do not embed translatable text in images or concatenate translated fragments.
- Preserve precision for money and define timezone behavior for dates and times.
- Surface backend validation against the relevant field or action without discarding the user's input.

## Performance

- Prefer server rendering or progressive enhancement when the stack supports it and client interactivity is not needed.
- Avoid unnecessary client JavaScript, repeated requests, render-path computation, and broad state subscriptions.
- Size and encode media appropriately, preserve aspect ratio, and lazy-load non-critical media.
- Paginate, incrementally load, or virtualize large collections only when the expected volume warrants it.
- Measure before complex optimization. Keep loading feedback honest rather than using animation to conceal indefinite work.

## Behavior and failure handling

- Model only failures that the real system can produce or that carry material risk.
- Preserve user work across retryable failures where practical.
- Handle empty and partial responses, long values, missing media, expired authorization, timeouts, duplicate actions, and rate limits when reachable.
- Make cancellation and retry safe. Do not leave the interface in a false-success or permanently pending state.
- Use the project's observability conventions for production-critical behavior; avoid ad hoc `console.log` statements in final code.

## Tests and change discipline

- For a bug, reproduce the failure with the smallest useful test before fixing it when the project has an applicable test layer.
- For new behavior, test externally visible outcomes and important reachable edge cases rather than implementation details.
- Keep fixtures and mocks representative of actual contracts.
- Run the narrowest relevant checks during development, then the project's broader required checks before completion.
- If a check cannot run, report the reason and provide exact manual steps instead of implying success.
