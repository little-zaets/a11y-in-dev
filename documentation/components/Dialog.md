# Dialog

## Overview

**Type:** Window role
**Interaction Models:** Action
**Equivalent HTML element:** `<dialog>`

A dialog is an overlay window that temporarily separates a task, message, form, or focused set of controls from the rest of the page. A modal dialog makes the page behind it unavailable until the dialog closes.

### When to Use

- To keep users in the current page flow while they complete a focused task.
- To collect short forms, settings, or confirmation choices that are directly related to the current page.
- To present supporting content that requires users to pause the surrounding page interaction.

### When Not to Use

- **Do not use a dialog for brief important messages that require immediate attention before continuing.** Use an alert dialog instead.
- Do not use a dialog for inline content that simply expands in place. Use a disclosure or accordion pattern instead.
- Do not use a dialog for ordinary site navigation dropdowns. Use navigation links inside a disclosure pattern instead.
- Do not use a dialog when the content is large enough to work better as a dedicated page.

### Dialog vs. Alert Dialog

A dialog contains task or supporting content that users can review and act on. An alert dialog is a special-case dialog for brief, important messages that interrupt the workflow and require immediate acknowledgement or a decision. For role and focus requirements, see **ARIA Roles, States, and Properties** and **Keyboard Interaction** under **Accessibility** below.

### Dialog vs. Disclosure

A dialog appears as an overlay and, when modal, prevents interaction with the page behind it. A disclosure expands or collapses content inline without trapping focus or making the rest of the page inert.

### Contained Components

This component is a container pattern. The dialog container is the dialog-specific element; child controls inside the dialog must also follow their own component rules.

- **Dialog container** - the overlay window (`role="dialog"`, equivalent HTML element: `<dialog>`).
- **Dialog title** - visible text used to name the dialog when available.
- **Dialog description** (optional) - concise text that describes the dialog purpose or message.
- **Close or cancel control** - a button that closes the dialog.
- **Dialog content** - arbitrary content and controls contained inside the dialog.

## Accessibility

Subsections follow this order: **Core Rules** (summary) -> **ARIA** (dialog container role, properties, and states) -> **Accessible Name** (title and description patterns) -> **Keyboard** (initial focus, trapped tab sequence, close behavior, and return focus) -> **Color and Contrast** -> **Code Examples** -> **Checklist**.

### Core Rules

- Keyboard Accessibility: When a dialog opens, focus must move to an element inside the dialog. `Tab` and `Shift + Tab` must cycle through tabbable elements inside the dialog while it remains open.
- State: Programmatic state must match visual state at all times. A modal dialog marked with `aria-modal="true"` must also prevent interaction with content outside the dialog and visually obscure that content.
- Accessible Name: The dialog container must have an accessible name from a visible title referenced by `aria-labelledby` or, when no visible title is available, from `aria-label`.
- Focus Return: When the dialog closes, focus returns to the element that opened it unless the triggering element no longer exists or the workflow has a more logical destination.
- Required Descendants: Elements required to operate the dialog must be descendants of the dialog container.
- Close Control: The dialog tab sequence should include a visible button that closes the dialog, such as a Close, Cancel, or Done button.
- Reflow: Dialog layout must fit narrow viewports without fixed-pixel widths that cause horizontal overflow.
- Visible Focus Indicator: Every focusable control inside the dialog must show a visible focus indicator.
- Color Contrast: Dialog text, control text, boundaries, and focus indicators must meet WCAG contrast requirements.
- Sufficient Target Size: Interactive controls inside the dialog must meet the minimum pointer target size.

### ARIA Roles, States, and Properties

#### Role

- **`dialog`** - Identifies the element that serves as the dialog container. Use `role="dialog"` for custom containers. A native `<dialog>` element is the equivalent HTML element for this pattern. [HTML dialog element]
- **Required descendants** - All elements required to operate the dialog are descendants of the element with `role="dialog"`.

#### Properties

- **Accessible name** - The dialog must have an accessible name. Use `aria-labelledby` when a visible dialog title exists; use `aria-label` when no visible title is available.
- **`aria-labelledby`** - References the visible element that provides the dialog title.
- **`aria-label`** - Provides the dialog name directly when no visible title is available.
- **`aria-describedby`** - Optionally references the element or elements that describe the dialog's primary purpose or message. Use it for concise descriptions that can be understood as a single string.
- **`aria-modal="true"`** - Identifies a modal dialog. Set it only when application code prevents interaction outside the dialog and visual styling obscures the page behind it.

#### States

- **Open or closed** - The dialog's rendered visibility, modal behavior, and programmatic exposure must stay synchronized. Native `<dialog>` elements use the `open` attribute when shown. [HTML dialog element]
- **`aria-hidden="true"`** - Legacy implementations may use `aria-hidden="true"` on inert outside layers, but the dialog must not be a descendant of any element with `aria-hidden="true"`.

### Accessible Name

This section expands the **Accessible name**, **`aria-labelledby`**, **`aria-label`**, and **`aria-describedby`** bullets under **Properties** above: visible titles, direct labels, descriptions, and cases where descriptions should be omitted.

- **Visible title with `aria-labelledby`** is the preferred naming pattern when the dialog has a heading or title visible on screen. The referenced title should identify the task or content of the dialog.
- **`aria-label`** provides the dialog name directly when there is no visible title. The label must identify the dialog task or content.
- **`aria-describedby`** is useful when the dialog has a short message or concise explanatory text that should be announced with the title.
- **Omit `aria-describedby` for complex content** such as lists, tables, or multiple paragraphs that need to be navigated structurally. In those cases, move initial focus to a static element near the start of the content, such as a title or first paragraph with `tabindex="-1"`.

### Keyboard Interaction

| Key | Behavior |
|-----|----------|
| **Tab** | Moves focus to the next tabbable element inside the dialog. If focus is on the last tabbable element inside the dialog, moves focus to the first tabbable element inside the dialog. |
| **Shift + Tab** | Moves focus to the previous tabbable element inside the dialog. If focus is on the first tabbable element inside the dialog, moves focus to the last tabbable element inside the dialog. |
| **Escape** | Closes the dialog. |

When the dialog opens, focus moves to an element contained in the dialog. The first focusable element is often appropriate, but large or semantically rich content may require placing focus on a static element near the start of the dialog with `tabindex="-1"` so users can read the content from the beginning. Do not make the dialog container itself focusable.

When the dialog closes, focus returns to the invoking element unless that element no longer exists or the completed workflow points to a more logical next focus target.

### Color and Contrast

- **Text contrast:** Dialog title, body text, labels, and control text must meet a minimum 4.5:1 contrast ratio against their backgrounds (WCAG 1.4.3). Large text (18 pt / 24 px, or 14 pt / 18.5 px bold) requires 3:1.
- **Non-text contrast:** Dialog boundaries, visible control boundaries, meaningful icons, and state indicators must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Focus indicator contrast:** Focus indicators for controls inside the dialog must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate state.** Focus, disabled, selected, and error states inside the dialog must be distinguishable through more than color alone, such as text, icons, borders, or shape changes (WCAG 1.4.1).
- **Viewport reflow:** Dialogs must size to the viewport at narrow widths so content can be read at 320 CSS pixels without horizontal scrolling (WCAG 1.4.10).
- **Disabled state contrast:** WCAG does not require disabled controls to meet contrast minimums, but disabled controls must remain understandable in context.

### Code Examples

Canonical good and bad HTML code examples for the Dialog component live in a separate file: [`./examples/Dialog.md`](./examples/Dialog.md).

## Checklist

### Markup

- [ ] The dialog container is a native `<dialog>` element or has `role="dialog"`. [1.3.1, 4.1.2]
- [ ] Modal dialogs set `aria-modal="true"` only when outside interaction is prevented and the page behind the dialog is visually obscured. [1.3.1, 4.1.2]
- [ ] The dialog has an accessible name from a visible title referenced by `aria-labelledby` or from `aria-label`. [1.3.1, 2.4.6, 4.1.2]
- [ ] `aria-describedby` is used only for concise descriptive content and is omitted for long or structurally rich content. [1.3.1, 4.1.2]
- [ ] Elements required to operate the dialog are descendants of the dialog container. [1.3.1, 4.1.2]
- [ ] A visible close, cancel, done, or equivalent button is present in the dialog tab sequence. [2.1.1, 2.4.6, 4.1.2]
- [ ] If legacy `aria-hidden` is used on outside content, the dialog is not inside any `aria-hidden="true"` ancestor. [1.3.1, 4.1.2]

### States

- [ ] The dialog's visual open/closed state, DOM visibility, and modal exposure stay synchronized. [4.1.2]
- [ ] Background content cannot be reached or operated while the modal dialog is open. [2.1.2, 4.1.2]
- [ ] `aria-modal="true"` is removed or no longer exposed when the dialog is closed or no longer modal. [4.1.2]

### Keyboard

- [ ] Focus moves to an element inside the dialog when it opens. [2.1.1, 2.4.3]
- [ ] `Tab` moves through focusable elements inside the dialog and wraps from the last tabbable element to the first. [2.1.1, 2.1.2]
- [ ] `Shift + Tab` moves through focusable elements inside the dialog and wraps from the first tabbable element to the last. [2.1.1, 2.1.2]
- [ ] `Escape` closes the dialog. [2.1.1, 2.1.2]
- [ ] Focus returns to the invoking element on close unless another target is required by the workflow. [2.4.3]
- [ ] The dialog implementation does not use positive `tabindex` values. [2.4.3]
- [ ] The dialog container itself is not made focusable as the initial focus target. [2.4.3, 4.1.2]

### Visual

- [ ] Dialog title, body text, labels, and control text meet 4.5:1 contrast ratio against their backgrounds (3:1 for large text). [1.4.3]
- [ ] Dialog boundaries, meaningful icons, control boundaries, and state indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focus, disabled, selected, and error states are distinguishable by more than color alone. [1.4.1]
- [ ] Focus indicators are visible and not removed without replacement. [2.4.7]
- [ ] Focus indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focused controls inside the dialog are not entirely obscured by the dialog layout or backdrop. [2.4.11]
- [ ] Dialog layout reflows at 320 CSS pixels without horizontal scrolling. [1.4.10]
- [ ] Interactive controls inside the dialog meet the 24 x 24 CSS pixel minimum target size or spacing exception. [2.5.8]

---

## Design Pattern References

- https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/dialog/
- https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/datepicker-dialog/

## WCAG 2.2 References

- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References

- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#dialog
- https://www.w3.org/TR/wai-aria/#aria-modal
- https://www.w3.org/TR/wai-aria/#aria-labelledby
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-describedby
- https://www.w3.org/TR/wai-aria/#aria-hidden
- https://www.w3.org/TR/wai-aria/#button

## Fallback Source References

- [HTML dialog element] https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element
