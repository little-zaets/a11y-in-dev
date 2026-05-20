# Spinbutton — Code Examples

Canonical good and bad HTML code examples for the Spinbutton component. See [`../Spinbutton.md`](../Spinbutton.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

## Good Examples

**Native HTML number input (recommended)**

The native `<input type="number">` provides built-in spinbutton semantics, keyboard support (arrow keys to increment/decrement), and value constraints (`min`, `max`, `step`) with no extra ARIA required.

```html
<label for="qty">Quantity</label>
<input type="number" id="qty" min="1" max="10" value="1">
```

**Custom spinbutton with increment/decrement buttons**

A custom spinbutton using `role="spinbutton"` on a text input, with separate buttons for incrementing and decrementing. Buttons are removed from the tab order (`tabindex="-1"`) since arrow keys provide the same functionality. An `aria-live="polite"` region announces value changes.

```html
<div>
  <label for="stepper">Quantity</label>
  <div class="stepper">
    <button aria-label="Decrease Quantity"
            aria-controls="stepper"
            tabindex="-1"
            aria-disabled="true">
      <span aria-hidden="true">−</span>
    </button>
    <input type="text"
           id="stepper"
           role="spinbutton"
           aria-valuenow="1"
           aria-valuemin="1"
           aria-valuemax="10">
    <button aria-label="Increase Quantity"
            aria-controls="stepper"
            tabindex="-1">
      <span aria-hidden="true">+</span>
    </button>
  </div>
  <div aria-live="polite" class="visually-hidden"
       id="stepper-status"></div>
</div>
```

**Spinbutton with `aria-valuetext` for human-friendly values**

When the numeric value alone is not meaningful, `aria-valuetext` provides a string that assistive technologies announce instead of the number. In this example, month "1" is announced as "January."

```html
<label for="month">Month</label>
<input type="text"
       id="month"
       role="spinbutton"
       aria-valuenow="1"
       aria-valuemin="1"
       aria-valuemax="12"
       aria-valuetext="January">
```

**Grouped spinbuttons for a date picker**

When multiple spinbuttons represent parts of a single concept (e.g., a date), wrap them in a `role="group"` container with a label describing the group purpose. Each spinbutton has its own distinct accessible name.

```html
<div role="group" aria-labelledby="date-label date-value">
  <span id="date-label">Choose a Date</span>
  <span id="date-value" class="visually-hidden">June 30, 2025</span>

  <input type="text" role="spinbutton"
         aria-label="Month"
         aria-valuenow="6"
         aria-valuemin="1"
         aria-valuemax="12"
         aria-valuetext="June">

  <input type="text" role="spinbutton"
         aria-label="Day"
         aria-valuenow="30"
         aria-valuemin="1"
         aria-valuemax="30"
         aria-valuetext="thirtieth">

  <input type="text" role="spinbutton"
         aria-label="Year"
         aria-valuenow="2025"
         aria-valuemin="2020"
         aria-valuemax="2035">
</div>
```

## Bad Examples

**Missing `role` and value attributes on a custom spinbutton**

A `<div>` with increment/decrement buttons but no `role="spinbutton"`, no `aria-valuenow`, and no keyboard handling. Assistive technology cannot identify this as a spinbutton or determine its current value.

```html
<!-- ❌ No role, no value attributes, no keyboard support -->
<div class="spinner">
  <button onclick="decrease()">−</button>
  <span id="value">5</span>
  <button onclick="increase()">+</button>
</div>
```

**No accessible name on the spinbutton**

A spinbutton without a label. Assistive technology users cannot determine what value the spinbutton controls.

```html
<!-- ❌ No label or aria-label -->
<input type="number" min="1" max="10" value="1">
```

**Increment/decrement buttons in the tab order**

Placing increment/decrement buttons in the tab order alongside the spinbutton creates unnecessary tab stops. Arrow keys already provide the same functionality. Removing the buttons from the tab sequence streamlines keyboard navigation.

```html
<!-- ❌ Buttons pollute the tab order -->
<button aria-label="Decrease">−</button>
<input type="text" role="spinbutton"
       aria-valuenow="5" aria-valuemin="0" aria-valuemax="10">
<button aria-label="Increase">+</button>
```

**No `aria-disabled` on buttons at min/max boundaries**

When the spinbutton value reaches its minimum or maximum, the corresponding button should be marked `aria-disabled="true"` so assistive technology users know it is inactive. Without this, users receive no feedback that the button will have no effect.

```html
<!-- ❌ Value is at minimum (1) but decrease button is not disabled -->
<button aria-label="Decrease" tabindex="-1">−</button>
<input type="text" role="spinbutton"
       aria-valuenow="1" aria-valuemin="1" aria-valuemax="10">
```

**No error indication when value is out of range**

When a user types a value outside the allowed range, the spinbutton must indicate the error with `aria-invalid="true"` and an associated error message via `aria-errormessage`. Without these, assistive technology users are unaware the value is invalid.

```html
<!-- ❌ Value exceeds max but no invalid state or error message -->
<input type="text" role="spinbutton"
       aria-valuenow="15" aria-valuemin="1" aria-valuemax="10">
```
