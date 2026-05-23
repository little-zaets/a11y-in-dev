# Slider — Code Examples

Canonical good and bad HTML code examples for the Slider component. See [`../Slider.md`](../Slider.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

## Good Examples

**Native HTML range input**

The native `<input type="range">` provides range input semantics, value constraints, and keyboard behavior without custom ARIA.

```html
<div class="range-group">
  <!-- Value display hidden from assistive tech to avoid repetition -->
  <span aria-hidden="true" class="range-value" id="cowbell-range-value">10</span>
  <div>
    <label for="cowbell-range">
      How much cowbell?
    </label>
    <input type="range"
      id="cowbell-range"
      name="cowbell"
      min="0"
      max="10"
      value="10"
      step="1">
  </div>
</div>
```

**Custom horizontal slider with keyboard support**

This custom slider places focus on the thumb, exposes role, name, and value, and updates `aria-valuenow` whenever keyboard or pointer input changes the value.

```html
<style>
  .slider-track {
    position: relative;
    width: 240px;
    height: 8px;
    margin: 24px 0;
    border: 1px solid #111827;
    background: #ffffff;
  }

  .slider-thumb {
    position: absolute;
    top: -9px;
    left: 50%;
    width: 24px;
    height: 24px;
    border: 2px solid #111827;
    background: #ffffff;
    transform: translateX(-50%);
  }

  .slider-thumb:focus {
    outline: 3px solid #005fcc;
    outline-offset: 3px;
  }
</style>

<div id="volume-label">Volume</div>
<div class="slider-track" id="volume-track">
  <div id="volume-slider"
       class="slider-thumb"
       role="slider"
       tabindex="0"
       aria-valuemin="0"
       aria-valuenow="50"
       aria-valuemax="100"
       aria-labelledby="volume-label">
  </div>
</div>

<script>
  const slider = document.getElementById('volume-slider');
  const track = document.getElementById('volume-track');
  const min = Number(slider.getAttribute('aria-valuemin'));
  const max = Number(slider.getAttribute('aria-valuemax'));
  const step = 1;

  function setValue(value) {
    const nextValue = Math.min(max, Math.max(min, value));
    const percent = ((nextValue - min) / (max - min)) * 100;
    slider.setAttribute('aria-valuenow', String(nextValue));
    slider.style.left = `${percent}%`;
  }

  slider.addEventListener('keydown', (event) => {
    const current = Number(slider.getAttribute('aria-valuenow'));
    let next = current;

    if (event.key === 'ArrowRight' || event.key === 'ArrowUp') {
      next = current + step;
    } else if (event.key === 'ArrowLeft' || event.key === 'ArrowDown') {
      next = current - step;
    } else if (event.key === 'Home') {
      next = min;
    } else if (event.key === 'End') {
      next = max;
    } else if (event.key === 'PageUp') {
      next = current + 10;
    } else if (event.key === 'PageDown') {
      next = current - 10;
    } else {
      return;
    }

    event.preventDefault();
    setValue(next);
  });

  track.addEventListener('click', (event) => {
    const rect = track.getBoundingClientRect();
    const percent = (event.clientX - rect.left) / rect.width;
    setValue(Math.round(min + percent * (max - min)));
    slider.focus();
  });
</script>
```

## Bad Examples

**Custom slider without slider semantics**

This control looks like a slider, but the focusable element has no slider role, no programmatic value, and no keyboard model.

```html
<div class="track">
  <div class="thumb" onclick="setVolume(event)"></div>
</div>
```

**Slider without an accessible name**

The slider exposes role and value, but it does not identify what value it controls.

```html
<div role="slider"
     tabindex="0"
     aria-valuemin="0"
     aria-valuenow="50"
     aria-valuemax="100">
</div>
```

**Visual value changes without updating `aria-valuenow`**

The thumb moves visually, but the programmatic value remains stale, so assistive technologies receive the wrong value.

```html
<div id="brightness-label">Brightness</div>
<div id="brightness-slider"
     role="slider"
     tabindex="0"
     aria-valuemin="0"
     aria-valuenow="50"
     aria-valuemax="100"
     aria-labelledby="brightness-label"
     style="left: 75%;">
</div>
```

**Vertical slider missing `aria-orientation`**

A custom vertical slider must expose vertical orientation. Without it, the default orientation is horizontal.

```html
<div id="temperature-label">Temperature</div>
<div role="slider"
     tabindex="0"
     aria-valuemin="0"
     aria-valuenow="25"
     aria-valuemax="100"
     aria-labelledby="temperature-label">
</div>
```

**Non-user-friendly value without `aria-valuetext`**

The numeric value maps to a word scale, but the slider does not expose the user-friendly value text.

```html
<div id="size-label">Shirt size</div>
<div role="slider"
     tabindex="0"
     aria-valuemin="1"
     aria-valuenow="2"
     aria-valuemax="3"
     aria-labelledby="size-label">
</div>
```
