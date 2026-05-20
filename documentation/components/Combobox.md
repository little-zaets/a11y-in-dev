# Combobox

## Overview

**Type:** Composite widget
**Interaction Models:** Input, Single Select
**Equivalent HTML element:** None

A combobox is an input widget paired with a popup that enables users to select a value. The popup may be a listbox, grid, tree, or dialog. Comboboxes fall into two categories: **select-only**, where users choose a value exclusively from the popup (similar in behavior to a native HTML `<select>` element), and **editable**, where users may also type text to filter or provide a value directly.

The popup is hidden by default and may be triggered by keyboard navigation (Down Arrow, Space, Enter), clicking an optional Open button, or receiving focus. Editable comboboxes may also open the popup when a threshold of characters has been typed.

Editable comboboxes support several autocomplete behaviors: no autocomplete (suggestions remain static regardless of typed characters), list autocomplete (the popup filters suggestions to match typed characters), and inline autocomplete (a completion string appears inline after the cursor alongside a filtered list).

### When to Use

- When the user must select a value from a predefined set and the list is long enough that a radio group would be unwieldy.
- When suggesting possible values while still allowing the user to type an arbitrary value (editable combobox).
- When providing an accessible alternative to an HTML `<select>` that requires custom styling or richer option content (for example, icons within options). See the Accessibility section for important caveats about building custom comboboxes.

### When Not to Use

- **Do not use a custom combobox when a native HTML `<select>` element satisfies the design requirements.** Native `<select>` provides built-in keyboard interaction, accessibility semantics, and AT support without custom ARIA or keyboard scripting.
- Do not use a combobox for binary on/off choices. Use a checkbox or toggle switch instead.
- Do not use a combobox when all options should be visible simultaneously for comparison. Use a radio group instead.
- Do not use a combobox when multiple selections are required. Use a multi-select listbox or a checkbox group instead.

### Combobox vs. Select

A native HTML `<select>` and a combobox widget serve similar purposes but differ in flexibility and implementation cost. A native `<select>` requires no custom ARIA or keyboard scripting and has the broadest AT support across browsers and platforms. A custom combobox allows richer option content (for example, images or formatted text) and autocomplete behaviors that `<select>` does not support natively. However, custom comboboxes require full keyboard and focus management implementation and carry a higher risk of accessibility regressions. Prefer native `<select>` unless the design or functional requirements cannot be met by it.

### Contained Components

This component is composite.

- **Combobox** — the element that displays the current value and controls the popup (`role="combobox"`, equivalent HTML element: `<input>` for editable variants; a `<div>` or similar non-input element for select-only variants).
- **Listbox popup** — the container for selectable options that appears when the combobox is expanded (`role="listbox"`, no equivalent HTML element for this popup usage).
- **Option** — an individual selectable item within the listbox popup (`role="option"`, equivalent HTML element: `<option>`).
- **Trigger button** (optional) — a button that opens the popup; must not be a descendant of the combobox element and must have `tabindex="-1"` to be excluded from the tab sequence (equivalent HTML element: `<button tabindex="-1">`).

---

## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (combobox, listbox popup, and option — each split into role, properties, and states) → **Accessible Name** (combobox and listbox popup) → **Keyboard** (combobox element and listbox popup, each with a separate table) → **Color and Contrast** → **Code Examples** → **Checklist**.

### Core Rules

- Keyboard Accessibility: The combobox element must be focusable and operable using the keyboard. Popup options must be navigable without requiring a pointer device.
- State: Programmatic state must match visual state at all times. `aria-expanded` on the combobox and the visibility of the popup must be synchronized.
- Accessible Name: The combobox element must have an accessible name describing its purpose. For `<input>` elements, use an associated `<label>`. For other elements, use `aria-labelledby` referencing a visible label, or `aria-label` when no visible label exists.
- Visible Focus Indicator: When the combobox has keyboard focus, a visible focus indicator must be present. When the user navigates popup options via `aria-activedescendant`, the visually focused option must also be clearly indicated.
- `aria-activedescendant` for virtual focus: For listbox, grid, and tree popups, DOM focus remains on the combobox element while the user navigates popup options. The `aria-activedescendant` attribute on the combobox must reference the currently visually focused option's `id` and must be updated as the user moves through the popup.
- Color Contrast: Combobox text and option text must meet contrast requirements. The focus indicator must meet non-text contrast requirements.
- Sufficient Target Size: The combobox and any trigger button must meet a minimum touch target size of 24×24 px.

### ARIA Roles, States, and Properties

#### Combobox: `role="combobox"`

##### Role

- **`combobox`** — Identifies the element as a combobox. Applied to the `<input>` element for editable comboboxes, or to a `<div>` or other non-input element for select-only comboboxes. Native `<input>` elements do not carry this role implicitly; it must be set explicitly.
- **Required owned elements** — The combobox element does not require owned elements in the DOM containment sense. The association with the popup is established via `aria-controls`, not through DOM nesting.

##### Properties

- **Accessible name** — The combobox must have an accessible name. For `<input>` elements, the preferred source is an associated `<label>` element. When a visible label exists but cannot be a `<label>`, use `aria-labelledby` referencing the label element's `id`. When no visible label exists, use `aria-label` directly on the combobox element. Use exactly one of these methods.
- **`aria-controls`** — Must be set to the `id` of the popup element. This attribute is valid even when the popup is not currently visible.
- **`aria-haspopup`** — Identifies the type of popup the combobox controls. The implicit value is `listbox`; this attribute may be omitted when the popup is a listbox. When the popup is a `grid`, `tree`, or `dialog`, `aria-haspopup` must be set to the corresponding value. The value `true` is equivalent to `menu` and must not be used when the popup is a listbox.
- **`aria-autocomplete`** — Applicable only to editable comboboxes that support text input. Set to `none` when suggestions do not filter based on typed characters, `list` when the popup filters to match typed characters, or `both` when the popup filters and a completion string appears inline after the cursor. Must not be set on select-only comboboxes.

##### States

- **`aria-expanded="false"`** — Set on the combobox when the popup is not visible. This is the default state.
- **`aria-expanded="true"`** — Set on the combobox when the popup is visible.
- **`aria-activedescendant`** — When the user navigates options in a listbox, grid, or tree popup, DOM focus remains on the combobox. Set `aria-activedescendant` to the `id` of the currently visually focused option. Must be updated as focus moves within the popup. When no option is focused, this attribute may be omitted or set to an empty string.

#### Listbox popup: `role="listbox"`

##### Role

- **`listbox`** — Identifies the popup container as a listbox. Applied to the element that wraps all `role="option"` elements.
- **Required owned elements** — A listbox must own one or more elements with `role="option"`.
- **Required context role** — When used as a combobox popup, the listbox is associated with the combobox via `aria-controls` on the combobox element. There is no required ARIA parent role for the listbox itself.

##### Properties

- **Accessible name** — The listbox popup does not require a separate accessible name when its purpose is established through the combobox's label and the `aria-controls` relationship. If a separate label is needed, provide it via `aria-label` or `aria-labelledby`.

##### States

- No dynamic states apply to the listbox container itself. State changes are expressed on individual `option` elements.

#### Option: `role="option"`

##### Role

- **`option`** — Identifies each selectable item within the listbox popup.
- **Required context role** — `option` must be owned by an element with `role="listbox"`.

##### Properties

- **Accessible name** — Each option must have an accessible name. The default source is the element's text content. When an option contains only an image or icon with no surrounding text, provide an accessible name via `aria-label`.

##### States

- **`aria-selected="true"`** — Applied to the option that is currently selected or visually focused via `aria-activedescendant`. In a single-select listbox popup, only one option may have `aria-selected="true"` at a time.
- **`aria-selected="false"`** — Applied to all options that are not currently selected.

---

### Accessible Name

This section expands the **Accessible name** bullet under **Properties** for the **Combobox** and the **Listbox popup** in the ARIA section above: text content, `aria-labelledby`, `aria-label`, source precedence, and the relationship between the combobox label and the popup.

#### Combobox

- **`<label>` element** is the preferred source for editable comboboxes implemented with `<input>`. Associate the label using the `for` attribute matching the combobox `<input>`'s `id`. The label must be visible.
- **`aria-labelledby`** references a visible element on the page. Use when the combobox is not an `<input>` (where a `<label>` cannot be associated natively) or when the visual label element cannot be a `<label>`.
- **`aria-label`** provides a name directly on the combobox element. Use only when no visible label exists.
- **Use exactly one method.** Combining `<label>`, `aria-labelledby`, and `aria-label` can cause redundant or conflicting announcements.

#### Listbox popup

- The listbox popup does not require its own accessible name when its purpose is conveyed by the combobox's label and the `aria-controls` relationship. The association between the combobox and its popup is established programmatically, not by a shared label.
- When a separate label is needed (for example, a listbox rendered independently of its combobox for layout reasons), provide it via `aria-label` or `aria-labelledby`.

---

### Keyboard Interaction

#### Combobox element

| Key | Behavior |
|-----|----------|
| **Down Arrow** | If the popup is available but not displayed, opens the popup. Moves focus to the first option, or to the next option if an autocomplete suggestion is pre-selected. |
| **Up Arrow** (optional) | If the popup is available, opens it and places focus on the last focusable element in the popup. |
| **Alt + Down Arrow** (optional) | Displays the popup without moving focus into it. |
| **Alt + Up Arrow** (optional) | If popup content has focus, returns focus to the combobox. Otherwise closes the popup. |
| **Escape** | Dismisses the visible popup. If the popup is already hidden, optionally clears the combobox value (editable combobox only). |
| **Enter** | For editable comboboxes: if an autocomplete suggestion is selected in the popup, accepts the suggestion and positions the cursor at the end of the value. |
| **Printable characters** | For editable comboboxes: types in the combobox. For select-only comboboxes: optionally moves focus to the option whose value starts with the typed characters. |

#### Listbox popup

**Note:** DOM focus remains on the combobox element while the user navigates the listbox popup. Assistive technology focus moves via `aria-activedescendant`. Selection follows focus; only one value is selected at a time.

| Key | Behavior |
|-----|----------|
| **Enter** | Accepts the focused option, closes the popup, and places the option's value in the combobox. For editable comboboxes, positions the cursor at the end of the value. |
| **Escape** | Closes the popup and returns focus to the combobox. For editable comboboxes, optionally clears the combobox value. |
| **Down Arrow** | Moves focus to and selects the next option. On the last option, optionally returns focus to the combobox or does nothing. |
| **Up Arrow** | Moves focus to and selects the previous option. On the first option, optionally returns focus to the combobox or does nothing. |
| **Right Arrow** | For editable comboboxes: returns focus to the combobox and moves the text cursor one character to the right. |
| **Left Arrow** | For editable comboboxes: returns focus to the combobox and moves the text cursor one character to the left. |
| **Home** (optional) | Moves focus to the first option. For editable comboboxes, optionally returns focus to the combobox with the cursor on the first character. |
| **End** (optional) | Moves focus to the last option. For editable comboboxes, optionally returns focus to the combobox with the cursor after the last character. |
| **Printable characters** | For editable comboboxes: returns focus to the combobox and types the character. Otherwise, moves focus to the next option beginning with that character. |
| **Backspace** (optional) | For editable comboboxes: returns focus to the combobox and deletes the character before the cursor. |
| **Delete** (optional) | For editable comboboxes: returns focus to the combobox and removes the selected state and inline autocomplete string. |

---

### Color and Contrast

- **Text contrast:** Combobox value text and popup option text must meet a minimum 4.5:1 contrast ratio against their respective backgrounds (WCAG 1.4.3). Large text (18 px+ or 14 px+ bold) requires 3:1.
- **Non-text contrast:** The combobox boundary — the visual indicator distinguishing the combobox from the surrounding background — must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11). Expand/collapse icons must also meet 3:1.
- **Focus indicator contrast:** The focus ring on the combobox element must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11). The visual indicator for the focused option in the popup must also meet 3:1 against adjacent colors.
- **Do not rely solely on color to indicate state.** The expanded and collapsed states of the combobox, and the selected or focused option in the popup, must be distinguishable through means other than color alone — for example, a visible border, icon rotation, or background change combined with a visible boundary (WCAG 1.4.1).
- **Disabled state contrast:** WCAG does not require disabled elements to meet contrast minimums, but ensure disabled comboboxes remain visually recognizable as interactive elements.

### Code Examples

Canonical good and bad HTML code examples for the Combobox component live in a separate file: [`./examples/Combobox.md`](./examples/Combobox.md).

---

## Checklist

### Markup

- [ ] The combobox element has `role="combobox"` explicitly set. Native `<input>` elements do not carry this role implicitly. [1.3.1, 4.1.2]
- [ ] The combobox element has an accessible name — from an associated `<label>`, `aria-labelledby`, or `aria-label`. Exactly one method is used. [1.3.1, 2.5.3, 4.1.2]
- [ ] `aria-controls` is set on the combobox element, referencing the `id` of the popup element. Valid even when the popup is not visible. [1.3.1, 4.1.2]
- [ ] `aria-haspopup` is set to the appropriate popup role (`grid`, `tree`, or `dialog`) when the popup is not a listbox. Omitted or explicitly set to `listbox` when the popup is a listbox. Not set to `true` (which implies `menu`). [4.1.2]
- [ ] `aria-autocomplete` is set to `none`, `list`, or `both` on editable comboboxes only. Not used on select-only comboboxes. [4.1.2]
- [ ] The popup element has `role="listbox"` (or `grid`, `tree`, or `dialog` as appropriate). [1.3.1, 4.1.2]
- [ ] Each option in the popup has `role="option"` and is a descendant of or owned by the listbox element. [1.3.1, 4.1.2]
- [ ] Each option has an accessible name from its text content. Options containing only images or icons provide an accessible name via `aria-label`. [1.1.1, 4.1.2]
- [ ] If an optional trigger button is included, it has `tabindex="-1"` and is not a descendant of the combobox element. [2.1.1, 4.1.2]

### States

- [ ] `aria-expanded="false"` is set on the combobox when the popup is hidden; `aria-expanded="true"` when the popup is visible. [4.1.2]
- [ ] `aria-activedescendant` on the combobox references the `id` of the currently visually focused option while the user navigates the popup. Updated as focus moves. [4.1.2]
- [ ] `aria-selected="true"` is set on the currently selected or focused option; `aria-selected="false"` on all other options. [4.1.2]
- [ ] The popup is hidden via `display: none`, `visibility: hidden`, or the `hidden` attribute when `aria-expanded="false"`. `aria-hidden` alone must not be used to hide the popup, as it does not prevent keyboard access to focused content. [1.3.1, 4.1.2]
- [ ] Programmatic state (`aria-expanded`, `aria-selected`, `aria-activedescendant`) matches visual state at all times. [4.1.2]

### Keyboard

- [ ] The combobox element is in the page tab sequence and receives focus via Tab. [2.1.1, 2.4.3]
- [ ] Down Arrow opens the popup and moves focus to the first option (or next option if autocomplete pre-selection is active). [2.1.1]
- [ ] Escape closes the popup and returns focus to the combobox element. [2.1.1]
- [ ] Enter accepts the focused option in the popup, closes the popup, and places the value in the combobox. [2.1.1]
- [ ] Down/Up Arrow keys navigate options within the listbox popup. [2.1.1]
- [ ] Focus is not trapped — Tab and Shift+Tab move focus out of the combobox. [2.1.2]
- [ ] `aria-activedescendant` is updated as the user navigates options so the visually focused option is scrolled into view. [2.1.1]

### Visual

- [ ] Combobox value text and popup option text meet 4.5:1 contrast ratio against their backgrounds (3:1 for large text). [1.4.3]
- [ ] Combobox boundary meets 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Expand/collapse icons meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focused option in the popup is distinguishable by more than color alone (e.g., background change with a visible border). [1.4.1]
- [ ] Expanded and collapsed states of the combobox are distinguishable by more than color alone. [1.4.1]
- [ ] Focus outline on the combobox element is not removed without replacement. [2.4.7]
- [ ] Focus indicator meets 3:1 contrast ratio against surrounding content. [1.4.11]
- [ ] Touch target for the combobox and any trigger button is at least 24×24 px. [2.5.8]

---

## Design Pattern References

- https://www.w3.org/WAI/ARIA/apg/patterns/combobox/
- https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-autocomplete-both/
- https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-select-only/

## WCAG 2.2 References

- https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html
- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References

- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#combobox
- https://www.w3.org/TR/wai-aria/#listbox
- https://www.w3.org/TR/wai-aria/#option
- https://www.w3.org/TR/wai-aria/#aria-expanded
- https://www.w3.org/TR/wai-aria/#aria-controls
- https://www.w3.org/TR/wai-aria/#aria-haspopup
- https://www.w3.org/TR/wai-aria/#aria-autocomplete
- https://www.w3.org/TR/wai-aria/#aria-activedescendant
- https://www.w3.org/TR/wai-aria/#aria-selected
- https://www.w3.org/TR/wai-aria/#aria-labelledby
- https://www.w3.org/TR/wai-aria/#aria-label
