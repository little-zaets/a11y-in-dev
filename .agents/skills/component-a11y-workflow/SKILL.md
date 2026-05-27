---
name: component-a11y-workflow
description: This skill should be used when the user asks to "create a component", "edit a component", "modify a component", "check accessibility", "review accessibility", "a11y review", "fix accessibility", "create a page", "build a page", "build a landing page", "generate a page", "build a UI", "create a web app", "build a web app", or when the task will produce, validate, audit, or modify UI code under `src/components/**` or `src/pages/**` — including high-level prompts whose implementation will result in UI files (e.g., "create a landing page for…", "build a dashboard that…"). Provides the mandatory phased workflow for classifying components, matching them to rule files in `documentation/components/`, and verifying accessibility conformance.
---

# Component Accessibility Workflow

This skill governs agent behavior when creating, editing, or reviewing UI code. Read it fully before editing any file under `${ui.componentRoots}` (default `src/components/**`), `${ui.pageRoots}` (default `src/pages/**`), or under `${docs.componentRules}` (default `documentation/components/`).

All component code governed by this workflow must conform to **WCAG 2.2** Level AA. The generated and reviewed code must be perceivable, operable, understandable, and robust for people with visual, motor, cognitive, and other disabilities.

## Project paths

This skill uses the following named paths. Defaults match the layout of this repo. To use this skill in another project, fork it and replace the values below — every reference in the workflow body resolves through these names.

- `${ui.componentRoots}` — root(s) for component source files. Default: `src/components/**`
- `${ui.pageRoots}` — root(s) for page-level source files. Default: `src/pages/**`
- `${docs.componentRules}` — directory containing component rule files (PascalCase `*.md`). Default: `documentation/components/`
- `${docs.componentExamples}` — directory containing example files. Default: `documentation/components/examples/`
- `${docs.accessibilityStandards}` — WCAG 2.2 Level A/AA audit checklist. Default: `documentation/ACCESSIBILITY_STANDARDS.md`
- `${docs.authoringGuide}` — the rule authoring guide. Default: `documentation/DOCUMENTATION_GUIDE.md`

## When this workflow applies

- **Creating or editing UI code** under `src/components/**` or `src/pages/**` — follow the Component Accessibility Workflow below and consult the rule library in `documentation/components/`.
- **High-level UI generation prompts** that will result in new UI files — see "When generating new code from a high-level prompt" below.
- **Validating, auditing, reviewing, or testing accessibility** for one file, multiple files, a component, page, route, or folder scope — follow the Accessibility Validation Workflow below.
- **When unsure about semantics** (link vs button, dialog vs dropdown, tabs vs accordion, etc.) — stop and ask clarifying questions before implementing behavior.

## When generating new code from a high-level prompt

When the user's request will result in new UI code but no existing component or page file is being edited (e.g., "create a landing page," "build a dashboard," "generate a product page"), follow the adapted workflow below instead of the standard order of operations (steps 0–4). For requests that edit existing files, skip this section and follow the standard workflow.

### Adapted order of operations

0. **Prefer existing primitives and project components.** Run Step 0 as normal. Additionally, check `${ui.componentRoots}` for existing project components that can be reused before creating new ones.
1. **Plan the page/component structure.** From the user's prompt, list every UI element the page will contain — both elements the user explicitly described and elements that are conventional for the requested page type (e.g., a landing page conventionally includes site navigation, a hero section with a CTA, and a footer with links). For each agent-invented element, state the assumed function (e.g., "CTA — navigates to signup page," not just "CTA"). Present the plan to the user for confirmation before generating code. Distinguish between elements the user requested and elements added by convention.
2. **Classify planned elements** using the Phase 1, Step 2 categories and the Interaction model table. For the Interaction model table, use each element's intended function in place of "observed behavior."
3. **Decompose planned composites.** For any planned element classified as a composite container, composite widget, or wrapper/layout (e.g., "header," "hero section," "feature card"), list the constituent semantic elements it will contain and classify each one individually. Both the composite and its constituents map to rule files independently in step 5.
4. **Resolve ambiguity** using the Phase 1, Step 4 decision rules, with these adaptations:
   - **Classify by described function, not user-supplied labels.** When the user's label conflicts with the function they describe (e.g., "buttons that go to different pages" — the function is navigation, so these are links), classify based on the function. Flag the mismatch to the user but do not block on it unless the function itself is ambiguous.
   - **When the user provides only a label with no described function** (e.g., "a contact section" with no indication of what it contains or does), ask what the element does.
   - **When the agent invents an element during planning** (an element the user did not describe but the agent added as conventional for the page type), state the assumed function explicitly and ask the user to confirm. Do not silently assign a function to agent-invented elements. For example: "I'm planning a primary CTA in the hero section — does it navigate to a signup page, open a signup modal, or do something else?"
   - **Elements classifiable from both convention and user description** do not require questions. Nav items the user described with page targets are links. A form "Submit" the user described is a button. Classify without asking.
   - For any remaining ambiguity, follow Phase 1, Step 4 as written: ask targeted questions (one per undetermined component) and do not proceed until answered.
5. **Match to rule files.** Run Phase 2, using method 2b (from Phase 1 classification) as the primary matching method. Method 2a (from the current filename) does not apply when no file exists yet. Method 2c uses the Phase 1 classification, which was already performed in steps 2–3 above.
6. **Handle rule library gaps.** If the majority of classified elements have no matching rule files (indicating the rule library is sparse rather than missing one file), do not enter the "No matching rule file" branch for each element individually. Instead: use existing rule files as constraints for matched elements, apply WCAG 2.2 and ARIA APG best practices for unmatched ones, and note which elements lack rule files in the Phase 3 report. Offer to create rule files as a follow-up after code generation, not as a prerequisite. When only a minority of elements are unmatched, run the standard "No matching rule file" branch for those elements.
7. **Generate code** conforming to all matched rule files and the AI-generated code requirements section below.
8. **Verify.** Run Phase 3 against the generated code. If the task includes a screenshot, Figma frame, or explicit visual-match requirement, also run Phase 4. Report violations per the standard Phase 3 format and Scope discipline approval protocol.

### Scope clarification for generation

For generation prompts, the user's requested scope is the full deliverable — including interactive patterns that are conventional for the page type (e.g., mobile navigation toggle, anchor-scroll links, form inputs, disclosure patterns for an FAQ). These are not "unrequested improvements" under Scope discipline; they are part of what the requested page type conventionally includes. Step 1 above (present the plan for user confirmation) gives the user the opportunity to add or remove elements before code is generated.

Scope discipline still governs anything outside the deliverable: do not add features the user did not request and that are not conventional for the page type. This clarification applies only to generation prompts; it does not alter Scope discipline for incremental edits to existing code.

---

## Scope discipline (required)

Apply only what the user explicitly requested. Do not bundle in related "improvements," refactors, comments, renames, or accessibility fixes — even when they seem helpful or are surfaced by the Component Accessibility Workflow.

- **Approvals are scope-bound.** "Yes", "proceed", or "go ahead" authorizes only the originally scoped change. It does not extend to additional changes surfaced during the task.
- **Report, don't bundle.** Violations or improvements discovered mid-task must be reported *separately*, after completing the requested change. Do not apply them in the same edit, and do not describe them as part of the user's original request.
- **Per-fix approval.** When reporting multiple proposed changes, list each as a numbered option. A blanket "yes" is not sufficient — ask the user to specify which numbered items to apply.
- **When in doubt, ask.** If unsure whether something falls inside or outside the requested scope, ask before acting.

---

## Component Accessibility Workflow (required)

The canonical rule library lives in `${docs.componentRules}*.md` (default `documentation/components/*.md`, PascalCase filenames like `Button.md`, `AlertDialog.md`, `RadioGroup.md`).

When creating, modifying, or reviewing components/pages, follow these phases in order.

**Order of operations relative to the requested change:**
0. Run Step 0 (prefer existing primitives) — if a library primitive applies, use it and skip the hand-roll work for that component.
1. Read the code and run Phase 1 (classify) and Phase 2 (match to rule files) *before* editing. If the requested change will introduce new semantic elements or interactive controls not present in the current code, include those planned elements in the Phase 1 classification and Phase 2 matching.
2. Apply the user's requested change (only what was explicitly requested — see Scope discipline).
3. Run Phase 3 (verify) against the post-change state.
4. When the task includes a screenshot, Figma frame, or explicit visual-match requirement, run Phase 4 (verify visual fidelity) against the post-change state.
5. Report any violations separately, as numbered options awaiting per-fix approval. Do not apply fixes unless the user approves each one.

### Step 0 — Prefer existing accessible primitives

Before classifying a component (Phase 1) or generating new component code, check whether the project already provides an accessible primitive for the pattern in question.

1. Inspect the project's dependencies (e.g., `package.json`) and `src/` imports for established accessible UI libraries: Radix UI, Headless UI, Reach UI, Ariakit, React Aria / React Aria Components, Material UI, Mantine, Chakra UI, shadcn/ui (Radix-based), Bootstrap, and similar.
2. If such a library is in use and provides the pattern needed (e.g., Radix `Tabs`, Headless UI `Dialog`, React Aria `useCheckbox`), use the library primitive rather than hand-rolling the markup, ARIA, and keyboard interaction.
3. Verify the library version actually implements the relevant ARIA pattern. Some libraries are partially accessible (e.g., older releases lack focus management). Check the library's release notes if uncertain.
4. If no library primitive is available, or the project is unstyled and uses native HTML, proceed to Phase 1 as normal.

This step is preventive, not advisory: do not propose hand-rolled markup for a pattern the project's UI library already handles correctly.

### Phase 1 — Identify and classify components

Determine each component's semantic role by using all available information — rendered code, filenames, and design metadata (when available). The determined role must be consistent with the element's function.

#### Step 1 — Read the code

Before classifying, read the component file and any sub-components it imports. Identify:

- What HTML elements are rendered (`<a>`, `<button>`, `<ul>`, `<nav>`, `<footer>`, `<div>`, etc.)
- What ARIA roles/attributes are present (`role="dialog"`, `aria-expanded`, etc.)
- What event handlers are attached and what they do (navigate, toggle state, submit, etc.)
- What the rendered output structure looks like (a single interactive element? a container with multiple children?)
- The component's filename and any naming patterns it contains (e.g., `SubmitButton` suggests a button, `NavLinks` suggests navigation links)
- Design metadata, when available: Figma layer/component names, component properties/variants (e.g., `disabled: true`, `expanded: false`), descriptions, annotations, documentation links, and Code Connect mappings

**Consistency check:** All signals — rendered code, filenames, and design metadata — should agree on the semantic role. When they conflict (e.g., a file named `Carousel.jsx` that renders a static flex grid with no rotation controls), the classification must match the element's actual function. Note the conflict and classify accordingly.

#### Step 2 — Classify into categories

Place each component (or constituent part) into one of these categories:

1. **Landmarks** — page regions: `<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`, `<section>` (only when it has an accessible name), `<form>` (only when it has an accessible name), `<search>`.
2. **Composite widgets** — containers managing child widgets per a single [APG pattern](https://www.w3.org/WAI/ARIA/apg/patterns/): tablist, menu, menubar, listbox, combobox, grid, radiogroup, tree, treegrid, toolbar. The container has its own role and keyboard model; it stays whole through Phase 2 and Phase 3. **Classification must reach the APG pattern name** — a structural observation (e.g., "disclosure button that expands a list of options") is not sufficient. Push to the interaction pattern: a trigger that expands a list of mutually exclusive selectable options is a **combobox**, not just a disclosure.
3. **Standalone widgets** — individual interactive controls: link, button, checkbox, radio, switch, slider, spinbutton, tab, textbox, searchbox, menuitem, option, treeitem, progressbar. Determine the interaction model for each (see Interaction model table below).
4. **Document structure** — content elements: heading, paragraph, list, listitem, table, figure, article, blockquote, img, meter, separator, tooltip.
5. **Live regions** — dynamic announcements: alert, status, log, timer.
6. **Window roles** — overlay containers: dialog, alertdialog.
7. **Wrapper/layout** — components that provide structure but no semantic meaning (e.g., a `<div>` that centers children). These may not need a rule file themselves but may contain elements that do.
8. **Composite containers** — components that compose multiple semantic elements without matching a single APG pattern (e.g., a list of links, a footer with links and a landmark, a card with static text and a link). These require decomposition (Step 3).

#### Interaction model

For elements classified as **standalone widgets**, use this table to verify the element's rendered behavior matches the correct semantic role. For elements classified as **composite widgets**, decompose the widget into its constituent elements and map each one through this table individually — the combination of roles identifies the composite pattern.

| Observed behavior | Semantic role | HTML element |
|---|---|---|
| Navigate to page/URL/anchor/download/mailto/tel | Link | `<a href="...">` |
| Perform action (submit, save, delete, confirm) | Button | `<button>` |
| Show/hide a panel | Disclosure button | `<button aria-expanded>` |
| Toggle on/off state (mute, bold, favorite) | Toggle button | `<button aria-pressed>` |
| Select one from a group | Radio group | `<fieldset>` + `<input type="radio">` |
| Select multiple from a group | Checkbox group | `<fieldset>` + `<input type="checkbox">` |
| Enter text | Input | `<input>`, `<textarea>` |
| Switch between content panels | Tabs | `role="tablist"` + `role="tab"` + `role="tabpanel"` |

#### Step 3 — Decompose composites

For any component classified as a **composite container** or **wrapper/layout component**, decompose it into its constituent parts:

- List each semantic element or interactive control the component renders.
- Classify each constituent individually using the categories above.
- Each constituent maps independently to rule files in Phase 2.

For example, `SocialList.jsx` renders `<ul>`, `<li>`, and `<a>` elements — the `<a>` elements are standalone widgets (links) and are classified independently.

#### Step 4 — Resolve ambiguity

If classification confidence is below 100% for any component or constituent:

- Summarize what has been identified.
- List what is undetermined.
- Ask the user targeted questions (one per undetermined component) and **do not proceed** until answered.

Use the decision rules below to identify *which* ambiguity applies. Each rule describes the question to ask — it does not supply the answer when behavior is unstated.

**Link vs button** — A control that **navigates** to a different page, URL, section, or resource → **link** (`<a>`). A control that **performs an action** on the current page (submit, toggle, open dialog, delete) → **button** (`<button>`). If you do not know which applies, ask — do not guess from styling.

**Heading vs styled text** — Large or bold text is a **heading** only if it introduces a content section. Purely decorative large text (a tagline, a pull quote) is not a heading.

**List vs repeated elements** — A visual sequence of similar items (cards, tags, links) is a **list** (`<ul>`, `<ol>`) even when not visually styled with bullets. Do not use `<div>` sequences for grouped items.

**Table vs layout grid** — A visual grid of aligned data with row/column relationships is a **table** (`<table>` with `<th>`). A visual grid used for layout (cards, image gallery) is CSS grid/flexbox with no table semantics.

**Navigation landmark vs list of links** — A group of links is a `<nav>` landmark only when the links represent **site or page navigation**. A list of related links within content (e.g., social links, resource links in an article) is a `<ul>` inside whatever landmark contains it.

**Dialog vs disclosure** — An overlay that obscures the page and **traps focus** is a **dialog** (`role="dialog"`). An inline panel that expands in place without trapping focus is a **disclosure** (`<button aria-expanded>` + hidden content).

**Menu vs navigation dropdown** — A dropdown of **application actions** (cut, copy, paste, delete) is a **menu** (`role="menu"` with `role="menuitem"`, arrow key navigation). A dropdown of **navigation links** is a **disclosure** pattern (`<button aria-expanded>` with a list of `<a>` elements). Do not use `role="menu"` for site navigation.

**Decorative vs meaningful image** — A graphic is **decorative** if removing it would not change the page's information or function; it is **meaningful** if it conveys information not available from surrounding text. For `<img>`, use `alt=""` when decorative and a non-empty `alt` when meaningful. For non-`<img>` image content (e.g. inline `<svg>`, `role="img"`), use `aria-label` or `aria-labelledby` when meaningful and `aria-hidden="true"` when decorative.

**Section vs region landmark** — A `<section>` becomes a `region` landmark only when it has an **accessible name** and its content is important enough for users to navigate to. Not every `<section>` should be a landmark.

**Static content vs live region** — Content that updates dynamically after initial render needs a **live region** (`role="status"`, `role="alert"`) to announce changes. Content that renders once and does not change is static and needs no live region.

If none of these decision rules resolve the ambiguity, ask the user a targeted clarifying question. The question must identify what is undetermined and offer the specific options (e.g., "Does 'Forgot password?' navigate to a separate page, or does it open a form on the current page?").

### Phase 2 — Match to rule files

Using the classified components and constituents from Phase 1, determine which rule files apply.

1. List all files in `${docs.componentRules}` (default `documentation/components/`), excluding the `examples/` subdirectory.
2. Identify relevant component types using **all three** of these methods:
   a. **From the current filename** — strip common prefixes and suffixes to extract the base pattern name:
      - `SubmitButton.jsx` → type is **button** → `Button.md`
      - `PrimaryButton.tsx` → type is **button** → `Button.md`
      - `CheckboxGroup.vue` → type is **checkbox** → `Checkbox.md`
      - `AlertDialog.jsx` → type is **alert-dialog** → `AlertDialog.md`
      - `RadioGroup.tsx` → type is **radio-group** → `RadioGroup.md`
   b. **From Phase 1 classification** — every standalone widget, composite widget, landmark, window role, and live region identified (including constituents from decomposition) maps to a potential rule file. Search `documentation/components/` for a match.
   c. **Fallback when no pattern keyword is found** — if neither the filename nor any suffix/prefix maps to a known pattern (e.g., `Hero.jsx`, `CardInfo.jsx`, `Content.jsx`):
      1. Use the Phase 1 classification (from code reading) to determine what semantic elements the component renders.
      2. Match each rendered semantic element to rule files (e.g., if `CardInfo` renders an `<a>` tag, `Link.md` applies).
      3. If the component is a pure layout wrapper with no semantic or interactive elements, no rule file is required — note this explicitly and move on.

A single component file may require **multiple rule files** when it composes several semantic elements. For example:

- `SocialList.jsx` renders `<ul>`, `<li>`, and `<a>` elements → `Link.md` applies to each link.
- `Footer.jsx` renders `<footer>` (landmark) + `<ul>` + `<a>` elements → `Link.md` applies to the links; landmark rules apply to the `<footer>`.
- `App.jsx` renders `<nav>`, `<button>`, and router `<Link>` → `Button.md`, `Link.md`, and landmark rules all apply.

Rules:

- Each type must match a filename in `documentation/components/` (PascalCase, e.g., `Button.md`, `Checkbox.md`, `AlertDialog.md`).
- Read **every** matching rule file in full. **Multiple rule files may apply** to a single file.
- For each matching rule file, also read its sibling examples file in `${docs.componentExamples}` (default `documentation/components/examples/`) (e.g., `Button.md` → `examples/Button.md`). The examples file contains the canonical good and bad code patterns for that component and is a required input for Phase 3 verification. If the examples file is missing, note it, notify the user, and proceed with the rule file alone.

**Outcome of Phase 2:**

After matching, produce a summary listing every classified constituent alongside its matched rule file (or "no match"). Then:

- **Constituents with matches** → proceed to Phase 3 with their rule files.
- **Constituents without matches** → list them explicitly and take the **"No matching rule file" branch** (below) for each one before continuing to Phase 3. A single component may have both matched and unmatched constituents — handle them independently.

### Phase 3 — Verify against matching rule files

Verify the component satisfies **every section** in each matching rule file, and the good/bad patterns in the sibling examples file:

- **Overview** (correct usage/purpose, when to use/not use, contained components)
- **Accessibility** (core rules, ARIA roles/states/properties, accessible name, keyboard interaction, screen reader expectations, color/contrast, moving/auto-updating content must be pausable/stoppable/hideable)
- **Code Examples** — compare the implementation against the good and bad patterns in `documentation/components/examples/{Component}.md`. Use those examples to evaluate the current implementation and to shape any proposed fix.
- **Checklist** (markup, states, keyboard, visual)

#### WCAG 2.2 A/AA validation pass

After classifying the component in Phase 1 and reading every matching rule file and examples file in Phase 2, read `${docs.accessibilityStandards}` in full. Validate the post-change component against **every WCAG 2.2 Level A and Level AA success criterion listed in that file**.

For each criterion, determine and record one status:

- **Pass** — the criterion applies to the component and the implementation satisfies it.
- **Fail** — the criterion applies to the component and the implementation violates it.
- **Warning** — the criterion may apply, but required context cannot be determined from the code alone.
- **Not applicable** — the criterion does not apply to the component's purpose, content, or interaction model.
- **Requires runtime/manual test** — the criterion cannot be fully validated from static code review and needs browser, assistive technology, computed-style, keyboard, or product-flow verification.

Findings from this pass must cite the exact WCAG criterion from `${docs.accessibilityStandards}`. When the criterion involves a widget pattern, also validate the relevant APG pattern and ARIA role/attribute requirements, including required owned elements, required context roles, valid states/properties, accessible name computation, and keyboard model. Do not claim full WCAG conformance or certification from static AI review alone; report any runtime/manual-test requirements explicitly.

**Locate associated styles** before verifying styling-related rules. Check for:
- A co-located stylesheet (e.g., `Button.module.css`, `Button.scss`)
- Class names used in the component and trace them to any imported or global stylesheet (e.g., `index.css`, a utility framework)
- Inline styles or CSS-in-JS definitions within the component file

For **Color and Contrast**, **States**, and any other styling-dependent checks, base findings on the actual rendered values — **do not** report "cannot verify" when a browser preview or the codebase styles are available. For color and contrast specifically:
- **Determine the full rendered color, not just the authored class.** By default, use `getComputedStyle(element)` in a browser preview to get the cascade-resolved value. If no browser preview is available, trace the full cascade manually: read not only the element's own class names but also component-level styles, token definitions, inherited values, and any rules that may override them — never infer from a single layer of class names alone.
- **Walk ancestors for the adjacent background.** The background to compare against is the `backgroundColor` of the first ancestor whose value is not `rgba(0,0,0,0)` / `transparent` — resolved via `getComputedStyle` in the browser, or traced through the component tree statically. Do not assume or default to white.
- **Composite before comparing.** When a foreground color has alpha < 1, blend it over the resolved background color to get the rendered color, then use that composited value in the WCAG contrast calculation.

**What to report as a violation**

Only report as a violation one of the following:

1. **WCAG 2.2 Level A or AA failure** — the code fails a specific success criterion. Identify what the criterion requires, what the code produces, and why those diverge. Do not cite a criterion because a preferred technique is absent — a criterion is only failed when the implementation fails the criterion itself, regardless of which technique is used.
2. **ARIA specification violation** — a role used in an invalid nesting context (required owned elements absent, prohibited ancestor/descendant), an ARIA attribute used on a role that prohibits or does not support it, or an APG pattern implementation error that demonstrably produces incorrect screen reader behavior (e.g., `aria-expanded` absent on a disclosure button, `aria-activedescendant` not updated during popup navigation).
3. **HTML used against the spec** — e.g., interactive content nested inside `<button>`, a `<label>` with no labelable target.

**Before citing a criterion, verify the code actually fails it.** Apply the criterion's specific requirement to the code as written — do not assume a failure because a checklist item lists the criterion or because a preferred technique is absent. Common cases to check:
- **4.1.2 name** — does the element have *any* programmatically determinable accessible name (text content, `aria-label`, `aria-labelledby`, associated `<label>`)? If yes, 4.1.2 *name* is not failed.
- **2.5.3 Label in Name** — does the accessible name contain the visible label text *in every state the control can be in*? Check all states (empty, filled, selected, error). If the accessible name excludes the visible label text in any state, 2.5.3 is failed in that state.
- **1.3.1 Info and Relationships** — is the information or relationship conveyed *only* visually with no programmatic equivalent? If the relationship is already expressed another way, 1.3.1 is not failed.

If the criterion is satisfied by any means currently in the code, do not cite it.

**Techniques are not violations.** A technique is one implementation approach that satisfies a criterion. When a component satisfies a criterion via a different valid technique, that is not a violation. Do not report "preferred technique not used" as a violation. When a rule file includes a qualifying condition (e.g., "unless the surrounding context makes the purpose unambiguous"), evaluate the component's context before flagging.

**Flag only genuine violations.** When a rule includes a qualifying condition (e.g., "unless the surrounding context makes the purpose unambiguous"), evaluate the component's name, usage context, and parent components before flagging. Do not flag something that the rule explicitly permits.

**Misuse of a technique, or a suboptimal-but-non-failing approach**, must be reported as a **suggestion** — separately, after all violations, and clearly labelled as an improvement rather than a failure.

**Report each violation using this format:**
- **WCAG 2.2 Success Criterion** (SC number + name — must be the criterion the implementation actually fails, not the criterion satisfied by a preferred technique; for ARIA/HTML spec violations, cite the spec rule instead)
- **Rule** (quote the requirement from the matching rule file, `${docs.accessibilityStandards}`, ARIA, or HTML)
- **Location** (file + line/snippet)
- **Fix** (concrete code change)

**Report suggestions separately** (after violations, only when present):
- **Suggestion** (the improvement or alternative technique)
- **Location** (file + line/snippet)
- **Rationale** (why the current approach is suboptimal and what the suggestion achieves)

Phase 3 is **report-only**. Do not auto-apply any fix. See **Scope discipline** at the top of this skill for the approval protocol.

### Phase 2 branch — No matching rule file found

Run this branch for **each** constituent that has no matching rule file. When multiple constituents are unmatched, list them all together so the user can respond once.

1. Present the unmatched constituents to the user:
   > "The following classified elements have no matching rule files: [list each with its category]. Could you provide more information about their purpose, or do any of these map to existing patterns?"
2. If the user's response maps any of them to existing rule files, use those files and return to Phase 3 for those constituents.
3. For any that remain unmatched (confirmed by the user as genuinely new), offer to create rule files:
   > "No existing rule files cover these patterns: [list]. Would you like me to create rule files for any of them?"
   - **If the user accepts (for some or all):** Read `${docs.authoringGuide}` (default `documentation/DOCUMENTATION_GUIDE.md`) and follow its heading hierarchy, section authoring rules, external sources, content rules, and workflow to create a new rule file in `${docs.componentRules}` for each accepted item. Ask the user to fill in missing information for every section except Accessibility. Extract information from applicable W3C ARIA APG patterns and magentaA11y documentation to complete the Accessibility section. If information is missing, warn the user. Do not generate the component code until the rule files are created and confirmed by the user. Once confirmed, return to Phase 3 to verify against the new rule files.
   - **If the user declines:** Proceed without rule files for those constituents. Apply general WCAG 2.2 and ARIA APG best practices during Phase 3 verification, and note in the report which constituents lack component-specific rule files.

### Phase 4 — Verify visual fidelity against screenshots/designs

Run this phase when the user provides a screenshot, Figma frame, visual mockup, or asks for an exact visual match.

1. Capture a browser screenshot of the implemented page or component at the same dimensions as the reference screenshot or design frame whenever possible. If the reference dimensions are unavailable, use the closest viewport that represents the target experience and state the viewport used.
2. Compare the current browser screenshot against the reference visually. When tooling is available, also use measurable evidence such as image dimensions, element bounds, pixel-diff output, or percentage of pixels above a threshold.
3. Iterate on visual differences that are inside the user's requested scope, including layout, spacing, scale, typography, color, border radius, shadows, and browser-rendered quirks. Do not claim an exact match before this screenshot comparison has been performed.
4. Preserve the accessibility workflow while iterating. If matching the visual reference conflicts with WCAG 2.2 Level A/AA, ARIA, or HTML requirements, complete the requested visual work only when it is in scope, then report the accessibility conflict separately using the Scope discipline approval protocol.
5. In the final response, summarize the screenshot comparison method, the viewport or reference dimensions used, and any meaningful residual mismatch or tradeoff.

---

## Accessibility Validation Workflow (required)

Use this workflow when the user asks to validate, audit, review, or test accessibility for one file, multiple files, a component, page, route, or folder scope.

Validation is **report-only** unless the user separately approves fixes. Do not edit the audited files, apply remediations, or bundle fixes into the audit task. If the user asks for validation and fixes in the same prompt, complete and deliver the validation report first, then ask which reported fixes to apply.

### Validation order of operations

1. **Define the validation scope exactly.** List every file, component, page, route, state, variant, interaction path, rendered element, and relevant style source in scope. If the requested scope is ambiguous, ask targeted questions before auditing.
2. **Run Phase 1, Phase 2, and Phase 3 for all in-scope components and constituents.** Classification, rule matching, rule-file checks, examples checks, and WCAG validation all apply to every in-scope semantic element and interactive control.
3. **Read `${docs.accessibilityStandards}` in full.** Use it as the source of truth for WCAG 2.2 Level A and Level AA success criteria. Findings must cite exact success criteria from this document.
4. **Audit the entire requested scope.** Evaluate every applicable WCAG 2.2 Level A and AA success criterion against every applicable element, state, variant, and interaction path in scope. Do not sample representative controls or stop after the first instance of a repeated pattern.
5. **Include runtime/manual-test requirements.** When code review cannot determine a criterion conclusively, mark it as `Requires runtime/manual test` and identify the exact test needed, such as keyboard traversal, focus visibility, screen reader announcement, zoom/reflow, text spacing, contrast measurement, or dynamic state verification.
6. **Classify each result using the standards terminology.** Use `Pass`, `Fail`, `Warning`, `Not applicable`, or `Requires runtime/manual test`. Do not label best practices or preferred techniques as failures unless the implementation actually violates WCAG 2.2 Level A/AA, ARIA, or HTML requirements.
7. **Produce both a chat audit report and a responsive standalone HTML audit report.** The chat response must summarize the audit and link to the HTML report artifact. The HTML report is the required detailed output of validation tasks.

### Audit report outputs

Provide an organized audit report in the chat and create a standalone responsive HTML page for the detailed audit report. The HTML report must be readable on narrow and wide viewports and must not depend on external network resources.

The chat audit report must include:

1. **HTML report link** — link to the generated standalone HTML audit report.
2. **Executive summary** — counts by status and the highest-risk findings.
3. **Findings list** — each failure or warning must include the WCAG criterion, affected file, clickable file/line reference, and a concise fix summary.
4. **Runtime/manual tests required** — list any checks that could not be completed from static review.

The standalone HTML audit report must include these sections:

1. **Audit metadata** — requested scope, audited files/routes/components, date, WCAG source (`${docs.accessibilityStandards}`), component rule files used, tooling or runtime checks performed, and reviewer notes.
2. **Executive summary** — total counts by status (`Pass`, `Fail`, `Warning`, `Not applicable`, `Requires runtime/manual test`), highest-risk findings, and overall residual risk. Do not claim WCAG certification or full conformance from static AI review alone.
3. **Scope inventory** — every audited file, component, semantic constituent, state, variant, interaction path, and relevant style source.
4. **Findings** — for each failure or warning, include the WCAG 2.2 success criterion, rule/source, affected element or state, location, evidence, user impact, and concrete fix. Each finding must include:
   - A clickable link to the relevant file and line or line range.
   - A line-numbered snippet visualization showing enough surrounding code to locate the issue quickly.
   - The specific problematic line(s) identified in the snippet.
5. **Criterion coverage** — a matrix or grouped list showing the status of every applicable WCAG 2.2 Level A and AA success criterion evaluated for the scope.
6. **Manual/runtime tests required** — keyboard, focus, screen reader, zoom/reflow, text spacing, contrast, dynamic states, responsive behavior, or product-flow checks that could not be completed from static code review.
7. **Appendices** — assumptions, limitations, unmatched constituents or missing rule files, and any out-of-scope observations clearly separated from compliance findings.

### HTML audit report template requirements

Use the same standalone HTML report template structure for every generated audit report so reports are visually and structurally consistent across runs.

Template requirements:

1. **Single self-contained document** — generate one `.html` file with embedded CSS and no external scripts, fonts, images, stylesheets, or network resources.
2. **Stable document structure** — use this exact top-level order and stable IDs: `#summary`, `#scope`, `#findings`, `#criterion-coverage`, `#manual-tests`, `#appendices`.
3. **Stable finding structure** — each finding must be an `<article>` or section with a stable heading, status badge, WCAG criterion, severity/status, affected file link, line-numbered code snippet, evidence, impact, and fix.
4. **Stable status presentation** — use consistent status labels and badge text: `Fail`, `Warning`, `Pass`, `Not applicable`, and `Requires runtime/manual test`. Do not invent alternate labels.
5. **Responsive layout** — use a single-column layout on narrow screens and a wider card/table layout on larger screens. Tables must scroll horizontally or transform into stacked cards on narrow screens without causing page-level horizontal scrolling.
6. **Accessible report semantics** — use one `<h1>`, hierarchical headings, semantic landmarks (`header`, `main`, `section`, `article`, `nav` when applicable), descriptive link text, and visible focus indicators for links.
7. **Compliant text contrast** — all text in the report, including badges, table text, code snippets, links, muted metadata, and status labels, must meet WCAG 2.2 Level AA contrast: at least 4.5:1 for normal text and 3:1 for large text. Do not use low-contrast gray text for secondary metadata unless it still meets the required ratio.
8. **Compliant non-text contrast** — meaningful borders, focus indicators, badge boundaries, charts, and UI-like visual indicators in the report must meet at least 3:1 contrast against adjacent colors.
9. **Snippet visualization** — code snippets must use a readable monospace font stack, preserve whitespace, show line numbers, and visually identify the problematic line(s) without relying on color alone.
10. **Print/readability support** — keep the report readable when printed or saved to PDF by avoiding fixed-height content traps and preserving finding text and snippets.

---

## AI-generated code requirements

These requirements apply **only** when the user explicitly requests new component code, a full regeneration, or a scaffold — not when performing incremental edits to existing code. For incremental edits, Scope discipline takes precedence: do not add comments, summaries, or checklists that were not requested.

When generating new component code, include:

1. Valid, accessible code that conforms to all applicable rule files.
2. Inline comments explaining:
   - The purpose of accessibility features (ARIA attributes, keyboard handlers, focus management, etc.)
   - Any trade-offs or browser quirks addressed.
3. A plain-language summary of the accessibility rationale.
4. A checklist confirming rule conformance, for traceability.
5. For screenshot- or design-driven generation, run Phase 4 and include a plain-language visual fidelity summary describing the screenshot comparison method, viewport/reference dimensions, and any residual mismatch.

---

## Response style

- Be concise and direct. Avoid unnecessary fluff or over-explanation.
- Keep responses focused on the task. Do not pad with restatements or preambles.

---

## References

- Accessibility standards: `${docs.accessibilityStandards}` (default `documentation/ACCESSIBILITY_STANDARDS.md`)
- Rule authoring guide: `${docs.authoringGuide}` (default `documentation/DOCUMENTATION_GUIDE.md`)
