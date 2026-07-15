# UX and UI Reference

Use these rules when they are relevant to the current interface. Prefer the project's established design system and content conventions over introducing a parallel system.

## Product path and content

- Establish where the user came from, what they know, what they want, the first useful step, required data, possible failures, and the success destination.
- Put the main heading, essential explanation, current status, and primary next action early in the flow.
- Move advanced, destructive, or rarely used actions to a clearly labeled secondary level without hiding them.
- Use final, specific copy. Do not ship placeholder text or internal jargon.
- Keep body text readable and line lengths moderate. Use semantic heading levels and a clear visual hierarchy.

## Forms

- Keep labels visible after typing; use placeholders only for examples or format hints.
- Choose input types, mobile keyboards, masks, and autocomplete values that match the data.
- Do not assume one country's phone, address, name, or date format unless requirements do.
- Group related fields and ask only for data needed for the current outcome.
- Place validation messages beside the affected field and say how to fix the value.
- Preserve input after failed validation whenever possible.
- Disable or otherwise guard submission while a request is pending, and expose progress accessibly.
- Keep backend validation and global request failures near the action that caused them.

## Actions and feedback

- Label actions by their result, such as “Save changes” or “Send invite.”
- Give primary, secondary, destructive, disabled, pending, hover, active, and focus styling only where those states apply.
- Distinguish destructive actions with text, placement, and semantic danger styling; do not rely on red alone.
- Confirm irreversible actions when an accidental click would cause meaningful harm. State what will be lost.
- Make success messages confirm the completed action. Make errors explain what happened and what the user can do next.
- Offer retry when failure is likely temporary and retrying is safe.

## States and edge cases

First determine which states the real data and permissions can produce. Design reachable states and high-impact risks; do not manufacture impossible variants.

Consider as applicable:

- initial, pending, success, validation failure, request failure, and disabled;
- empty, partial, stale, slow, offline, timeout, and missing media;
- unauthorized, expired session, permission denied, and rate limited;
- duplicate action, long content, unusually large values, and partial success.

Keep the main task recoverable and preserve user work where practical.

## Layout and visual system

- Use the project's spacing, radius, typography, color, icon, and elevation tokens.
- If no system exists, choose a small consistent scale rather than isolated values.
- Use whitespace and alignment to express grouping. Avoid decorative borders, colors, icons, and shadows that do not clarify meaning.
- Use one icon family and pair ambiguous icons with labels.
- Treat the 60–30–10 color split only as an optional composition heuristic, never a compliance target.
- Maintain sufficient contrast and keep semantic colors separate from brand colors.
- Use subtle motion to explain state changes, and respect reduced-motion preferences.

## Navigation

- Keep navigation labels recognizable and show the current location clearly.
- Put the logo and major navigation in predictable locations consistent with the product.
- Optimize for understandable information scent and a short path, not an arbitrary click count.
- Open links in the same tab by default. Use a new tab only when preserving the current task is valuable, and communicate that behavior when it may surprise users.
- Do not hide critical navigation or cancellation behind ambiguous icons.

## Responsive behavior and accessibility

- Start from the narrowest supported layout and expand without losing hierarchy.
- Ensure controls remain usable at 200% zoom and touch targets are at least approximately 44 by 44 CSS pixels where practical.
- Use native elements such as `button`, `a`, `label`, `input`, `nav`, `main`, and `form` before ARIA.
- Keep focus visible and interaction available by keyboard. Do not encode status by color alone.
- Give meaningful images useful alternative text and mark decorative images appropriately.
- Keep modals focus-contained, dismissible by predictable methods, scrollable on small screens, and clear about their title and purpose.
- Prevent sticky or fixed elements from covering focused inputs, messages, or primary actions.
- Define a mobile strategy for tables and dense data rather than shrinking them until unreadable.
- Let long names, translations, emails, URLs, prices, and headings wrap or truncate with an accessible way to obtain the full value.

## Trust and localization

- Explain why sensitive or unexpected data is needed.
- Keep prices, fees, consent choices, cancellation, and deletion clear and honest.
- Never preselect optional consent, disguise advertising, create fake scarcity, or make refusal harder than acceptance.
- Use the project's localization system and locale-aware date, number, currency, and plural formatting.
- Avoid concatenated translations and layouts that depend on short English copy. Support RTL when the product requires it.
