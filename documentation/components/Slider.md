# Slider

## Overview

**Type:** Standalone widget
**Interaction Models:** Input
**Equivalent HTML element:** `<input type="range">`

A slider is an input control for choosing a value from a bounded range. It usually presents a thumb that moves along a track to represent the current value.

### When to Use

- To let users choose a value from a known minimum and maximum.
- To adjust approximate values where the position within the range is meaningful, such as volume, brightness, or percentage.
- To present a compact value picker when direct text entry is not the primary task.

### When Not to Use

- **Do not use a single-thumb slider for selecting a range with two or more related values.** Use the multi-thumb slider pattern instead.
- Do not use a slider when users need to enter an exact value quickly. Use a spinbutton or text input instead.
- Do not use a slider when the possible values are unordered choices. Use radios, a listbox, or a select control instead.

### Slider vs. Spinbutton

A slider and a spinbutton both set a value in a range. Use a slider when spatial position and approximate adjustment are helpful. Use a spinbutton when precise numeric entry or direct text editing is more important.

### Slider vs. Multi-Thumb Slider

A single-thumb slider sets one value. A multi-thumb slider has two or more thumbs, often to set a lower and upper bound. Multi-thumb sliders require additional rules for thumb focus order and dependent minimum or maximum values.

### Contained Components

This component is atomic. The operable element is the native range input or the custom slider thumb.

## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (role, properties, states) → **Accessible Name** (labeling and value text) → **Keyboard** (keys and value changes) → **Color and Contrast** → **Code Examples** → **Checklist**.

### Core Rules

- Semantic Markup: Use a native `<input type="range">` when it meets the design and interaction requirements. If a custom element is used, the focusable control must expose `role="slider"`.
- Keyboard Accessibility: The slider must be focusable and operable with the arrow keys. Home, End, Page Up, and Page Down follow the slider keyboard model described below.
- State: Programmatic state must match visual state at all times. The exposed current value must update whenever the visible slider value changes.
- Accessible Name: The slider must have an accessible name that identifies what value it controls.
- Range Values: The slider must expose its current value, minimum value, and maximum value programmatically.
- Value Text: If the numeric value is not understandable on its own, the slider must provide user-friendly value text.
- Orientation: A vertical custom slider must expose vertical orientation. Horizontal orientation is the default.
- Pointer Alternatives: When a custom slider uses dragging or swipe gestures to change value, it must provide a single-pointer alternative that does not require dragging, unless a WCAG exception applies.
- Touch Assistive Technology: Custom sliders should be tested with touch-based assistive technologies before production use when touch is a primary input method.
- Visible Focus Indicator: The focused slider control must show a visible focus indicator.
- Color Contrast: Slider labels, values, thumbs, tracks, and focus indicators must meet the applicable contrast requirements.
- Sufficient Target Size: The slider thumb and any pointer-operated controls must meet the minimum pointer target size or spacing exception.

### ARIA Roles, States, and Properties

#### Role

- **`slider`** - The focusable control that changes the value has role `slider`. Native `<input type="range">` exposes range-slider semantics without an explicit ARIA role; custom elements require `role="slider"`.

#### Properties

- **Accessible name** - The slider must have an accessible name. Use a visible `<label>` for a native range input. For a custom slider, use `aria-labelledby` when a visible label exists or `aria-label` when no visible label is available.
- **`aria-valuenow`** - Set to a decimal value representing the current slider value. The value must remain within the range defined by the minimum and maximum values.
- **`aria-valuemin`** - Set to a decimal value representing the minimum allowed value.
- **`aria-valuemax`** - Set to a decimal value representing the maximum allowed value.
- **`aria-valuetext`** - Set when the value of `aria-valuenow` is not user-friendly or cannot be understood as a number alone.
- **`aria-orientation="vertical"`** - Set on vertical custom sliders. The default orientation for a slider is horizontal.

#### States

- **Disabled state** - No slider-specific ARIA state is required for the enabled case. If a custom slider uses `aria-disabled="true"`, the programmatic disabled state must match the visual disabled state.

### Accessible Name

This section expands the **Accessible name** bullet under **Properties** above: visible labels, `aria-labelledby`, `aria-label`, label-in-name requirements, and user-friendly value text.

- **Visible `<label>`** is the default naming pattern for a native `<input type="range">`; associate the label with the input using `for` and `id`.
- **`aria-labelledby`** references visible text that names a custom slider. Use it when a visible label is present.
- **`aria-label`** provides a direct name when no visible label is available.
- **Label in name** applies when visible text labels the slider: the accessible name must contain the visible text.
- **Value text** must be provided with `aria-valuetext` when the numeric value does not communicate the meaning of the current setting.
- **Duplicate visual values** that only repeat the programmatic slider value may be hidden from assistive technologies with `aria-hidden="true"` to avoid redundant output.

### Keyboard Interaction

| Key | Behavior |
|-----|----------|
| **Right Arrow** | Increases the slider value by one step. |
| **Up Arrow** | Increases the slider value by one step. |
| **Left Arrow** | Decreases the slider value by one step. |
| **Down Arrow** | Decreases the slider value by one step. |
| **Home** | Sets the slider to the first allowed value in its range. |
| **End** | Sets the slider to the last allowed value in its range. |
| **Page Up** | Optionally increases the slider value by an amount larger than the step change made by Up Arrow. |
| **Page Down** | Optionally decreases the slider value by an amount larger than the step change made by Down Arrow. |

Focus is placed on the slider control, usually the thumb for a custom slider. In some contexts, reversing the arrow-key direction can be more intuitive, such as when the visual scale is reversed.

### Color and Contrast

- **Text contrast:** Slider labels, visible numeric values, and value text must meet a minimum 4.5:1 contrast ratio against the background (WCAG 1.4.3). Large text requires 3:1.
- **Non-text contrast:** The slider thumb, track, value boundary, and other meaningful graphical indicators must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Focus indicator contrast:** The slider focus indicator must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate state.** Current value, focus, hover, invalid, and disabled states must be distinguishable by more than color alone when visually indicated (WCAG 1.4.1).
- **Disabled state contrast:** Disabled slider controls are exempt from contrast requirements.

### Code Examples

Canonical good and bad HTML code examples for the Slider component live in a separate file: [`./examples/Slider.md`](./examples/Slider.md).

## Checklist

### Markup

- [ ] The slider uses a native `<input type="range">`, or the custom focusable control has `role="slider"`. [4.1.2]
- [ ] The slider has an accessible name from a visible `<label>`, `aria-labelledby`, or `aria-label`. [3.3.2, 4.1.2]
- [ ] If visible label text is used, the accessible name contains the visible label text. [2.5.3]
- [ ] Custom sliders expose `aria-valuenow`, `aria-valuemin`, and `aria-valuemax` as decimal values. [4.1.2]
- [ ] `aria-valuenow` stays within the defined minimum and maximum range. [4.1.2]
- [ ] `aria-valuetext` is provided when the numeric value alone is not understandable. [4.1.2]
- [ ] Vertical custom sliders set `aria-orientation="vertical"`. [4.1.2]
- [ ] Duplicate visual value displays are hidden from assistive technologies when they only repeat the programmatic value. [1.3.1]

### States

- [ ] Programmatic value state matches the visible slider value whenever the value changes. [4.1.2]
- [ ] If `aria-disabled="true"` is used on a custom slider, it matches the visual disabled state. [4.1.2]

### Keyboard

- [ ] The slider control is reachable in the natural page tab sequence. [2.1.1, 2.4.3]
- [ ] Right Arrow and Up Arrow increase the value by one step. [2.1.1]
- [ ] Left Arrow and Down Arrow decrease the value by one step. [2.1.1]
- [ ] Home sets the slider to the first allowed value in the range. [2.1.1]
- [ ] End sets the slider to the last allowed value in the range. [2.1.1]
- [ ] Page Up and Page Down, when implemented, change the value by a larger step than the arrow keys. [2.1.1]
- [ ] Focus remains on the slider control while the value changes. [2.4.3]
- [ ] Custom sliders that use dragging or swipe gestures provide a single-pointer alternative that does not require dragging, unless a WCAG exception applies. [2.5.1, 2.5.7]

### Visual

- [ ] Slider labels and visible value text meet 4.5:1 contrast ratio against the background (3:1 for large text). [1.4.3]
- [ ] Slider thumbs, tracks, value boundaries, and meaningful graphical indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focus indicators are visible and not removed without replacement. [2.4.7]
- [ ] Focus indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Slider states are not communicated by color alone. [1.4.1]
- [ ] Slider thumbs and pointer-operated controls meet the 24 x 24 CSS pixel minimum target size or spacing exception. [2.5.8]

---

## Design Pattern References

- https://www.w3.org/WAI/ARIA/apg/patterns/slider/
- https://www.w3.org/WAI/ARIA/apg/patterns/slider/examples/slider-color-viewer/
- https://www.w3.org/WAI/ARIA/apg/patterns/slider/examples/slider-temperature/

## WCAG 2.2 References

- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html
- https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
- https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html
- https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References

- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#slider
- https://www.w3.org/TR/wai-aria/#aria-valuenow
- https://www.w3.org/TR/wai-aria/#aria-valuemin
- https://www.w3.org/TR/wai-aria/#aria-valuemax
- https://www.w3.org/TR/wai-aria/#aria-valuetext
- https://www.w3.org/TR/wai-aria/#aria-orientation
- https://www.w3.org/TR/wai-aria/#aria-disabled
- https://www.w3.org/TR/wai-aria/#aria-hidden
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-labelledby
