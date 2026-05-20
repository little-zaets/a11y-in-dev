# Accessibility standards (WCAG 2.2 Level A and AA)

This document summarizes **WCAG 2.2** success criteria at **Level A** and **Level AA** only. It is an **informative** engineering guide for mapping criteria to common UI patterns. **Normative requirements** are defined by the W3C standards linked below; where this document disagrees with WCAG, WCAG controls.

## Official sources

- [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/)
- [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/)
- [WAI-ARIA Authoring Practices Guide (APG) — Patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria/)

> **Note:** Success criterion **4.1.1 Parsing** existed in WCAG 2.0/2.1 but was **removed** in WCAG 2.2. It is intentionally omitted here.

## Audit rules

When auditing code against this document:

1. **Determine component purpose first.** Before matching any criterion, identify the component's semantic role, its user-facing purpose, and its interaction model from the code itself (element types, props, event handlers, rendered output, naming, and usage context). Criteria apply only when the component's actual purpose falls within the criterion's scope — not because the component superficially resembles a pattern. For example: a list of external social links is not site navigation; a `<span>` styled as a badge is not a button; a decorative icon next to a labeled control is not "non-text content that needs a text alternative."
2. **Every finding must cite a specific criterion section** from this document (e.g., "2.4.7 Focus Visible (Level AA)"). Findings that cannot be traced to a section in this document are not valid audit findings.
3. **Verify the criterion applies to this component.** After identifying the criterion, confirm that the component's purpose (from step 1) falls within the criterion's stated scope. If the criterion targets a different component type, interaction model, or context, the finding is invalid.
4. **Do not infer requirements** from general accessibility knowledge, best practices, or external sources that are not referenced here. If a behavior is not covered by a criterion in this document, it is out of scope for the audit.
5. **Classify findings strictly:**
   - **Fail** — the code violates a stated requirement and the criterion applies to this component's purpose.
   - **Warning** — the code may violate a stated requirement depending on context that cannot be fully determined from the code alone (state the specific assumption).
   - **Pass** — the code satisfies the stated requirement.
6. **Do not report** recommendations, enhancements, or best practices alongside compliance findings. If non-compliance observations are requested separately, label them explicitly as **"Out of scope — not a WCAG 2.2 A/AA requirement."**
7. **Evaluate every applicable element.** For each criterion, identify all elements in the component that the criterion could apply to. Evaluate the audit checklist (or Core requirements, when no checklist exists) against each element individually. Do not stop after checking a representative sample — a criterion that passes for one element may fail for another in the same component.

## How to read each criterion section

- **Core requirements** — concise reminders aligned to the Understanding documents.
- **Audit checklist** — discrete, testable checks that decompose Core requirements into individual pass/fail assertions. Present for frequently audited criteria. When a checklist exists, evaluate every item against every applicable element in the component.
- **Per-component requirements** — present only when a component has obligations **beyond** what the Core requirements already state. When omitted, the Core requirements apply uniformly to all applicable components.
- **Document structure** — page-level semantics (headings, landmarks, language, static content) when the criterion imposes structural obligations.
- **Examples** — good/bad HTML pairs for frequently violated criteria.

## Visual, text, and layout requirements (Level A and AA cluster)

Visual presentation obligations appear primarily in **Guideline 1.4 Distinguishable**. This table is a reading aid; per-criterion sections contain the authoritative detail.

| Topic | Criteria |
| --- | --- |
| Color is not the only cue | [1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) (A) |
| Audio control | [1.4.2 Audio Control](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html) (A) |
| Text contrast | [1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) (AA) — 4.5:1 normal, 3:1 large |
| Zoom to 200% | [1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) (AA) |
| Real text over bitmaps | [1.4.5 Images of Text](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html) (AA) |
| Narrow-view reflow | [1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) (AA) — 320 CSS px |
| Non-text contrast | [1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) (AA) — 3:1 |
| Text spacing overrides | [1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) (AA) |
| Hover/focus layers | [1.4.13 Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) (AA) |

## Table of contents

- **Principle Perceivable**
  - [1.1.1 Non-text Content (A)](#111-non-text-content-level-a)
  - [1.2.1 Audio-only and Video-only (Prerecorded) (A)](#121-audio-only-and-video-only-prerecorded-level-a)
  - [1.2.2 Captions (Prerecorded) (A)](#122-captions-prerecorded-level-a)
  - [1.2.3 Audio Description or Media Alternative (Prerecorded) (A)](#123-audio-description-or-media-alternative-prerecorded-level-a)
  - [1.2.4 Captions (Live) (AA)](#124-captions-live-level-aa)
  - [1.2.5 Audio Description (Prerecorded) (AA)](#125-audio-description-prerecorded-level-aa)
  - [1.3.1 Info and Relationships (A)](#131-info-and-relationships-level-a)
  - [1.3.2 Meaningful Sequence (A)](#132-meaningful-sequence-level-a)
  - [1.3.3 Sensory Characteristics (A)](#133-sensory-characteristics-level-a)
  - [1.3.4 Orientation (A)](#134-orientation-level-a)
  - [1.3.5 Identify Input Purpose (A)](#135-identify-input-purpose-level-a)
  - [1.4.1 Use of Color (A)](#141-use-of-color-level-a)
  - [1.4.2 Audio Control (A)](#142-audio-control-level-a)
  - [1.4.3 Contrast (Minimum) (AA)](#143-contrast-minimum-level-aa)
  - [1.4.4 Resize Text (AA)](#144-resize-text-level-aa)
  - [1.4.5 Images of Text (AA)](#145-images-of-text-level-aa)
  - [1.4.10 Reflow (AA)](#1410-reflow-level-aa)
  - [1.4.11 Non-text Contrast (AA)](#1411-non-text-contrast-level-aa)
  - [1.4.12 Text Spacing (AA)](#1412-text-spacing-level-aa)
  - [1.4.13 Content on Hover or Focus (AA)](#1413-content-on-hover-or-focus-level-aa)
- **Principle Operable**
  - [2.1.1 Keyboard (A)](#211-keyboard-level-a)
  - [2.1.2 No Keyboard Trap (A)](#212-no-keyboard-trap-level-a)
  - [2.1.4 Character Key Shortcuts (A)](#214-character-key-shortcuts-level-a)
  - [2.2.1 Timing Adjustable (A)](#221-timing-adjustable-level-a)
  - [2.2.2 Pause, Stop, Hide (A)](#222-pause-stop-hide-level-a)
  - [2.3.1 Three Flashes or Below Threshold (A)](#231-three-flashes-or-below-threshold-level-a)
  - [2.4.1 Bypass Blocks (A)](#241-bypass-blocks-level-a)
  - [2.4.2 Page Titled (A)](#242-page-titled-level-a)
  - [2.4.3 Focus Order (A)](#243-focus-order-level-a)
  - [2.4.4 Link Purpose (In Context) (A)](#244-link-purpose-in-context-level-a)
  - [2.4.5 Multiple Ways (AA)](#245-multiple-ways-level-aa)
  - [2.4.6 Headings and Labels (AA)](#246-headings-and-labels-level-aa)
  - [2.4.7 Focus Visible (AA)](#247-focus-visible-level-aa)
  - [2.4.11 Focus Not Obscured (Minimum) (AA)](#2411-focus-not-obscured-minimum-level-aa)
  - [2.5.1 Pointer Gestures (A)](#251-pointer-gestures-level-a)
  - [2.5.2 Pointer Cancellation (A)](#252-pointer-cancellation-level-a)
  - [2.5.3 Label in Name (A)](#253-label-in-name-level-a)
  - [2.5.4 Motion Actuation (A)](#254-motion-actuation-level-a)
  - [2.5.7 Dragging Movements (AA)](#257-dragging-movements-level-aa)
  - [2.5.8 Target Size (Minimum) (AA)](#258-target-size-minimum-level-aa)
- **Principle Understandable**
  - [3.1.1 Language of Page (A)](#311-language-of-page-level-a)
  - [3.1.2 Language of Parts (AA)](#312-language-of-parts-level-aa)
  - [3.2.1 On Focus (A)](#321-on-focus-level-a)
  - [3.2.2 On Input (A)](#322-on-input-level-a)
  - [3.2.3 Consistent Navigation (AA)](#323-consistent-navigation-level-aa)
  - [3.2.4 Consistent Identification (AA)](#324-consistent-identification-level-aa)
  - [3.2.6 Consistent Help (A)](#326-consistent-help-level-a)
  - [3.3.1 Error Identification (A)](#331-error-identification-level-a)
  - [3.3.2 Labels or Instructions (A)](#332-labels-or-instructions-level-a)
  - [3.3.3 Error Suggestion (AA)](#333-error-suggestion-level-aa)
  - [3.3.4 Error Prevention (Legal, Financial, Data) (AA)](#334-error-prevention-legal-financial-data-level-aa)
  - [3.3.7 Redundant Entry (A)](#337-redundant-entry-level-a)
  - [3.3.8 Accessible Authentication (Minimum) (AA)](#338-accessible-authentication-minimum-level-aa)
- **Principle Robust**
  - [4.1.2 Name, Role, Value (A)](#412-name-role-value-level-a)
  - [4.1.3 Status Messages (AA)](#413-status-messages-level-aa)

---

## 1.1.1 Non-text Content (Level A)

**Understanding:** [1.1.1 Non-text Content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html)

### Core requirements

- Provide a text alternative that serves the equivalent purpose for every piece of non-text content.
- Mark purely decorative non-text content so assistive technologies ignore it.

### Audit checklist

1. List every non-text element in the component (images, SVGs, icons, canvas, video/audio).
2. For each non-text element: is it meaningful or decorative?
3. For each meaningful non-text element: does it have a text alternative that conveys equivalent purpose (`alt`, `aria-label`, `aria-labelledby`, visually-hidden text)?
4. For each meaningful non-text element inside a link or button: does the text alternative describe the **action or destination**, not just the image content?
5. For each decorative non-text element: is it hidden from AT (`alt=""`, `aria-hidden="true"`, `role="presentation"`)?
6. For each `<svg>` rendered by a component library (e.g., FontAwesome): verify that `aria-hidden="true"` is applied on the rendered output, not just assumed.

### Per-component requirements

#### Button (icon-only)

- Provide an accessible name describing the action, not the icon shape.

```html
<!-- Bad -->
<button><svg aria-hidden="true"><!-- × icon --></svg></button>

<!-- Good -->
<button aria-label="Close dialog">
  <svg aria-hidden="true" focusable="false"><!-- × icon --></svg>
</button>
```

#### Link (image-only)

- The text alternative must describe the link purpose, not just the image.

```html
<!-- Bad -->
<a href="/"><img src="logo.svg" alt="logo"></a>

<!-- Good -->
<a href="/"><img src="logo.svg" alt="Homepage"></a>
```

#### Form controls with icons

- Controls using icons instead of visible labels need programmatic names (`aria-label`, associated `<label>`, or visually-hidden text).

#### Decorative images

```html
<!-- Decorative: empty alt + presentational role -->
<img src="divider.svg" alt="" role="presentation">
```

---

## 1.2.1 Audio-only and Video-only (Prerecorded) (Level A)

**Understanding:** [1.2.1 Audio-only and Video-only (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html)

### Core requirements

- Provide a text transcript (audio-only) or text/audio alternative (video-only) for prerecorded time-based media.

---

## 1.2.2 Captions (Prerecorded) (Level A)

**Understanding:** [1.2.2 Captions (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html)

### Core requirements

- Provide synchronized captions for prerecorded audio in synchronized media, except when the media is clearly labeled as a text alternative.

---

## 1.2.3 Audio Description or Media Alternative (Prerecorded) (Level A)

**Understanding:** [1.2.3 Audio Description or Media Alternative (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-or-media-alternative-prerecorded.html)

### Core requirements

- Provide audio description or a full text alternative for prerecorded synchronized media.

---

## 1.2.4 Captions (Live) (Level AA)

**Understanding:** [1.2.4 Captions (Live)](https://www.w3.org/WAI/WCAG22/Understanding/captions-live.html)

### Core requirements

- Provide synchronized captions for live audio in synchronized media.

---

## 1.2.5 Audio Description (Prerecorded) (Level AA)

**Understanding:** [1.2.5 Audio Description (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-prerecorded.html)

### Core requirements

- Provide audio description for prerecorded video content in synchronized media.

---

## 1.3.1 Info and Relationships (Level A)

**Understanding:** [1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)

### Core requirements

- Programmatically expose information, structure, and relationships conveyed through presentation.
- Prefer native HTML semantics; supplement with ARIA only when no native element applies.

### Audit checklist

1. List every structural relationship conveyed visually (headings, groups, lists, tables, labeled regions).
2. For each: is the relationship exposed programmatically (semantic element, ARIA role, `<fieldset>`/`<legend>`, `<label>`, `<th>` scope)?
3. For each form control: is there an associated `<label>` (via `for`/`id`) or `aria-label`/`aria-labelledby`?
4. For each group of related controls (radios, checkboxes): are they wrapped in `<fieldset>`/`<legend>` or `role="group"` with an accessible name?
5. For composite widgets (tabs, menus, listboxes, comboboxes): are container/owned-element relationships exposed per the APG pattern?
6. For dialogs: is `role="dialog"` or `role="alertdialog"` present with `aria-labelledby` pointing to a visible heading?
7. For the page: are landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`) used where they match the component's purpose (see audit rule 1 — verify the component's purpose warrants the landmark)?

### Per-component requirements

#### Form, Fieldset, Radio group, Checkbox group

- Group related controls with `<fieldset>`/`<legend>` or `role="group"` with an accessible name.

```html
<!-- Bad: ungrouped radios -->
<label><input type="radio" name="size"> Small</label>
<label><input type="radio" name="size"> Large</label>

<!-- Good -->
<fieldset>
  <legend>Size</legend>
  <label><input type="radio" name="size"> Small</label>
  <label><input type="radio" name="size"> Large</label>
</fieldset>
```

#### Table / Data grid

- Expose header associations with `<th scope="col|row">` or ARIA grid roles.

#### Tabs, Menu, Listbox, Combobox

- Expose container/owned-element relationships per the relevant [APG pattern](https://www.w3.org/WAI/ARIA/apg/patterns/).

#### Dialog, Alert dialog

- Use `role="dialog"` or `role="alertdialog"` with `aria-labelledby` pointing to a visible heading.

### Document structure

- Use semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`) and heading levels that reflect the page outline.

```html
<!-- Bad -->
<div class="heading">Page Title</div>
<div class="nav">...</div>

<!-- Good -->
<h1>Page Title</h1>
<nav aria-label="Primary">...</nav>
```

---

## 1.3.2 Meaningful Sequence (Level A)

**Understanding:** [1.3.2 Meaningful Sequence](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html)

### Core requirements

- When content order affects meaning, preserve a correct reading sequence in the DOM.
- Avoid CSS reordering (`order`, `flex-direction: row-reverse`, `grid` placement) or `tabindex` values that break the logical reading order.

### Document structure

- Heading hierarchy reflects document outline without skipped levels; lists use proper list markup.

---

## 1.3.3 Sensory Characteristics (Level A)

**Understanding:** [1.3.3 Sensory Characteristics](https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html)

### Core requirements

- Do not require perception of shape, color, size, visual location, orientation, or sound alone to understand content or instructions.

### Examples

```html
<!-- Bad: relies on position -->
<p>Click the button on the right to continue.</p>

<!-- Good: names the control -->
<p>Click "Continue" to proceed.</p>
```

---

## 1.3.4 Orientation (Level A)

**Understanding:** [1.3.4 Orientation](https://www.w3.org/WAI/WCAG22/Understanding/orientation.html)

### Core requirements

- Do not lock view or operation to a single display orientation unless a specific orientation is essential (e.g., a piano app).

---

## 1.3.5 Identify Input Purpose (Level A)

**Understanding:** [1.3.5 Identify Input Purpose](https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html)

### Core requirements

- Identify the purpose of user-information inputs using `autocomplete` values from the [WCAG input purposes list](https://www.w3.org/TR/WCAG22/#input-purposes).

### Examples

```html
<label for="email">Email</label>
<input type="email" id="email" name="email" autocomplete="email">

<label for="tel">Phone</label>
<input type="tel" id="tel" name="tel" autocomplete="tel">
```

---

## 1.4.1 Use of Color (Level A)

**Understanding:** [1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)

### Core requirements

- Do not rely on color alone to convey information, distinguish elements, indicate actions, or prompt responses.
- Applies to: links (add underline or icon), errors (add text and/or icon), required fields (add "(required)" text), selection states (expose in ARIA attributes), charts (use patterns or labels alongside color).

### Audit checklist

1. List every instance where color conveys information (error states, active/selected states, required fields, status indicators, links within body text).
2. For each: is there a non-color cue also present (icon, underline, text label, pattern, border style, shape, or explicit text)?
3. For links distinguished from surrounding text only by color: do they also have an underline or non-color indicator, or a 3:1 contrast ratio against surrounding text plus a non-color indicator on hover/focus?

### Per-component requirements

#### Link

- Links within body text need a non-color distinguisher (underline, icon, or 3:1 contrast with surrounding text plus a non-color hover/focus indicator).

```html
<!-- Bad: color only -->
<a href="/terms" style="color: blue; text-decoration: none;">Terms</a>

<!-- Good: underline persisted -->
<a href="/terms">Terms</a>
```

#### Form errors

- Errors must not rely on red color alone; include an icon with a text alternative and descriptive text.

```html
<!-- Bad -->
<input style="border-color: red;">

<!-- Good -->
<input aria-invalid="true" aria-describedby="email-err">
<p id="email-err">
  <svg aria-hidden="true"><!-- error icon --></svg>
  Enter a valid email address.
</p>
```

---

## 1.4.2 Audio Control (Level A)

**Understanding:** [1.4.2 Audio Control](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html)

### Core requirements

- If audio plays automatically for more than three seconds, provide a mechanism to pause, stop, or control volume independently of system volume.

---

## 1.4.3 Contrast (Minimum) (Level AA)

**Understanding:** [1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

### Core requirements

- **Normal text** (below 18pt / 24px, or below 14pt / 18.5px bold): **4.5:1** minimum contrast ratio.
- **Large text** (at least 18pt / 24px, or at least 14pt / 18.5px bold): **3:1** minimum contrast ratio.
- Exceptions: logotypes, incidental text (disabled controls, decorative).
- Text inside UI components (button labels, input values) must meet **text** contrast requirements, not the 3:1 UI-component boundary requirement from 1.4.11.

### Audit checklist

1. List every text element in the component (labels, headings, body text, link text, placeholder text, button labels, error messages).
2. For each: determine the text color and background color from the applied CSS (including inherited styles).
3. For each: classify as normal text or large text (≥18pt/24px, or ≥14pt/18.5px bold).
4. For each normal-text element: does the contrast ratio meet 4.5:1?
5. For each large-text element: does the contrast ratio meet 3:1?
6. For text over gradients or images: does the minimum contrast (worst-case overlap) meet the applicable ratio?
7. Are any failing elements exempt (logotype, disabled control, purely decorative)?

### Examples

```
#000000 on #FFFFFF → 21:1   ✓ (all text)
#595959 on #FFFFFF →  7:1   ✓ (all text)
#767676 on #FFFFFF →  4.5:1 ✓ (normal text minimum)
#949494 on #FFFFFF →  2.6:1 ✗ (fails all text)
```

```css
/* Bad: placeholder as only label and low contrast */
input::placeholder { color: #aaa; }

/* Good: use a visible <label> and ensure placeholder meets 4.5:1 if visible */
input::placeholder { color: #767676; }
```

---

## 1.4.4 Resize Text (Level AA)

**Understanding:** [1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)

### Core requirements

- Text can be resized up to 200% via browser zoom without loss of content or functionality.
- Use relative units (`rem`, `em`, `%`) for font sizes and container widths; test at 200%.

---

## 1.4.5 Images of Text (Level AA)

**Understanding:** [1.4.5 Images of Text](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html)

### Core requirements

- Use real (styled) text rather than images of text, except where the particular presentation is essential (e.g., a logotype).

---

## 1.4.10 Reflow (Level AA)

**Understanding:** [1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)

### Core requirements

- At 320 CSS pixels width (for vertical scrolling content), no horizontal scrolling is required to read primary content.
- Exceptions: data tables, toolbars, maps, and similar content where 2D layout is essential.

### Per-component requirements

#### Dialog, Tooltip

- Size to viewport at narrow widths rather than using fixed-pixel widths that cause overflow.

#### Navigation, Form layouts

- Use responsive grids; avoid fixed-width shells that break reflow at 320px.

---

## 1.4.11 Non-text Contrast (Level AA)

**Understanding:** [1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)

### Core requirements

- UI component boundaries (borders, outlines), state indicators, and meaningful graphics meet **3:1** contrast against adjacent colors.
- Disabled components are exempt.
- This criterion covers the visual **boundary** of controls (input borders, button outlines, focus rings, checkmark shapes, switch tracks, slider thumbs, icons). Text inside those controls is governed by 1.4.3.

### Audit checklist

1. List every UI-component visual boundary in the component (input borders, button outlines, checkbox/radio borders, switch tracks, slider thumbs).
2. List every state indicator (focus rings, selection marks, checked indicators, toggle state).
3. List every meaningful graphical element (icons conveying information, chart elements, required-field indicators).
4. For each item in 1–3: determine its color and the adjacent background color from the applied CSS.
5. For each: does the contrast ratio meet 3:1?
6. For focus indicators specifically: does the focus indicator color meet 3:1 against **both** the adjacent background and the unfocused state of the component?
7. Are any failing elements exempt (disabled controls)?

### Examples

```css
/* Bad: low-contrast input border */
input { border: 1px solid #ccc; }            /* #ccc on #fff → 1.6:1 ✗ */

/* Good */
input { border: 1px solid #767676; }         /* #767676 on #fff → 4.5:1 ✓ */

/* Focus ring */
button:focus-visible {
  outline: 2px solid #0066cc;                /* #0066cc on #fff → 5.3:1 ✓ */
  outline-offset: 2px;
}
```

---

## 1.4.12 Text Spacing (Level AA)

**Understanding:** [1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html)

### Core requirements

- No loss of content or functionality when a user overrides text spacing to at least: line height 1.5×, paragraph spacing 2× font size, letter spacing 0.12× font size, word spacing 0.16× font size.
- Avoid fixed-height containers that clip text when spacing increases; test with the [text spacing bookmarklet](https://www.html5accessibility.com/tests/tsbookmarklet.html).

---

## 1.4.13 Content on Hover or Focus (Level AA)

**Understanding:** [1.4.13 Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)

### Core requirements

- Additional content triggered by hover or focus must be:
  1. **Dismissible** — the user can dismiss it (typically `Escape`) without moving pointer or focus.
  2. **Hoverable** — the pointer can move over the new content without it disappearing.
  3. **Persistent** — the content stays visible until dismissed, the trigger is removed, or the information is no longer relevant.

### Audit checklist

1. List every instance where additional content appears on hover or focus (tooltips, popover menus, disclosure panels triggered on focus, custom title replacements).
2. For each: can the user dismiss the additional content without moving pointer or focus (e.g., pressing `Escape`)?
3. For each: can the user move the pointer over the additional content without it disappearing?
4. For each: does the content remain visible until the user dismisses it, moves focus/pointer away from the trigger, or the information becomes irrelevant?
5. If no hover/focus-triggered content exists in the component, this criterion does not apply.

### Per-component requirements

#### Tooltip

- Must meet all three conditions above; `title` attributes typically fail the hoverable condition.

#### Combobox, Menu, Disclosure

- Dropdown panels triggered on focus/hover must follow the same dismissible/hoverable/persistent model.

---

## 2.1.1 Keyboard (Level A)

**Understanding:** [2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

### Core requirements

- All functionality is operable from a keyboard without requiring specific timings for individual keystrokes.
- Use native interactive elements (`<button>`, `<a href>`, `<input>`, `<select>`) which provide keyboard support automatically.
- Custom widgets must implement the keyboard model from the relevant [APG pattern](https://www.w3.org/WAI/ARIA/apg/patterns/).

### Audit checklist

1. List every interactive element in the component (links, buttons, inputs, selects, custom controls).
2. For each native interactive element (`<a href>`, `<button>`, `<input>`, `<select>`): confirm it inherits built-in keyboard support (no further check needed unless event handlers override defaults).
3. For each non-native interactive element (divs/spans with click handlers, custom widgets): does it have `tabindex="0"` (or managed focus)?
4. For each non-native interactive element: does it handle keyboard activation (`Enter`, `Space` for buttons; `Enter` for links)?
5. For custom composite widgets (tabs, menus, listboxes, comboboxes): does the keyboard interaction match the relevant APG pattern (arrow keys, `Home`/`End`, `Escape`)?
6. Does any interactive functionality depend exclusively on pointer events (`mouseover`, `mousedown`, drag) without a keyboard equivalent?

### Per-component requirements

#### Custom button (non-`<button>` element)

```html
<!-- Bad: div with only click handler -->
<div class="btn" onclick="save()">Save</div>

<!-- Good: native button -->
<button type="button" onclick="save()">Save</button>

<!-- Acceptable if native element is impossible -->
<div role="button" tabindex="0"
     onclick="save()"
     onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();save();}">
  Save
</div>
```

#### Dialog

- Move focus into the dialog on open; trap `Tab`/`Shift+Tab` within it; restore focus on close.

#### Tabs

- Arrow keys navigate between tabs; `Tab` moves into the tab panel; `Home`/`End` jump to first/last tab.

#### Combobox

- Arrow keys navigate the listbox popup; `Enter` selects; `Escape` closes.

---

## 2.1.2 No Keyboard Trap (Level A)

**Understanding:** [2.1.2 No Keyboard Trap](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html)

### Core requirements

- If keyboard focus can be moved into a component, focus can be moved out using standard keys (`Tab`, `Shift+Tab`, `Escape`, or documented alternatives).

### Audit checklist

1. List every focusable element and focus-managing pattern in the component (tab stops, focus traps, programmatic focus moves).
2. For each focusable element: can the user `Tab`/`Shift+Tab` away from it to reach the next/previous focusable element?
3. For intentional focus traps (modal dialogs): does `Escape` close the trap and return focus to the trigger?
4. Are there any JavaScript focus handlers (`focus`, `blur`, `keydown`) that prevent or redirect focus movement away from the component?

### Per-component requirements

#### Dialog, Menu, Combobox

- Focus traps are acceptable inside modal dialogs **only** while the modal is open; `Escape` must close the modal and return focus to the trigger.

---

## 2.1.4 Character Key Shortcuts (Level A)

**Understanding:** [2.1.4 Character Key Shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html)

### Core requirements

- If a single-character shortcut exists and activates without modifier keys, at least one of the following must be true: the shortcut can be turned off, remapped, or is only active when the relevant component has focus.

---

## 2.2.1 Timing Adjustable (Level A)

**Understanding:** [2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)

### Core requirements

- For author-set time limits, allow the user to turn off, adjust, or extend the limit (at least 10× with simple action), unless the time limit is real-time, essential, or longer than 20 hours.

---

## 2.2.2 Pause, Stop, Hide (Level A)

**Understanding:** [2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)

### Core requirements

- For moving, blinking, scrolling, or auto-updating content that starts automatically and lasts more than five seconds, provide a mechanism to pause, stop, or hide it.

### Per-component requirements

#### Carousel

- Provide pause/stop controls; respect `prefers-reduced-motion` for transition animations.

---

## 2.3.1 Three Flashes or Below Threshold (Level A)

**Understanding:** [2.3.1 Three Flashes or Below Threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)

### Core requirements

- No content flashes more than three times per second, or flashes stay below the general flash and red flash thresholds.
- Respect `prefers-reduced-motion` for decorative animations.

---

## 2.4.1 Bypass Blocks (Level A)

**Understanding:** [2.4.1 Bypass Blocks](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html)

### Core requirements

- Provide a mechanism to bypass blocks of content repeated on multiple pages.

### Document structure

- Use a skip link as the first focusable element, targeting `<main>` or the primary content region. Landmarks (`<nav>`, `<main>`, `<aside>`) also satisfy this criterion.

```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header>...</header>
  <nav>...</nav>
  <main id="main-content">...</main>
</body>
```

---

## 2.4.2 Page Titled (Level A)

**Understanding:** [2.4.2 Page Titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html)

### Core requirements

- Each page has a descriptive `<title>` that identifies the page within the site.

### Document structure

- Title should align with the primary `<h1>` and distinguish this page from others in the site. In SPAs, update `document.title` on route changes.

---

## 2.4.3 Focus Order (Level A)

**Understanding:** [2.4.3 Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)

### Core requirements

- Focusable elements receive focus in an order that preserves meaning and operability.
- Do not use positive `tabindex` values (`tabindex="2"`, `tabindex="5"`). Use `tabindex="0"` to add to natural order or `tabindex="-1"` for programmatic focus only.

### Audit checklist

1. List every focusable element in the component and note its DOM order.
2. Does the DOM order of focusable elements match the visual/logical reading order?
3. Are there any positive `tabindex` values (`tabindex="1"`, `tabindex="2"`, etc.)?
4. For components that manage focus programmatically (dialogs, tabs, menus): is focus moved to a logical destination on open, and returned to the trigger on close?

### Per-component requirements

#### Dialog, Tabs, Toolbar, Menu

- Manage focus on open/close so the user's position in the page makes sense (e.g., return focus to the trigger when a dialog closes).

```html
<!-- Bad -->
<button tabindex="3">Submit</button>
<input tabindex="1">
<input tabindex="2">

<!-- Good: source order = focus order -->
<input>
<input>
<button>Submit</button>
```

---

## 2.4.4 Link Purpose (In Context) (Level A)

**Understanding:** [2.4.4 Link Purpose (In Context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)

### Core requirements

- Each link's purpose is clear from the link text alone, or from the link text combined with programmatically determined context (enclosing sentence, list item, table cell, or heading).

### Audit checklist

1. List every `<a>` element (and elements with `role="link"`) in the component.
2. For each link: what is the accessible name (visible text, `aria-label`, `aria-labelledby`, `alt` text of contained image, or visually-hidden text)?
3. For each link: is the purpose clear from the accessible name alone?
4. If not clear from the name alone: is the purpose clear when combined with the programmatically determined context (enclosing `<li>`, `<td>`, `<p>`, or associated heading)?
5. For icon-only links: does the link have an accessible name at all (via `aria-label`, visually-hidden text, or `alt` on an image)?
6. For multiple links with the same accessible name: do they all point to the same destination, or can they be disambiguated by programmatic context?

### Examples

```html
<!-- Bad: ambiguous, repeated text -->
<a href="/article/1">Read more</a>
<a href="/article/2">Read more</a>

<!-- Good: descriptive text -->
<a href="/article/1">Read more about WCAG 2.2 changes</a>

<!-- Good: sr-only context -->
<a href="/article/2">
  Read more<span class="sr-only"> about color contrast requirements</span>
</a>

<!-- Good: link wraps the heading -->
<h3><a href="/article/1">WCAG 2.2 changes</a></h3>
```

---

## 2.4.5 Multiple Ways (Level AA)

**Understanding:** [2.4.5 Multiple Ways](https://www.w3.org/WAI/WCAG22/Understanding/multiple-ways.html)

### Core requirements

- Provide more than one way to locate a page within a set of pages (e.g., navigation menu + search, or navigation + site map), except when the page is a step in a process.

---

## 2.4.6 Headings and Labels (Level AA)

**Understanding:** [2.4.6 Headings and Labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html)

### Core requirements

- Headings and labels describe the topic or purpose of the content they introduce.

### Per-component requirements

#### Form controls

- Visible labels describe the input purpose; group legends describe the group.

#### Dialog

- Dialog title (`aria-labelledby` or `aria-label`) identifies the task.

---

## 2.4.7 Focus Visible (Level AA)

**Understanding:** [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)

### Core requirements

- Keyboard focus indicators are visible on all interactive elements.
- Never remove `outline` without providing an equivalent custom indicator that meets 1.4.11 non-text contrast (3:1).

### Audit checklist

1. List every interactive element in the component (links, buttons, inputs, custom controls).
2. Check global and component CSS for `outline: none`, `outline: 0`, or `outline-width: 0` on `:focus`, `*`, or element selectors.
3. If `outline` is removed: is there a replacement visible indicator on `:focus` or `:focus-visible` (border change, box-shadow, underline, background change, or other visual treatment)?
4. For each interactive element: when it receives keyboard focus, is the focus indicator visually distinguishable from the unfocused state?
5. Does the focus indicator meet 3:1 contrast against adjacent colors (cross-reference with 1.4.11)?

### Examples

```css
/* Bad */
*:focus { outline: none; }

/* Good */
:focus-visible {
  outline: 2px solid #0066cc;
  outline-offset: 2px;
}
```

---

## 2.4.11 Focus Not Obscured (Minimum) (Level AA)

**Understanding:** [2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)

### Core requirements

- When a component receives keyboard focus, it is not **entirely** hidden by author-created content (sticky headers, cookie banners, modal backdrops).

### Per-component requirements

#### Sticky headers, Fixed footers

- Account for sticky element height when scrolling focused elements into view; use `scroll-padding-top`/`scroll-padding-bottom`.

---

## 2.5.1 Pointer Gestures (Level A)

**Understanding:** [2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html)

### Core requirements

- Functionality using multipoint or path-based gestures has a single-pointer alternative unless the gesture is essential.

### Per-component requirements

#### Carousel, Slider

- Provide next/previous buttons alongside swipe gestures.

---

## 2.5.2 Pointer Cancellation (Level A)

**Understanding:** [2.5.2 Pointer Cancellation](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html)

### Core requirements

- For single-pointer activation: no down-event execution, or provide abort/undo, or up-event reverses down-event, or the down-event is essential.
- In practice: activate on `click` (up-event), not `mousedown`/`pointerdown`.

---

## 2.5.3 Label in Name (Level A)

**Understanding:** [2.5.3 Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)

### Core requirements

- For controls with visible text labels, the accessible name **contains** the visible text string. This enables voice-control users to activate controls by speaking the visible label.

### Audit checklist

1. List every interactive element that has a visible text label (button text, link text, input label text).
2. For each: what is the accessible name (`aria-label`, `aria-labelledby`, `<label>`, element content)?
3. For each: does the accessible name contain the visible text string as a substring (including matching case)?
4. If `aria-label` or `aria-labelledby` overrides the visible text: does the override still include the visible text?
5. This criterion does not apply to elements with no visible text (icon-only controls) — those are covered by 1.1.1.

### Examples

```html
<!-- Bad: visible text says "Search" but accessible name is different -->
<button aria-label="Find items">Search</button>

<!-- Good: aria-label includes the visible text -->
<button aria-label="Search products">Search</button>

<!-- Best: just use the visible text -->
<button>Search</button>
```

---

## 2.5.4 Motion Actuation (Level A)

**Understanding:** [2.5.4 Motion Actuation](https://www.w3.org/WAI/WCAG22/Understanding/motion-actuation.html)

### Core requirements

- Functionality triggered by device or user motion can also be operated via a standard UI control, and the motion trigger can be disabled to prevent accidental actuation.

---

## 2.5.7 Dragging Movements (Level AA)

**Understanding:** [2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)

### Core requirements

- Functionality that uses dragging has a single-pointer alternative (e.g., buttons, tap-to-select) unless dragging is essential.

### Per-component requirements

#### Slider, Drag-and-drop lists

- Provide keyboard-operable step buttons or value inputs alongside drag handles.

---

## 2.5.8 Target Size (Minimum) (Level AA)

**Understanding:** [2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)

### Core requirements

- Pointer targets are at least **24 × 24 CSS pixels**, or have sufficient spacing so their 24px circle does not overlap another target.
- Exceptions: inline links within text, user-agent-styled controls, essential sizing, and equivalent controls.

---

## 3.1.1 Language of Page (Level A)

**Understanding:** [3.1.1 Language of Page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html)

### Core requirements

- The default human language of the page is programmatically determinable.

### Document structure

```html
<html lang="en">
```

---

## 3.1.2 Language of Parts (Level AA)

**Understanding:** [3.1.2 Language of Parts](https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html)

### Core requirements

- Mark language changes on passages or phrases so assistive technology can switch pronunciation rules.

### Examples

```html
<p>The French word <span lang="fr">croissant</span> is used in English too.</p>
```

---

## 3.2.1 On Focus (Level A)

**Understanding:** [3.2.1 On Focus](https://www.w3.org/WAI/WCAG22/Understanding/on-focus.html)

### Core requirements

- Receiving focus does not initiate a change of context (navigation, form submission, modal opening).

### Examples

```jsx
// Bad: auto-submits when input receives focus
<input onFocus={() => form.submit()} />

// Good: explicit activation required
<input onChange={handleChange} />
<button type="submit">Submit</button>
```

---

## 3.2.2 On Input (Level A)

**Understanding:** [3.2.2 On Input](https://www.w3.org/WAI/WCAG22/Understanding/on-input.html)

### Core requirements

- Changing a control's setting does not automatically cause a change of context unless the user has been advised beforehand.

### Per-component requirements

#### Select, Radio group, Switch

- Do not navigate or submit on selection change without prior warning; prefer an explicit "Apply" or "Go" action.

---

## 3.2.3 Consistent Navigation (Level AA)

**Understanding:** [3.2.3 Consistent Navigation](https://www.w3.org/WAI/WCAG22/Understanding/consistent-navigation.html)

### Core requirements

- Navigation mechanisms repeated across pages appear in the same relative order each time, unless the user initiates a change.

### Document structure

- Template-level navigation order must be stable across routes within a site section.

---

## 3.2.4 Consistent Identification (Level AA)

**Understanding:** [3.2.4 Consistent Identification](https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html)

### Core requirements

- Components with the same functionality are labeled consistently across pages (same icon + same name for the same action).

---

## 3.2.6 Consistent Help (Level A)

**Understanding:** [3.2.6 Consistent Help](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help.html)

### Core requirements

- If help mechanisms (contact info, chat, FAQ links) are present on multiple pages, they appear in the same relative order unless the user changes it.

### Document structure

- Place help/contact affordances in a consistent landmark (header or footer) across pages.

---

## 3.3.1 Error Identification (Level A)

**Understanding:** [3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html)

### Core requirements

- Automatically detected input errors are identified and described to the user **in text**.
- Associate error messages with their fields using `aria-describedby` and mark the field with `aria-invalid="true"`.

### Audit checklist

1. Does the component contain form controls that can have input errors?
2. If yes: when an error is detected, is the error described in visible text (not just a color change or icon)?
3. Is the error text associated with the field via `aria-describedby`?
4. Is the field marked with `aria-invalid="true"` when in an error state?
5. If validation is client-side: is the error message announced to AT (via live region, or focus moved to the error)?
6. If the component has no form controls or error states, this criterion does not apply.

### Examples

```html
<label for="email">Email (required)</label>
<input type="email" id="email"
       aria-invalid="true"
       aria-describedby="email-err">
<p id="email-err" aria-live="polite">
  Enter a valid email address (e.g., name@example.com).
</p>
```

---

## 3.3.2 Labels or Instructions (Level A)

**Understanding:** [3.3.2 Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html)

### Core requirements

- Every form control has a visible, persistent label. Placeholders are **not** labels.
- Provide format hints for inputs with constrained formats (dates, phone numbers).

### Audit checklist

1. List every form control in the component (`<input>`, `<select>`, `<textarea>`, custom input widgets).
2. For each: does it have a visible, persistent label (not just a placeholder)?
3. For each: is the label programmatically associated via `<label for>`, `aria-label`, or `aria-labelledby`?
4. For constrained-format inputs (date, phone, email, password): are format hints provided?
5. If the component has no form controls, this criterion does not apply.

### Examples

```html
<!-- Bad: placeholder as label -->
<input type="tel" placeholder="Phone number">

<!-- Good: visible label + format hint -->
<label for="phone">
  Phone number (required)
  <span class="hint">Format: (555) 123-4567</span>
</label>
<input type="tel" id="phone" required aria-required="true"
       autocomplete="tel" placeholder="(555) 123-4567">
```

---

## 3.3.3 Error Suggestion (Level AA)

**Understanding:** [3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)

### Core requirements

- When an input error is detected and suggestions for correction are known, provide the suggestions in text, unless it would compromise security or purpose.

---

## 3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)

**Understanding:** [3.3.4 Error Prevention (Legal, Financial, Data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html)

### Core requirements

- For pages involving legal commitments, financial transactions, or user-controllable data modification/deletion: submissions are **reversible**, data is **checked** for errors, or the user can **review and confirm** before finalizing.

---

## 3.3.7 Redundant Entry (Level A)

**Understanding:** [3.3.7 Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)

### Core requirements

- Information the user already provided in the same process is auto-populated or available for selection, unless re-entering is essential for security or the information is no longer valid.

---

## 3.3.8 Accessible Authentication (Minimum) (Level AA)

**Understanding:** [3.3.8 Accessible Authentication (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)

### Core requirements

- Do not require a cognitive function test (memorizing a password, solving a puzzle) as the sole authentication method unless at least one of the following is available: an alternative method, a mechanism to assist (paste, password manager), object recognition, or personal content identification.

---

## 4.1.2 Name, Role, Value (Level A)

**Understanding:** [4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)

### Core requirements

- For all UI components: **name** and **role** can be programmatically determined; **states**, **properties**, and **values** that the user can set are programmatically settable; and changes to these are notified to assistive technologies.
- Prefer native HTML elements (which provide name/role/value automatically) over custom ARIA widgets.

### Audit checklist

1. List every interactive UI component in the rendered output (buttons, links, inputs, custom controls, toggles, disclosures).
2. For each: is the **role** programmatically determinable (native element role, or explicit ARIA `role`)?
3. For each: is the **accessible name** programmatically determinable (text content, `aria-label`, `aria-labelledby`, `<label>`, `alt`)?
4. For each component with state (checked, expanded, pressed, selected, disabled, invalid): is the state exposed via the correct ARIA attribute?
5. For each component with state: when the state changes, is the ARIA attribute updated to reflect the new state?
6. For custom widgets built with non-native elements: do they provide both role and name that native equivalents would provide automatically?

### Per-component requirements

#### Custom toggle / Switch

```html
<!-- Native checkbox with switch role -->
<label>
  <input type="checkbox" role="switch"
         aria-checked="false"
         onchange="this.setAttribute('aria-checked', this.checked)">
  Dark mode
</label>
```

#### Disclosure

```html
<button aria-expanded="false" aria-controls="panel-1"
        onclick="toggle(this, 'panel-1')">
  Show details
</button>
<div id="panel-1" hidden>...</div>
```

#### State updates

- When state changes (checked, expanded, pressed, selected, disabled), update the corresponding ARIA attribute and ensure the accessible name stays accurate.

```html
<!-- Toggle button: keep aria-pressed in sync -->
<button aria-pressed="false"
        onclick="this.setAttribute('aria-pressed',
                 this.getAttribute('aria-pressed') === 'true' ? 'false' : 'true')">
  Mute
</button>
```

---

## 4.1.3 Status Messages (Level AA)

**Understanding:** [4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)

### Core requirements

- Status messages (success confirmations, error summaries, progress updates) are announced by assistive technologies **without** receiving focus.
- Use `role="status"` (polite) or `role="alert"` (assertive) on the container, or `aria-live` regions.

### Audit checklist

1. Does the component produce status messages (success confirmations, error summaries, progress indicators, search result counts, loading states)?
2. For each status message: is it contained in a `role="status"`, `role="alert"`, or `aria-live` region?
3. For each status message: is it announced **without** moving focus to the message?
4. For assertive messages (errors, urgent warnings): is `role="alert"` or `aria-live="assertive"` used?
5. For polite messages (search results, save confirmations): is `role="status"` or `aria-live="polite"` used?
6. If the component does not produce status messages, this criterion does not apply.

### Examples

```html
<!-- Polite status (search results, save confirmation) -->
<div role="status">3 results found.</div>

<!-- Assertive alert (connection lost, session expiry) -->
<div role="alert">Session expires in 2 minutes.</div>

<!-- Loading indicator -->
<div role="status" aria-busy="true">Loading...</div>
```

---

## APG pattern cross-reference (informative)

Use these APG patterns when implementing the corresponding widgets ([patterns index](https://www.w3.org/WAI/ARIA/apg/patterns/)):

- [Accordion (Disclosure)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)
- [Alert](https://www.w3.org/WAI/ARIA/apg/patterns/alert/)
- [Alert Dialog](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/)
- [Breadcrumb](https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/)
- [Button](https://www.w3.org/WAI/ARIA/apg/patterns/button/)
- [Carousel](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/)
- [Checkbox](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/)
- [Combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)
- [Dialog (Modal)](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [Disclosure (Show/Hide)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)
- [Grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/)
- [Link](https://www.w3.org/WAI/ARIA/apg/patterns/link/)
- [Listbox](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/)
- [Menu / Menu Button](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/)
- [Meter](https://www.w3.org/WAI/ARIA/apg/patterns/meter/)
- [Radio Group](https://www.w3.org/WAI/ARIA/apg/patterns/radio/)
- [Slider](https://www.w3.org/WAI/ARIA/apg/patterns/slider/)
- [Switch](https://www.w3.org/WAI/ARIA/apg/patterns/switch/)
- [Table](https://www.w3.org/WAI/ARIA/apg/patterns/table/)
- [Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)
- [Toolbar](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/)
- [Tooltip](https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/)
- [Treeview](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/)

## Verification log (repository maintenance)

- **Scope:** Includes **55** WCAG 2.2 success criteria at **Level A** or **Level AA** only. **Level AAA** criteria are excluded.
- **Structure:** Each criterion uses: Understanding link → Core requirements → Per-component requirements (only where they add value) → Document structure (when applicable) → Examples (for frequently violated criteria).
- **Headings and TOC:** Criterion titles are `## {number} {title} (Level A|AA)` so the conformance level is visible in-page. Table-of-contents fragment links match **GitHub-style heading anchors** (computed with [`github-slugger`](https://github.com/Flet/github-slugger) v1.5 rules: punctuation removed, spaces to hyphens, lowercase).
- **Links:** Each linked WCAG 2.2 Understanding document URL was checked with `curl -I` for `200` while authoring. Re-run checks periodically; W3C may reorganize paths.
