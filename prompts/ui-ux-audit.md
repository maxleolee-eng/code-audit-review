# UI/UX Audit Prompts

Use these prompts for user-flow, accessibility, responsive design, design consistency, and frontend implementation audits.

## Full UI/UX Audit

```text
Use code-audit-review for a UI/UX audit of <app/route/feature>.

Context:
- User type: <persona>
- Primary task: <task>
- Routes/screens: <paths>
- Design source: <Figma/Storybook/screenshots/none>
- Viewports: desktop, tablet, mobile
- Accessibility target: WCAG 2.2 AA unless otherwise specified

Review:
1. Primary workflow: discoverability, steps, friction, task completion.
2. Information architecture: navigation, hierarchy, labels, density.
3. Interaction states: hover, focus, active, disabled, loading, empty, error, success.
4. Accessibility: keyboard, focus order, semantics, names, contrast, motion, alt text.
5. Responsiveness: text fit, overflow, overlap, touch targets, viewport-specific layout.
6. Visual consistency: components, spacing, typography, color, icons, design tokens.
7. Data extremes: long text, empty data, many rows, slow network, permission denied.

Output:
- Findings first with route/component and screenshot or file evidence.
- Severity by user impact.
- Fix recommendations and verification steps.
```

## Accessibility-Focused Audit

```text
Use code-audit-review for a WCAG 2.2-oriented accessibility audit.

Scope:
- Routes/components: <list>
- Assistive tech assumptions: keyboard-only, screen reader, low vision, reduced motion.

Check:
- Semantic landmarks, headings, lists, tables, forms, buttons, and links.
- Accessible names and descriptions for controls and icons.
- Keyboard reachability, focus order, visible focus, focus traps, focus return.
- Color contrast and non-color cues.
- Error identification, instructions, validation timing, and recovery.
- Motion, animation, time limits, and reduced-motion behavior.
- Responsive zoom and text resizing without clipping or overlap.

Optional tools:
- axe-core
- Lighthouse accessibility
- Playwright keyboard walkthrough
- Browser accessibility tree

Output:
- Map each finding to WCAG principle/criterion where practical.
- Include exact selector/component/route and reproduction steps.
```

## Responsive Design Audit

```text
Use code-audit-review to audit responsive behavior.

Routes/components:
- <route 1>
- <route 2>

Viewports:
- 360x800 mobile
- 768x1024 tablet
- 1280x800 desktop
- 1440x900 desktop

Check:
- Text wrapping and clipping.
- Horizontal scrolling.
- Fixed toolbars, sticky headers, and modals.
- Cards, tables, dashboards, forms, and chart containers.
- Touch target size and spacing.
- Whether primary actions remain visible and usable.
- Whether dynamic content changes layout unexpectedly.

Output:
- Viewport-specific findings.
- CSS/component-level fix suggestions.
- Regression checks.
```

## Design System Consistency Prompt

```text
Use code-audit-review to audit design system consistency in <paths/components>.

Check:
- Buttons, inputs, selects, tabs, menus, modals, toasts, cards, tables.
- Typography scale and heading hierarchy.
- Spacing, grid, border radius, shadow, icon sizes, and density.
- Token usage versus hardcoded colors/sizes.
- Component variants and disabled/error/loading states.
- Dark mode or theme support if applicable.
- Copy style, labels, microcopy, and error language.

Output:
- Inconsistency table: component, current behavior, expected pattern, fix path.
- Separate functional defects from visual polish.
```

## User Flow Friction Prompt

```text
Use code-audit-review to review the user flow for <task>.

User goal:
Starting point:
Success endpoint:
Required data/actions:
Known pain points:

Review:
- Number of steps and avoidable choices.
- Whether labels match the user's mental model.
- Whether defaults reduce work without hiding risk.
- Whether validation occurs at the right time.
- Whether the flow supports backtracking and recovery.
- Whether permissions or missing data explain what to do next.
- Whether repeated use is efficient, not just first-time understandable.

Output:
- Flow map.
- Friction findings by severity.
- Suggested UX changes.
- Events/metrics to verify improvement.
```

## Frontend Implementation Audit Prompt

```text
Use code-audit-review to audit frontend implementation quality for <feature>.

Check:
- Component boundaries and prop/state ownership.
- Client/server split and data-fetching behavior.
- Loading, error, empty, optimistic, and retry states.
- Effects, subscriptions, stale closures, and cleanup.
- Form validation and API error mapping.
- Accessibility semantics and keyboard behavior.
- Performance: unnecessary rerenders, heavy bundles, image/media loading.
- Test coverage: unit, component, e2e, accessibility, visual regression.

Output:
- Code findings with file:line evidence.
- UI findings with route/viewport evidence.
- Tests to add.
```
