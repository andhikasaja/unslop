# Production, accessibility and safe-apply checks

Read this reference when the user asks for production readiness, multi-screen consistency, brand color preservation, a read-only design audit, or safer Git-based application. These additions combine community PRs that sit outside the minimal core of `SKILL.md`.

## Color lock (preserve real brand palettes)

A common failure mode is draining an intentionally colorful product into uniform grey. In the Direction step, explicitly ask or detect whether existing brand colors should stay locked:
- When **Color lock** is on, keep verified brand primary/secondary colors and domain-meaningful category colors (such as product lines, chart series or status hues).
- Only remove *slop* color patterns: purple-to-blue gradients with no brand basis, glowing shadows, neon borders, gradient text and low-contrast tinted body text.
- If a locked brand color fails 4.5:1 contrast for text, adjust lightness slightly for text usage while keeping the original hue for fills/accents.

## Read-only audit mode

When the user asks to "audit only", "review without editing" or "score this PR/screen":
1. Do not modify source files or run paid image generation.
2. Output the findings list from [signs.md](signs.md) with file paths, line numbers or selectors, and severity (`Heavy`, `Light`, `Minor`).
3. Include a concise 5-line Direction proposal and concrete token fixes (exact values, not vague advice).
4. Stop after the report.

## Safe apply workflow (production repos)

Before executing nine passes across real application code:
1. Recommend running on a dedicated Git branch (for example `ui/unslop-<screen>`), never directly on `main`.
2. Group commits or checkpoints so visual regressions are trivial to revert (for example: spacing & tokens → color & icons → copy & type → layout & details → motion).
3. Avoid breaking component props, form handlers, data bindings, routing or test selectors.

## Accessibility additions

- **Reduced motion (`prefers-reduced-motion`).** Wrap non-essential entrances, stagger animations and transform transitions inside `@media (prefers-reduced-motion: reduce)` (or Tailwind `motion-reduce:`). Keep state feedback instant and ensure all content and controls remain fully visible and usable without animation. *(Adapted from community PR #1 by `@garvrao80`.)*
- **Keyboard focus clearance behind sticky UI.** When pages have sticky headers, bottom bars or sidebars, verify that keyboard-focused controls, links and form inputs are never hidden underneath them. Add `scroll-margin-top` / `scroll-margin-bottom` matching sticky bar heights so `Tab` navigation keeps focus in view. *(Adapted from community PR #80 by `@Parsa-Emami`.)*

## Native mobile drag & sheet physics

The default Motion pass removes bouncy springs and prescribes one ease-out curve. Make a narrow exception for **existing interactive drag gestures** (such as swipeable drawers, bottom sheets or pull-to-refresh) where velocity-linked spring release maintains the physical connection to the finger. Remove overshoot on plain buttons, menus, tabs and hover states only. *(Adapted from community PR #37 by `@s04`.)*

## Cross-screen consistency

When working on more than one screen or route in the same app:
- Compare equivalent controls across views (buttons, search inputs, filter bars, table headers, row heights, status badges, modals and empty states).
- Reuse existing shared components and design tokens instead of introducing one-off styled copies.
- Flag drift in the audit even when each screen looks polished in isolation. *(Adapted from community PR #15 by `@GrumpyChubbyCat`.)*

## Illustrative preview data labeling

Realistic numbers inside a product preview are encouraged so the layout reads accurately. When a dashboard or landing-page preview uses sample data that a stakeholder or customer could mistake for live metrics or real customer proof, add a quiet label (for example `Sample data` or `Example`) or list every fabricated value clearly in the final report. *(Adapted from community PR #88 by `@cmswalker`.)*

---

Modular extension for [heydamir/unslop](https://github.com/heydamir/unslop) (originally created by Damir Sokolovsky, [@heydamir](https://x.com/heydamir), CC BY 4.0). Adapted from community contributions (#1, #15, #37, #80, #88). Keep this credit in copies and adaptations.
