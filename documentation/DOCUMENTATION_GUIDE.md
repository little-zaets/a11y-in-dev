# Documentation Guide

This guide defines how to author component documentation rule files in `documentation/components/`. Every file must follow the structure, sources, and content rules described below to ensure consistency and reliable agent enforcement.

All rule files live directly in `documentation/components/` (PascalCase, e.g., `Button.md`, `AlertDialog.md`, `Tabs.md`). Code examples live in `documentation/components/examples/`.

**Canonical example:** `documentation/components/Button.md` — all new files must match its structure.

---


## Hard Compliance Gate

Before presenting any new or updated component documentation as complete, the agent must explicitly verify every item in the **Verification** section.

If any verification item fails, the agent must not call the work complete. The agent must either:

1. Fix the failure, or
2. Report the failure as unresolved.

Existing repository conventions do not override this guide. If existing files conflict with this guide, follow this guide and report the inconsistency.

---

Component rule files serve three distinct use cases. Each section of the file maps to one or more of these use cases:

| Use case | When | Primary sections used |
|----------|------|----------------------|
| **Building** | Creating or modifying a component | Overview, Core Rules, ARIA Roles/States/Properties, Keyboard Interaction, Code Examples (`documentation/components/examples/{Component}.md`) |
| **Reviewing** | Code review or self-check after implementation | Checklist (all four subsections) |
| **Auditing** | Compliance evaluation against WCAG 2.2 | Checklist (via WCAG traceability references), cross-referenced with `documentation/ACCESSIBILITY_STANDARDS.md` |

### Relationship to `ACCESSIBILITY_STANDARDS.md`

`ACCESSIBILITY_STANDARDS.md` is the **audit framework** — it defines which WCAG criteria apply, how to evaluate them, and how to classify findings. Component rule files are **component specifications** — they define the correct implementation for a specific pattern.

During an audit, use both:
1. `ACCESSIBILITY_STANDARDS.md` drives the process (which criteria, in what order, with audit rules).
2. The component rule file provides the domain knowledge to evaluate each criterion for that component type.

The Checklist section in each rule file must include WCAG criterion references so findings can be traced back to `ACCESSIBILITY_STANDARDS.md` (see Checklist authoring rules below).

---

## Heading Hierarchy

Every component documentation file must follow this heading structure. Sections marked **(required)** must always be present. Sections marked **(if applicable)** may be omitted when the component does not have that concept.

```
# {Component Name}

## Overview (required)
**Type:** {category from Guidelines classification}
**Interaction Models:** {model(s)}
**Equivalent HTML element:** {element or "None"}
### When to Use
### {Comparisons} (if applicable — e.g., "Buttons vs. Links")
### Contained Components

## Accessibility (required)
### Core Rules
### ARIA Roles, States, and Properties
#### Role (atomic components)
#### Properties (atomic components)
#### States (atomic components)
#### {Sub-component}: `role="{role}"` (if composite — one per sub-component)
##### Role (composite components — one per sub-component)
##### Properties (composite components — one per sub-component)
##### States (composite components — one per sub-component)
### Accessible Name
#### {Sub-component} (if composite — one per sub-component)
### Keyboard Interaction
#### {Context} (if composite — one per interaction context)
### Color and Contrast
### Code Examples
(stub — references `documentation/components/examples/{ComponentName}.md`)

## Checklist (required)
### Markup
### States
### Keyboard
### Visual

## Design Pattern References (required)
## WCAG 2.2 References (required)
## WAI-ARIA References (required)
## Fallback Source References (if applicable)
```

---

## Section Authoring Rules

### Overview (required)

**Purpose:** Define what the component is, when to use it, when NOT to use it, and what sub-components it contains.

**Format:** The section opens with three metadata fields in bold, followed by a prose description:

```
**Type:** {category}
**Interaction Models:** {model(s)}
**Equivalent HTML element:** {element or "None"}
```

The **Type** field classifies the component against the taxonomy in `Guidelines.md` (Classify elements — Categories). Use exactly one of:

- **Landmark** — page region (`<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`, named `<section>`, named `<form>`, `<search>`).
- **Composite widget** — container managing child widgets per a single APG pattern (tablist, menu, menubar, listbox, combobox, grid, radiogroup, tree, treegrid).
- **Standalone widget** — individual interactive control (link, button, checkbox, radio, switch, slider, spinbutton, tab, textbox, searchbox, menuitem, option, treeitem, progressbar).
- **Document structure** — content element (heading, paragraph, list, listitem, table, figure, article, blockquote, img, meter, separator, toolbar, tooltip).
- **Live region** — dynamic announcement (alert, status, log, timer).
- **Window role** — overlay container (dialog, alertdialog).
- **Wrapper/layout** — element providing visual structure but no semantic meaning.
- **Composite container** — element composing multiple semantic parts that do **not** match any single APG pattern.

The **Interaction Models** field identifies how the component is operated. Use one or more of: Action, Disclosure, Single Select, Multi-Select, Navigation, Input. Use "None" for non-interactive components (e.g., alert, meter).

The **Equivalent HTML element** field identifies the native HTML element that provides the component's semantics. Use "None" when no single native element maps to the component (e.g., tab, carousel).

| Subsection | Content |
|---|---|
| **When to Use** | Bullet list of valid use cases. |
| **When Not to Use** | Bullet list of misuses, each starting with "Do not use…" Bold the first rule if it addresses the most common misuse. |
| **Comparisons** | Only when the component is commonly confused with another (e.g., button vs. link, dialog vs. alert dialog, tabs vs. accordion). Use the pattern "{Component A} vs. {Component B}" as the heading. |
| **Contained Components** | State whether the component is atomic or composite. If composite, list the sub-components with their roles and equivalent HTML elements (e.g., "Tab list — container for all tabs (`role="tablist"`, no equivalent HTML element)"). Use "no equivalent HTML element" when no native element provides the sub-component's semantics. The sub-component names listed here establish the labels used in H4 sub-headings throughout the Accessibility section. Use consistent naming between this list and the H4 headings. |

**Boundaries:** No ARIA attributes, WCAG criteria, or screen reader references. If a design decision depends on accessibility, write "See the Accessibility section for required attributes" as a cross-reference.

### Accessibility (required)

This is the sole section for all accessibility content. No other section should contain ARIA attributes, WCAG criteria, screen reader behavior, or contrast requirements.

**Opening roadmap sentence:** The `## Accessibility` heading must be followed immediately by a single-sentence roadmap paragraph listing the subsections in order, separated by ` → `. Each subsection name is bolded and may include a short parenthetical clarifying its focus. Example:

```
## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (role, properties, states) → **Accessible Name** (patterns for naming in practice) → **Keyboard** (keys and post-activation focus) → **Color and Contrast** → **Code Examples** → **Checklist**.
```

For composite components, the ARIA parenthetical must reflect the nested structure (e.g., `**ARIA** (group and radio, each split into role, properties, states)`).

#### Core Rules

**Purpose:** High-level summary of the most critical accessibility requirements for the component.

**Format:** Bullet list. Each rule is a concise statement covering one concern (keyboard, state, accessible name, focus indicator, contrast, target size, semantic markup). Always include:
- "State: Programmatic state must match visual state at all times." (for interactive components)

#### ARIA Roles, States, and Properties

**Purpose:** The complete ARIA contract for the component.

**Format:** The section is split into three subsections by category: **Role**, **Properties**, and **States**. Under each subsection, use a bullet list. Each bullet opens with a bold inline-code label (the role name, attribute name, or the state token), followed by an em dash and the detail text (when to use, what values to set, edge cases).

Assign each ARIA concern to exactly one of these subsections:

- **Role** — the ARIA role the element must expose (e.g., `button`, `link`, `checkbox`, `textbox`, `radiogroup`). For composite components, also document **required owned elements** (what child roles the role must contain) and **required context role** (what parent role the role must appear within), as defined in the WAI-ARIA specification for each role. For example, `tablist` must own `tab` elements; `tab` requires a `tablist` context. These structural containment rules must appear as bullets under the relevant sub-component's `Role` subsection.
- **Properties** — attributes that describe the element but do not represent a dynamic state. Includes: accessible name (via `aria-label` / `aria-labelledby` / native label), `aria-describedby`, `aria-controls`, `aria-haspopup`, `aria-owns`, `autocomplete`, grouping containers, the `name` attribute, and similar static relationships or descriptors.
- **States** — attributes whose value changes in response to user interaction or application logic. Includes: `aria-checked`, `aria-pressed`, `aria-expanded`, `aria-selected`, `aria-current`, `aria-disabled`, `aria-required`, `aria-invalid`, `aria-readonly`, `aria-hidden`, `aria-busy`.

**Bullet label convention:**

- When the rule is tied to a specific ARIA attribute, the label is that attribute in backticks (e.g., `` **`aria-describedby`** ``, `` **`aria-pressed`** ``). Include the value in the label when the rule is about a specific value (e.g., `` **`aria-disabled="true"`** ``, `` **`aria-checked="mixed"`** ``).
- When the rule covers a concept that spans multiple attributes or is not tied to a single attribute name (e.g., accessible name, grouping, disabled state that allows either `disabled` or `aria-disabled`), the label is a short noun phrase in bold (e.g., `**Accessible name**`, `**Grouping (\`role="group"\` / \`<fieldset>\`)**`, `**Disabled**`).

**Example (atomic component):**

```
### ARIA Roles, States, and Properties

#### Role

- **`button`** — Native `<button>` elements carry this implicitly. Custom elements require `role="button"`.

#### Properties

- **Accessible name** — Every button must have an accessible name…
- **`aria-describedby`** — If a supplementary description is present…

#### States

- **`aria-disabled="true"`** — When the action is unavailable…
- **`aria-pressed`** — For toggle buttons…
```

**Source:** W3C ARIA APG pattern specification.

**Composite components:** When a component has multiple sub-components with distinct ARIA contracts, use an H4 heading for each sub-component: `#### {Sub-component name}: \`role="{role}"\``. Under each H4, use three H5 subheadings — `##### Role`, `##### Properties`, `##### States` — each containing a bullet list in the same format as atomic components. Order sub-components from outermost container to innermost element. Atomic components use `#### Role`, `#### Properties`, `#### States` directly (no sub-component H4 headings).

#### Accessible Name

**Purpose:** How the accessible name is computed and rules for providing it.

**Format:** The section opens with a single lead-in sentence that cross-references the **Accessible name** bullet under **Properties** in the ARIA section above and names the topics covered in this expanded section. Follow the lead-in with a bullet list covering how each element in the component receives its accessible name — text content (default), `aria-labelledby`, `aria-label` — and rules about duplication, disambiguation, and overwriting visible text.

**Lead-in template:**

```
This section expands the **Accessible name** bullet under **Properties** above: {topics covered — e.g., "text content, `aria-labelledby`, `aria-label`, avoiding duplicates, and disambiguating repeated labels"}.
```

**Source:** W3C ARIA APG pattern specification + magentaA11y.

**Composite components:** When multiple elements require accessible names, use an H4 heading per sub-component. The lead-in for composite components should reference the relevant bullets for each sub-component (e.g., "This section expands the **Accessible name** (and related) bullets for both the **{Outer sub-component}** and each **{Inner sub-component}** in the ARIA section above."). Under each H4, describe how that element receives its name and any rules specific to it. Atomic components use a single bullet list with no H4 headings.

#### Keyboard Interaction

**Purpose:** The full keyboard contract for the component.

**Format:** Markdown table with **Key** and **Behavior** columns, followed by prose describing focus management after activation (where applicable).

For non-interactive components that receive no keyboard input, write "None" as the section content.

**Source:** W3C ARIA APG pattern specification.

**Grounding:** Every key listed in the table must appear in the APG pattern's **Keyboard Interaction** section or in the APG example's keyboard table for this pattern. Do not add keys based on general UI convention or cross-component analogy (e.g., do not add Space to a link because it activates buttons). If a key the user asks about is not in the APG pattern, follow the **Output contract for unknowns** in **Content Rules → Grounding and fabrication rules**.

**Composite components:** When keyboard behavior varies by focus context, use an H4 heading per context (e.g., `#### Within the tablist`, `#### Between tablist and tabpanel`). Place a separate key/behavior table under each H4. When the component supports multiple activation modes (e.g., automatic vs. manual tab activation), describe both under the relevant H4 or in shared prose after the tables. Atomic components use a single table with no H4 headings.

#### Color and Contrast

**Purpose:** All color and contrast requirements for the component.

**Format:** Bullet list. Always include:
- Text contrast (4.5:1 for normal text, 3:1 for large text — WCAG 1.4.3)
- Non-text contrast (3:1 for graphical objects — WCAG 1.4.11)
- Focus indicator contrast (3:1 — WCAG 1.4.11)
- Color-only state indication (do not rely on color alone — WCAG 1.4.1)
- Disabled state is exempt from contrast requirements

#### Code Examples

**Purpose:** Point readers and agents to the canonical good and bad HTML examples for the component.

**In the rule file:** The `### Code Examples` subsection is a stub containing a single line that links to the examples file:

```
Canonical good and bad HTML code examples for the {Component} component live in a separate file: [`../examples/{Component}.md`](../examples/{Component}.md).
```

**In the examples file (`documentation/components/examples/{Component}.md`):**

The examples file uses this structure:

```
# {Component} — Code Examples

Canonical good and bad HTML code examples for the {Component} component. See [`../{Component}.md`](../{Component}.md) for the full rule file.

## Good Examples
## Bad Examples
```

Each Good Example has:
1. A bold title (e.g., **Semantic HTML button (recommended)**)
2. A prose description (1–3 sentences explaining the example and why it is correct)
3. A fenced code block (```html)

For interactive components, Good Examples must include enough markup and behavior to satisfy every applicable checklist item. Static markup-only examples are not valid Good Examples when the component requires JavaScript behavior for keyboard support, focus management, state synchronization, or modal/inert behavior.

For modal dialogs, a Good Example must demonstrate initial focus, focus containment, Escape close behavior, background inertness or equivalent outside-interaction prevention, and focus return on close unless the native element shown provides that behavior.

Each Bad Example has:
1. A bold title that names the antipattern (e.g., **Button without keyboard support**)
2. A prose description (1–3 sentences explaining what rule the example violates and why it is harmful)
3. A single fenced code block (```html) containing only the bad code

Bad Examples must not include corrected snippets, ✅ examples, or "fixed" code blocks beneath the bad snippet. Fix guidance belongs in the Accessibility section, Checklist, and Good Examples. If the fix cannot be inferred from those sections, add or update a Good Example instead of placing corrected code under Bad Examples.

**Example limits:**
- **Good Examples:** 2–5 maximum. Include the canonical (recommended) implementation first, then the most common alternative patterns. Omit edge-case variations (disabled state, disambiguation, custom-element fallbacks) unless they represent a pattern the user is likely to encounter in most instances of this component.
- **Bad Examples:** 2–5 maximum. Prioritize the most frequently violated antipatterns. For composite components, include a structural containment violation (e.g., `role="tab"` outside `role="tablist"`, `role="radio"` without `role="radiogroup"`) if the component defines required owned elements or required context roles in its Role subsection. If the component has more antipatterns worth documenting, list additional ones as single-sentence warnings (no code block) after the Bad Examples subsection.

Edge-case examples that are omitted from the file should still be covered by the Checklist — a checklist item does not require a corresponding code example.

**Source:** magentaA11y code examples + W3C ARIA APG example pages. See Content Rules for how to handle source material.

### Checklist (required)

**Purpose:** A summarized, actionable checklist derived from the Accessibility section. Each item must trace back to a rule or requirement documented earlier in the file. Do not introduce new requirements here.

**Format:** Four subsections with checkbox lists:

| Subsection | Scope |
|---|---|
| **Markup** | Semantic elements, roles, accessible names, structural constraints (e.g., nesting rules, `tabindex` values). |
| **States** | ARIA states (`aria-selected`, `aria-pressed`, `aria-disabled`, `aria-expanded`, etc.) and the requirement that programmatic state matches visual state. |
| **Keyboard** | Focus order, key bindings, focus management after activation. |
| **Visual** | Contrast ratios, focus indicator, state distinguishability beyond color, target size. |

Each item is a `- [ ]` checkbox line.

**WCAG traceability:** Each checklist item must end with a bracketed list of applicable WCAG 2.2 criterion numbers, referencing the corresponding sections in `documentation/ACCESSIBILITY_STANDARDS.md`. This enables auditors to trace findings from the component checklist to the normative criterion.

Example:
```
- [ ] Every link has an accessible name — from text content, `aria-labelledby`, or `aria-label`. [1.1.1, 2.4.4, 4.1.2]
- [ ] Focus outline is not removed without replacement. [2.4.7]
- [ ] Link text meets 4.5:1 contrast ratio against its background. [1.4.3]
```

**Avoiding duplication with the Accessibility section:** The Checklist restates requirements from the Accessibility section in a concise, verifiable format. If a requirement from Color and Contrast or another subsection appears verbatim in both places, keep the detailed explanation in the Accessibility section and write the Checklist item as a short assertion with the WCAG reference. Do not maintain identical prose in both locations.

### Design Pattern References (required)

**Purpose:** Links to the W3C ARIA APG pattern page and example pages used as sources.

**Format:** Bullet list of URLs. No descriptions — URLs only.

### WCAG 2.2 References (required)

**Purpose:** Links to the WCAG 2.2 Understanding Docs (Level A and AA) that apply to this component.

**Format:** Bullet list of URLs. No descriptions — URLs only.

### WAI-ARIA References (required)

**Purpose:** Link to the normative WAI-ARIA specification for roles, states, properties, and attribute processing used by the component.

**Format:** Bullet list of URLs. At minimum include:

- https://www.w3.org/TR/wai-aria/

Additional WAI-ARIA module URLs (e.g. graphics or digital publishing) may be listed when the component depends on them. No descriptions — URLs only.

### Fallback Source References (if applicable)

**Purpose:** List non-primary approved sources used to support claims when the primary component sources (APG pattern/examples and magentaA11y) do not cover the claim. This section is only present when fallback sources were used.

**Format:** Bullet list of reference labels and URLs. Use stable labels that can be cited inline in the rule file, for example:

```
- [WCAG Technique H43] https://www.w3.org/WAI/WCAG22/Techniques/html/H43
- [HTML td/th headers] https://html.spec.whatwg.org/multipage/tables.html#attr-tdth-headers
```

Any Accessibility, Checklist, or Code Examples line that is backed by a fallback source must include the matching reference label inline, e.g., `[WCAG Technique H43]`. Do not add a fallback source to this section unless at least one line cites it.

---

## External Sources

Each component documentation file synthesizes content from the following sources. Do not use the `.mdc` files in `mcp-rules/`.

### W3C ARIA APG (primary source for Accessibility section)

- **Pattern page:** `https://www.w3.org/WAI/ARIA/apg/patterns/{pattern-slug}/`
- **Examples page:** `https://www.w3.org/WAI/ARIA/apg/patterns/{pattern-slug}/examples/{example-slug}/`

Use for: ARIA Roles/States/Properties, Keyboard Interaction, Accessible Name computation, and APG code examples.

### Inclusive Components (supplementary source for Accessibility section)

- **Component page:** `https://inclusive-components.design/{component-slug}/`

Use for: Supplementary guidance on accessible implementation patterns, progressive enhancement, and common mistakes.

### magentaA11y (primary source for Code Examples)

- **Raw markdown:** `https://raw.githubusercontent.com/tmobile/magentaA11y/main/public/content/documentation/web/component/{filename}.md`
- **GitHub directory:** `https://github.com/tmobile/magentaA11y/tree/main/public/content/documentation/web/component`

Use for: Good/Bad code examples and supplementary accessibility guidance.

### WCAG 2.2 Understanding Docs (source for WCAG 2.2 References section)

- **Understanding page:** `https://www.w3.org/WAI/WCAG22/Understanding/{criterion-slug}.html`

Use for: Identifying which Level A and AA success criteria apply to the component.

### WAI-ARIA specification (source for WAI-ARIA References section)

- **Specification:** `https://www.w3.org/TR/wai-aria/`

Use for: Normative definitions of roles, states, properties, and relationships; cross-checking APG guidance against the specification.

### Best judgment

Best judgment informed by established design system conventions is permitted **only for low-risk, non-normative framing in the Overview section** (component description, when-to-use, when-not-to-use, comparisons, contained components). It must not introduce unsupported factual, behavioral, accessibility, or compliance claims.

All other sections — **Accessibility** (including every subsection), **Checklist**, **Design Pattern References**, **WCAG 2.2 References**, and **WAI-ARIA References** — must be derived from the external sources listed above. Best judgment, industry conventions, or "typical usage" are **not** acceptable sources outside Overview. See **Content Rules → Grounding and fabrication rules** for the enforcement contract.

---

## Component Source Mapping

The table below maps each ARIA APG pattern to its documentation filename, the APG pattern slug, and the corresponding magentaA11y source file. A dash (—) means no direct magentaA11y source exists; use APG examples and other approved sources rather than filling gaps with best judgment.

| # | ARIA APG Pattern | Filename | APG Slug | magentaA11y Source |
|---|---|---|---|---|
| 1 | Accordion | `Accordion.md` | `accordion` | `expander-accordion.md` |
| 2 | Alert | `Alert.md` | `alert` | `alert-notification.md` |
| 3 | Alert Dialog | `AlertDialog.md` | `alertdialog` | `modal-dialog.md` (partial) |
| 4 | Breadcrumb | `Breadcrumb.md` | `breadcrumb` | `breadcrumbs.md` |
| 5 | Button | `Button.md` | `button` | `button.md` |
| 6 | Carousel | `Carousel.md` | `carousel` | `carousel-slideshow.md` |
| 7 | Checkbox | `Checkbox.md` | `checkbox` | `checkbox.md` |
| 8 | Combobox | `Combobox.md` | `combobox` | `autocomplete.md` + `select-dropdown.md` |
| 9 | Dialog (Modal) | `DialogModal.md` | `dialog-modal` | `modal-dialog.md` |
| 10 | Disclosure | `Disclosure.md` | `disclosure` | `expander-accordion.md` (partial) |
| 11 | Feed | `Feed.md` | `feed` | — |
| 12 | Grid | `Grid.md` | `grid` | — |
| 13 | Landmarks | `Landmarks.md` | `landmarks` | — |
| 14 | Link | `Link.md` | `link` | `link.md` |
| 15 | Listbox | `Listbox.md` | `listbox` | `select-dropdown.md` |
| 16 | Menu and Menubar | `MenuAndMenubar.md` | `menubar` | — |
| 17 | Menu Button | `MenuButton.md` | `menu-button` | — |
| 18 | Meter | `Meter.md` | `meter` | `progress-indicator.md` (partial) |
| 19 | Radio Group | `RadioGroup.md` | `radio` | `radio-button.md` |
| 20 | Slider | `Slider.md` | `slider` | `range-slider.md` |
| 21 | Slider (Multi-Thumb) | `SliderMultithumb.md` | `slider-multithumb` | `range-slider.md` |
| 22 | Spinbutton | `Spinbutton.md` | `spinbutton` | `stepper-input.md` |
| 23 | Switch | `Switch.md` | `switch` | `toggle-switch.md` |
| 24 | Table | `Table.md` | `table` | `table.md` |
| 25 | Tabs | `Tabs.md` | `tabs` | `tabs.md` |
| 26 | Toolbar | `Toolbar.md` | `toolbar` | — |
| 27 | Tooltip | `Tooltip.md` | `tooltip` | `tooltip.md` |
| 28 | Tree View | `TreeView.md` | `treeview` | — |
| 29 | Treegrid | `Treegrid.md` | `treegrid` | — |
| 30 | Window Splitter | `WindowSplitter.md` | `windowsplitter` | — |

---

## Content Rules

### Code blocks

- **Preserve code blocks exactly as they appear in the source.** Do not alter HTML structure, attribute names, attribute values, tag names, or whitespace within fenced code blocks.
- Code blocks from magentaA11y and W3C APG examples are used verbatim.
- The prose descriptions surrounding code blocks (the bold title and explanatory sentences) may be rephrased.

### Prose and descriptions

- **Rephrase all prose from external sources** to avoid plagiarism and to improve clarity. Do not copy sentences verbatim from magentaA11y or W3C documentation.
- Maintain the original meaning and technical accuracy when rephrasing.
- Use clear, prescriptive language (e.g., "The element must have…" not "It is recommended that…").

### Section boundaries

- **No ARIA attributes, WCAG criteria, or screen reader references** in the Overview section. Use cross-references instead: "See the Accessibility section for [specific topic]."
- The **Accessibility section is the sole source of truth** for all accessibility-related content.
- The **Checklist** summarizes the Accessibility section — it must not introduce new requirements.

### Qualifying conditions

- When a rule has exceptions, always include them. Example: "Avoid vague labels like 'Submit' unless the surrounding context makes the purpose unambiguous."
- Do not write absolute rules when context matters. The agent evaluating the rule must be able to determine whether the condition is met.

### Primary and fallback sources

For every APG-mapped component, use the W3C ARIA APG pattern page as the primary source for the rule file and W3C ARIA APG example pages as the primary source for the examples file (`documentation/components/examples/{Component}.md`).

Use magentaA11y only where a mapped source exists, primarily for code examples and supplementary guidance. When a component has no magentaA11y source file, do not add replacement guidance from assumption. Use APG, WAI-ARIA, WCAG Understanding Docs, WCAG Techniques, and HTML specification sections as needed, following the source anchoring and fallback citation rules below.

If any line is backed by a fallback source rather than APG, WAI-ARIA, WCAG Understanding Docs, or magentaA11y, cite that fallback-backed line inline and list the label in **Fallback Source References** at the end of the file.

### Grounding and fabrication rules

Every factual claim in the Accessibility section, Checklist, and Reference sections must be **traceable to an external source** listed in **External Sources** above. The rules below define what "traceable" means and what the agent must not do.

#### Source anchoring (per statement)

Before writing any bullet, table row, or prose statement in **Core Rules**, **ARIA Roles, States, and Properties** (Role / Properties / States), **Accessible Name**, **Keyboard Interaction**, **Color and Contrast**, or **Checklist**, the agent must be able to name the exact source paragraph, section, or table row the statement is derived from. Acceptable sources:

- A specific section in the W3C ARIA APG pattern page or one of its example pages.
- A specific `role`, state, property, value, or relationship definition in the WAI-ARIA specification.
- A specific WCAG 2.2 Understanding Doc (e.g., Understanding 1.4.3).
- A specific WCAG Technique (e.g., an HTML technique such as H43).
- A specific HTML specification section for native HTML semantics or attributes.
- A specific section in the magentaA11y component file.

If a statement cannot be anchored to one of these, it must not be written. See **Output contract for unknowns** below for the required behavior in that case.

When a statement is anchored to a fallback source (WCAG Technique or HTML specification section), append the fallback source's reference label inline to the statement, e.g., `[WCAG Technique H43]`, and list the label and URL in **Fallback Source References** at the end of the file. Inline fallback citations are not required for primary component sources (APG pattern/examples, WAI-ARIA role/state/property definitions, WCAG Understanding Docs, or magentaA11y) because those are already covered by the required reference sections.

#### Source strength and wording

For new or substantially updated documentation, wording must match the strength of the source:

- Use **must** only when the claim is required by WCAG, WAI-ARIA, APG, HTML, WCAG Techniques, magentaA11y, or another approved source.
- Use **may** or **optional** when the source describes behavior as optional, conditional, or commonly used rather than required.
- Use **prefer**, **recommended**, **always**, and **never** only when a named source supports that strength or the user has explicitly approved it as repository policy.

If APG is silent about a technique, do not infer approval or disapproval from that silence. A technique may still be documented when another approved source supports it, such as a WCAG Technique or HTML specification section.

#### Forbidden fabrications

The agent must NOT:

- **Invent ARIA attributes or roles.** Every `aria-*` attribute and every `role` value mentioned must exist in the WAI-ARIA 1.2 specification (`https://www.w3.org/TR/wai-aria/`). An attribute like `aria-selectable` or a role like `button-group` is fabrication — do not write it.
- **Invent ARIA token values.** Every state/property value mentioned (e.g., `aria-checked="mixed"`, `aria-current="page"`) must be a token listed for that attribute in the WAI-ARIA specification. Tokens like `aria-checked="partial"` or `aria-current="yes"` are fabrication.
- **Invent WCAG criterion numbers.** Every bracketed reference in the Checklist must correspond to a real WCAG 2.2 Level A or AA success criterion and must appear as a section heading in `documentation/ACCESSIBILITY_STANDARDS.md`. Note that 4.1.1 Parsing is obsolete in WCAG 2.2 — do not cite it.
- **Invent keyboard behavior.** Every key/behavior pair in the Keyboard Interaction section must be present in the APG pattern's keyboard interaction section or in the APG example's keyboard table. Keys added from general UI convention (e.g., "Space activates a link" — it does not) are fabrication.
- **Invent "best practices."** Rules written without a source — even if they sound reasonable — are fabrication. If a rule cannot be cited to APG, WAI-ARIA, WCAG Understanding, or magentaA11y, it must not appear in the Accessibility section or Checklist.
- **Fill gaps with industry convention.** If a source does not cover a claim, do not guess based on what other component libraries do or what "seems standard."
- **Misattribute sources.** Do not cite a source that does not actually support the statement. Rephrasing is permitted; meaning changes (e.g., "recommended" → "required") are not.

#### Output contract for unknowns

If, while writing any Accessibility subsection or the Checklist, the agent encounters a claim it cannot source:

1. **Stop writing that subsection.** Do not fill the gap with best judgment or "reasonable defaults."
2. **Omit non-essential unsourced claims.** If the claim is not necessary to complete the rule file, remove it rather than asking the user to approve it.
3. **Ask only for meaningful gaps.** If omitting the claim would leave an unresolved implementation or documentation gap, collect it into an explicit unknowns list. For each unknown, state: (a) what the claim would cover, (b) what section it belongs to, (c) which sources were checked and what they did and did not say, and (d) the recommended resolution: omit, cite a new source, or approve as repository policy.
4. **Require explicit repository-policy approval.** Do not infer repository policy from silence, prior convention, or existing docs. The user must explicitly approve including an unsourced claim as repository policy before it is written.
5. **Present unresolved unknowns to the user before continuing.** The user decides whether to skip the item, cite a new source, approve repository policy, or relax the requirement.
6. **Do not present the draft** until every unknown is resolved.

The goal is to prevent unsourced assumptions from entering normative Accessibility or Checklist content. Best judgment is limited to low-risk Overview framing only (see **External Sources → Best judgment**).

#### Handling source conflicts

When two sources disagree about a rule (for example, magentaA11y recommends native `<button>` while APG permits a `role="button"` custom element):

1. **Defer to the normative source.** WAI-ARIA and APG override magentaA11y and Inclusive Components when they conflict.
2. **Note the disagreement inline** when it affects implementation choice. Example: "APG permits custom elements with `role=\"button\"`; magentaA11y recommends native `<button>` — prefer native unless the project has a specific reason to use a custom element."
3. **Do not silently pick one side.** Hiding the disagreement deprives the reader of the context they need to make a decision.

---

## Workflow

### Creating a new component documentation file

1. Identify the component in the source mapping table above.
2. Fetch the W3C ARIA APG pattern page and examples page.
3. Consult the WAI-ARIA specification (`https://www.w3.org/TR/wai-aria/`) for normative role, state, and property definitions relevant to the component.
4. Fetch the magentaA11y raw markdown (if available).
5. Create the rule file in `documentation/components/{Component}.md` following the heading hierarchy.
6. Create the sibling examples file in `documentation/components/examples/{Component}.md` with good and bad code examples (see Code Examples authoring rules above).
7. Populate each section of the rule file according to the authoring rules above.
8. **Verify the draft** (see Verification below).
9. Present the draft to the user for review. **Do not generate component code until the documentation file is confirmed.**

### Verification

After populating the rule file and examples file (steps 5–7) and before presenting to the user (step 9), verify each of the following. Verification failures block completion: fix the failure or report it as unresolved. Verification is **report-only** — do not silently rewrite content to pass a check; surface the failure so the user can decide.

1. **Source trace.** For every bullet in **Core Rules**, **Role / Properties / States**, **Accessible Name**, **Keyboard Interaction**, and **Color and Contrast**, the agent must be able to point to the exact source paragraph, section, or table row the rule is derived from (APG pattern/examples page, WAI-ARIA definition, WCAG Understanding Doc, WCAG Technique, HTML specification, or magentaA11y section). Any rule that fails this trace must be removed or flagged — not "shored up" with new prose. This enforces **Content Rules → Grounding and fabrication rules**.
2. **Source-strength wording check.** For new or substantially updated files, scan source-strength terms such as `must`, `should`, `recommended`, `prefer`, `always`, `never`, `optional`, and `may` outside Overview. Confirm each term matches the strength of the cited source or has explicit user approval as repository policy.
3. **ARIA vocabulary check.** For every `aria-*` attribute and every role name that appears in **Role / Properties / States** (or anywhere in the Accessibility section), confirm it exists in the WAI-ARIA 1.2 specification (`https://www.w3.org/TR/wai-aria/#role_definitions` for roles; `https://www.w3.org/TR/wai-aria/#state_prop_def` for states and properties). Attributes or roles not listed there are fabrication — remove them. For attributes with enumerated token values (e.g., `aria-checked`, `aria-current`, `aria-haspopup`), confirm the tokens used match those defined in the specification.
4. **WCAG criterion check.** For every bracketed reference in the Checklist (e.g., `[2.4.7]`), confirm: (a) the number corresponds to a real WCAG 2.2 Level A or AA success criterion, (b) the criterion is not obsolete in WCAG 2.2 (notably, 4.1.1 Parsing is obsolete and must not be cited), and (c) the criterion appears as a section heading in `documentation/ACCESSIBILITY_STANDARDS.md`.
5. **Keyboard grounding check.** For every key/behavior pair in the Keyboard Interaction tables, confirm it appears in the APG pattern's **Keyboard Interaction** section or in the APG example's keyboard table. Keys added from cross-component analogy (e.g., Space on a link) must be removed.
6. **Type classification check.** Confirm the **Type** value in Overview matches the taxonomy in `Guidelines.md` (Classify elements — Categories). A component declared as **Composite widget** must appear in the APG Composite widgets list; a **Standalone widget** must appear in the Standalone widgets list; and so on. Misclassification is a hard fail — do not proceed to user review with an inconsistent Type.
7. **Checklist–Accessibility alignment.** Every Checklist item must trace to a rule or requirement in the Accessibility section. Read the Checklist and confirm each item has a corresponding statement in Core Rules, ARIA Roles/States/Properties, Keyboard Interaction, Color and Contrast, or Accessible Name.
8. **WCAG traceability in Checklist format.** Every Checklist item must have a bracketed WCAG criterion reference (e.g., `[2.4.7]`) in the format defined in the Checklist authoring rule. Items without a reference must be corrected.
9. **Code example correctness.** Read the sibling examples file (`documentation/components/examples/{Component}.md`). For each Good Example: confirm it would pass every applicable Checklist item. For each Bad Example: confirm it violates the specific rule cited in its description and contains only the bad snippet, with no corrected snippet or ✅ example beneath it. If an example fails this check, fix the example or flag it.
10. **Example count.** Good Examples: 2–5. Bad Examples: 2–5. If the examples file exceeds these limits, identify which examples to cut or condense into single-sentence warnings.
11. **Missing-source flag.** If the component has no magentaA11y source, confirm the "Note: magentaA11y source not available" warning is present at the top of the Accessibility section and that examples are derived from APG examples or fallback sources cited inline.
12. **Fallback source references.** If any line cites a fallback source label (e.g., `[WCAG Technique H43]`), confirm the same label and URL appear in **Fallback Source References** at the end of the file. Confirm every fallback source listed is cited by at least one line.
13. **Section completeness.** All **(required)** sections from the heading hierarchy are present, including the **Opening roadmap sentence** under `## Accessibility` and the **Lead-in sentence** under `### Accessible Name`.
14. **Sub-component consistency.** For composite components, confirm that H4 headings in the Accessibility section match the sub-components listed in Contained Components, and that each sub-component's `### ARIA Roles, States, and Properties` subsection contains `##### Role`, `##### Properties`, and `##### States` in that order.
15. **Structural containment check.** For composite components, confirm: (a) each sub-component's `Role` subsection documents the required owned elements and/or required context role from the WAI-ARIA specification where they exist, and (b) the examples file includes a bad example demonstrating at least one structural containment violation if the component defines required owned elements or required context roles.
16. **Unknowns cleared.** Confirm the unknowns list (if any was produced per **Content Rules → Output contract for unknowns**) has been fully resolved with the user. A non-empty unknowns list is a hard fail — do not present the draft.

### Updating a rule file after an audit

When an audit (using `ACCESSIBILITY_STANDARDS.md` and the component rule file together) reveals a gap — a real finding that the rule file's Checklist did not cover, or a Checklist item that led to a false positive — update the rule file:

1. **Missing coverage.** If a valid audit finding maps to a WCAG criterion that the Checklist does not reference, add a Checklist item for it with the appropriate WCAG traceability reference.
2. **False positive.** If a Checklist item produced a false positive because it was too broad or lacked a qualifying condition, narrow the item or add the condition (see Qualifying conditions in Content Rules).
3. **Re-verify.** After any update, repeat the Verification steps above for the changed items.
