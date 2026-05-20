# Spinbutton

## Overview

**Type:** Standalone widget
**Interaction Models:** Input
**Equivalent HTML element:** `<input type="number">`

A spinbutton is an input widget that restricts its value to a set or range of discrete values. It typically consists of a text field displaying the current value and optional increment/decrement buttons. The text field is usually the only focusable component, with increase and decrease functions accessible via arrow keys. Users can often edit the value directly in the text field.

### When to Use
- To allow users to select a numeric value from a small, bounded range (e.g., quantity selectors, date fields, font size pickers).
- When the value set is discrete and incremental adjustment is the primary interaction (e.g., adjusting adults/children count in a booking form).

### When Not to Use
- **Do not use a spinbutton for large or unbounded ranges where typing is more efficient.** Use a standard text input instead.
- Do not use a spinbutton when the set of valid values is not numeric or not ordered. Use a listbox or combobox instead.
- Do not use a spinbutton when the user must choose from a short, fixed list of labeled options. Use a select or radio group instead.

### Spinbutton vs. Slider

A spinbutton and a slider both allow selecting a value from a range. Use a spinbutton when precise numeric input is needed and direct text editing is desirable. Use a slider when approximate selection or visual feedback of position within a range is more important than exact values.

### Contained Components
This component is atomic.

## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (role, properties, states) → **Accessible Name** (patterns for naming in practice) → **Keyboard** (keys and post-activation focus) → **Color and Contrast** → **Code Examples** → **Checklist**.

### Core Rules
- Keyboard Accessibility: The spinbutton must be focusable and operable using keyboard navigation. Arrow keys must increment and decrement the value.
- State: Programmatic state must match visual state at all times.
- Accessible Name: The spinbutton must have a visible, persistent label that describes what value it controls.
- Visible Focus Indicator: When a user tabs to the spinbutton, there must be a visible visual indicator, such as an outline.
- Color Contrast: Label text and the displayed value must have a contrast ratio of at least 4.5:1 against the background. The spinbutton boundary must meet 3:1 contrast against adjacent colors.
- Sufficient Target Size: The spinbutton and any associated increment/decrement buttons must meet a minimum target size of 24x24px.
- Prefer Semantic Markup: Use `<input type="number">` when possible. If a custom element is used, it must have `role="spinbutton"` and proper keyboard handlers.

### ARIA Roles, States, and Properties

#### Role

- **`spinbutton`** — Native `<input type="number">` elements carry this implicitly. Custom elements require `role="spinbutton"`.

#### Properties

- **Accessible name** — Every spinbutton must have an accessible name, provided by a visible `<label>` element (via `for`/`id` association), `aria-labelledby`, or `aria-label`. Visible labels are strongly preferred.
- **`aria-valuenow`** — A decimal number representing the current value of the spinbutton. Must be updated whenever the value changes.
- **`aria-valuemin`** — A decimal number representing the minimum allowed value. Set when a minimum boundary exists.
- **`aria-valuemax`** — A decimal number representing the maximum allowed value. Set when a maximum boundary exists.
- **`aria-valuetext`** — A human-friendly string representation of the current value. Use when the numeric value alone is not meaningful to the user (e.g., displaying "January" instead of "1" for a month spinbutton, or "1st" instead of "1" for a day).
- **`aria-describedby`** — If a supplementary description or instructions are present, set `aria-describedby` referencing the describing element.
- **`aria-errormessage`** — When the spinbutton is in an invalid state (`aria-invalid="true"`), references the element containing the error message.
- **`aria-controls`** — When increment/decrement buttons are separate elements, each button should use `aria-controls` to reference the spinbutton element.

#### States

- **`aria-disabled="true"`** — When the spinbutton is unavailable, apply `aria-disabled="true"` to keep it focusable and discoverable. For increment/decrement buttons, set `aria-disabled="true"` on the button when the value has reached the minimum or maximum boundary.
- **`aria-invalid="true"`** — When the current value falls outside the allowed range or is otherwise invalid, set `aria-invalid="true"`.
- **`aria-required="true"`** — When the spinbutton must be filled in before form submission, set `aria-required="true"` and provide a visible required indicator.
- **`aria-readonly="true"`** — When the spinbutton value should not be changed by the user but should still be perceivable, set `aria-readonly="true"`.

### Accessible Name

This section expands the **Accessible name** bullet under **Properties** above: visible labels, `aria-labelledby`, `aria-label`, and contextual naming for grouped spinbuttons.

- **Visible `<label>`** is the preferred source: associate the label with the spinbutton via `for`/`id`.
- **`aria-labelledby`** references one or more visible elements on the page to construct the name. Use when the label is visually present but not a `<label>` element, or when the name must combine multiple text sources.
- **`aria-label`** provides a name directly on the element. Use only when no visible text label exists.
- **Do not duplicate visible text in `aria-label`** — some screen readers announce both, causing redundant output.
- **When multiple spinbuttons appear in a group** (e.g., day/month/year for a date picker), each must have a distinct accessible name describing what it controls (e.g., "Day", "Month", "Year").
- **Increment/decrement buttons** — When present as separate elements, each button must have an accessible name describing its action and context (e.g., "Increase quantity", "Decrease quantity"). Use `aria-label` or `title`.

### Keyboard Interaction

| Key | Behavior |
|-----|----------|
| **Up Arrow** | Increases the value by one step. |
| **Down Arrow** | Decreases the value by one step. |
| **Home** | Sets the value to the minimum, if a minimum is defined. |
| **End** | Sets the value to the maximum, if a maximum is defined. |
| **Page Up** | Optionally increases the value by a larger step than Up Arrow (useful for large ranges). |
| **Page Down** | Optionally decreases the value by a larger step than Down Arrow (useful for large ranges). |

If the spinbutton allows direct text editing, standard text editing keys (Delete, Backspace, arrow keys for cursor movement, Shift+Arrow for selection) must function as expected. Only printable characters that match the spinbutton's value constraints should be accepted.

Increment/decrement buttons are commonly removed from the tab sequence (`tabindex="-1"`) since arrow keys provide equivalent functionality. This reduces redundant tab stops but is not required — keeping buttons focusable is also valid, particularly for users who may not discover arrow key navigation.

Focus remains on the spinbutton text field during increment/decrement operations.

### Color and Contrast

- **Text contrast:** The displayed value and label text must meet a minimum 4.5:1 contrast ratio against the background (WCAG 2.2, criterion 1.4.3). Large text (18px+ or 14px+ bold) requires a 3:1 contrast ratio.
- **Non-text contrast:** The spinbutton boundary and any increment/decrement button boundaries must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 2.2, criterion 1.4.11).
- **Focus indicator contrast:** The focus ring must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 2.2, criterion 1.4.11).
- **Do not rely solely on color to indicate state.** Invalid, disabled, focused, and hover states must be distinguishable through means other than color alone (e.g., border style, icon, text message) (WCAG 2.2, criterion 1.4.1).
- **Disabled state contrast:** While WCAG does not require disabled elements to meet contrast minimums, ensure disabled spinbuttons are still visually recognizable as input controls.

### Code Examples

Canonical good and bad HTML code examples for the Spinbutton component live in a separate file: [`./Examples/Spinbutton.md`](./Examples/Spinbutton.md).

## Checklist

### Markup
- [ ] Use a native `<input type="number">` element when possible. If a custom element is used, add `role="spinbutton"` and keyboard event handlers for arrow keys. [4.1.2]
- [ ] Every spinbutton has an accessible name — from a visible `<label>`, `aria-labelledby`, or `aria-label`. [3.3.2, 4.1.2]
- [ ] `aria-valuenow` is present and updated to reflect the current value. [4.1.2]
- [ ] `aria-valuemin` and `aria-valuemax` are set when minimum and maximum boundaries exist. [4.1.2]
- [ ] `aria-valuetext` is provided when the numeric value alone is not meaningful (e.g., month names, ordinals). [4.1.2]
- [ ] Increment/decrement buttons, when present, have accessible names describing their action and context (e.g., "Increase quantity"). [4.1.2]
- [ ] If increment/decrement buttons are removed from the tab sequence (`tabindex="-1"`), arrow keys provide equivalent functionality. If buttons remain in the tab order, they are still properly labeled and operable. [2.1.1, 2.4.3]
- [ ] No interactive elements are nested inside the spinbutton text field. [1.3.1]
- [ ] `tabindex` is `0` or `-1`, never a positive integer. [2.4.3]
- [ ] Error messages are associated with the spinbutton via `aria-errormessage` when `aria-invalid="true"` is set. [3.3.1]

### States
- [ ] `aria-disabled="true"` is applied to the spinbutton when it is unavailable. [4.1.2]
- [ ] `aria-disabled="true"` is applied to increment/decrement buttons when the value reaches the minimum or maximum boundary. [4.1.2]
- [ ] `aria-invalid="true"` is set when the current value is outside the allowed range. [3.3.1]
- [ ] `aria-required="true"` is set when the field is required, with a visible required indicator. [3.3.2]
- [ ] Programmatic state (`aria-valuenow`, `aria-disabled`, `aria-invalid`) matches the visual state at all times. [4.1.2]

### Keyboard
- [ ] Spinbutton is focusable via Tab. [2.1.1, 2.4.3]
- [ ] Up Arrow increases the value; Down Arrow decreases the value. [2.1.1]
- [ ] Home sets the value to the minimum; End sets the value to the maximum (when boundaries exist). [2.1.1]
- [ ] If direct text editing is supported, standard text editing keys function as expected. [2.1.1]
- [ ] Focus remains on the spinbutton text field during increment/decrement operations. [2.4.3]

### Visual
- [ ] Displayed value and label text meet 4.5:1 contrast ratio against the background (3:1 for large text). [1.4.3]
- [ ] Spinbutton boundary and increment/decrement button boundaries meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focus outline is not removed without replacement. [2.4.7]
- [ ] The focus indicator provides a 3:1 contrast ratio with surrounding content. [1.4.11]
- [ ] Invalid, disabled, focused, and hover states are distinguishable by more than color alone. [1.4.1]
- [ ] Touch target for the spinbutton and any buttons is at least 24x24px. [2.5.8]

---

## Design Pattern References
- https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/
- https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/examples/quantity-spinbutton/

## WCAG 2.2 References
- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html

## WAI-ARIA References
- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#spinbutton
- https://www.w3.org/TR/wai-aria/#aria-valuenow
- https://www.w3.org/TR/wai-aria/#aria-valuemin
- https://www.w3.org/TR/wai-aria/#aria-valuemax
- https://www.w3.org/TR/wai-aria/#aria-valuetext
- https://www.w3.org/TR/wai-aria/#aria-disabled
- https://www.w3.org/TR/wai-aria/#aria-invalid
- https://www.w3.org/TR/wai-aria/#aria-required
- https://www.w3.org/TR/wai-aria/#aria-readonly
- https://www.w3.org/TR/wai-aria/#aria-errormessage
- https://www.w3.org/TR/wai-aria/#aria-controls
- https://www.w3.org/TR/wai-aria/#aria-describedby
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-labelledby
