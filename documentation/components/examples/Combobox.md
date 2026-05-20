# Combobox — Code Examples

Canonical good and bad HTML code examples for the Combobox component. See [`../Combobox.md`](../Combobox.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

**How to read this file:** **Good Examples** show recommended patterns; **Bad Examples** show common mistakes and what to avoid.

---

## Good Examples

**Native `<input>` with `<datalist>` (recommended for simple autocomplete)**

The simplest accessible autocomplete implementation uses a native `<input>` paired with a `<datalist>`. No custom ARIA or keyboard scripting is required. This pattern provides the broadest AT support for desktop use cases, though mobile support varies by browser and platform.

```html
<label for="favorite-nato">
  What's your favorite NATO letter?
</label>
<input id="favorite-nato"
       type="text"
       list="nato-letters">
<datalist id="nato-letters">
  <option value="Alpha">
  <option value="Bravo">
  <option value="Charlie">
  <option value="Delta">
  <option value="Echo">
</datalist>
```

**Editable combobox with list autocomplete**

A custom editable combobox with full ARIA markup. `role="combobox"` is applied to the `<input>`, `aria-controls` links it to the `<ul role="listbox">`, and `aria-activedescendant` identifies the currently focused option while DOM focus stays on the input. `aria-expanded` is updated to `true` when the popup opens and `false` when it closes. The optional trigger button has `tabindex="-1"` to keep it out of the tab sequence.

```html
<label for="state-input">State</label>
<div class="combobox-wrapper">
  <input
    type="text"
    id="state-input"
    role="combobox"
    aria-autocomplete="list"
    aria-controls="state-listbox"
    aria-expanded="false"
    aria-activedescendant="">
  <button tabindex="-1" aria-hidden="true">▼</button>
</div>
<ul id="state-listbox" role="listbox" aria-label="States" hidden>
  <li role="option" id="opt-al" aria-selected="false">Alabama</li>
  <li role="option" id="opt-ak" aria-selected="false">Alaska</li>
  <li role="option" id="opt-az" aria-selected="false">Arizona</li>
</ul>
```

**Select-only combobox**

A select-only combobox that accepts no text input, using a `<div>` with `role="combobox"` and `tabindex="0"`. `aria-labelledby` references the visible label. `aria-activedescendant` identifies the visually focused option while DOM focus remains on the combobox element. `aria-autocomplete` is omitted because no text input is accepted.

```html
<p id="fruit-label">Favorite Fruit</p>
<div
  role="combobox"
  tabindex="0"
  aria-labelledby="fruit-label"
  aria-controls="fruit-listbox"
  aria-expanded="false"
  aria-activedescendant="opt-apple">
  Apple
</div>
<ul id="fruit-listbox" role="listbox" hidden>
  <li role="option" id="opt-apple" aria-selected="true">Apple</li>
  <li role="option" id="opt-banana" aria-selected="false">Banana</li>
  <li role="option" id="opt-cherry" aria-selected="false">Cherry</li>
</ul>
```

---

## Bad Examples

**Missing `aria-expanded` on the combobox**

Without `aria-expanded`, assistive technologies cannot announce whether the popup is open or closed. Screen reader users have no programmatic indication that the combobox is expandable or what its current state is.

```html
<!-- ❌ No aria-expanded — AT cannot announce open/closed state -->
<input
  type="text"
  id="state"
  role="combobox"
  aria-controls="state-listbox"
  aria-autocomplete="list">
<ul id="state-listbox" role="listbox">
  <li role="option" id="opt-al" aria-selected="false">Alabama</li>
  <li role="option" id="opt-ak" aria-selected="false">Alaska</li>
</ul>
```

**Using `role="menu"` for the popup**

Using `role="menu"` instead of `role="listbox"` for the popup causes screen readers to announce incorrect semantics and expect the keyboard interaction model of the Menu pattern — which uses `menuitem` children and arrow-key navigation without value selection. A combobox popup that presents selectable values must use `role="listbox"` with `role="option"` children.

```html
<!-- ❌ role="menu" with aria-haspopup="menu" — wrong pattern for a value-selection popup -->
<input
  type="text"
  id="color"
  role="combobox"
  aria-haspopup="menu"
  aria-controls="color-menu"
  aria-expanded="false">
<ul id="color-menu" role="menu">
  <li role="menuitem">Red</li>
  <li role="menuitem">Green</li>
  <li role="menuitem">Blue</li>
</ul>
```

**`aria-haspopup="true"` when the popup is a listbox**

The value `true` for `aria-haspopup` is equivalent to `menu`, not `listbox`. When the popup is a listbox, `aria-haspopup` should be omitted (the implicit default is `listbox`) or explicitly set to `"listbox"`. Setting it to `true` misidentifies the popup type to assistive technologies, which may apply the wrong keyboard interaction model.

```html
<!-- ❌ aria-haspopup="true" implies menu, not listbox -->
<input
  type="text"
  id="country"
  role="combobox"
  aria-haspopup="true"
  aria-controls="country-listbox"
  aria-expanded="false">
<ul id="country-listbox" role="listbox">
  <li role="option" id="opt-us" aria-selected="false">United States</li>
  <li role="option" id="opt-ca" aria-selected="false">Canada</li>
</ul>
```

Additional antipatterns to watch for:
- Using `aria-owns` instead of `aria-controls` — `aria-controls` is the recommended attribute in current implementations; `aria-owns` is a legacy pattern from ARIA 1.0.
- Including the trigger button (open/close icon) as a focusable tab stop — it must have `tabindex="-1"` to remain outside the tab sequence.
- Nesting the trigger button inside the element with `role="combobox"` — the trigger must not be a descendant of the combobox element.
- Using `aria-hidden="true"` as the sole method for hiding the collapsed popup — use `display: none`, `visibility: hidden`, or the `hidden` attribute instead, as `aria-hidden` alone does not prevent keyboard users from reaching focusable content inside the collapsed popup.
