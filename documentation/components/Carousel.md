# Carousel

## Overview

**Type:** Composite container
**Interaction Models:** Action, Single Select
**Equivalent HTML element:** None

A carousel is a multi-slide component that shows one slide, or a small subset of slides, from a larger set. Users can move to the next or previous slide, and some carousels also provide slide picker controls for jumping directly to a specific slide.

Carousels are complex and easy to make inaccessible. Prefer a simpler presentation such as a list or set of sections when users need to scan, compare, or read all content. See the Accessibility section for the required rotation controls, labeling, keyboard behavior, and live-region behavior when a carousel is used.

### When to Use
- To present a small set of related slides where one slide at a time is the intended experience.
- To let users browse promotional, visual, testimonial, or feature content without leaving the current page.
- To preserve limited screen space when the carousel content is supplementary rather than essential to completing a task.
- To offer direct slide selection when users need to jump to a specific item in a known set.

### When Not to Use
- **Do not use a carousel when users need to compare multiple items at the same time.** Use a list, grid, cards, or sections instead.
- Do not use a carousel for required information that users must notice or read.
- Do not use a carousel when slide order is a step-by-step process. Use a wizard or multi-step form instead.
- Do not use a carousel only to hide content density problems. Rework the content structure instead.
- Do not use automatic rotation unless the product requirement is explicit and the Accessibility section requirements can be met.

### Carousel vs. Tabs

Tabs switch between related panels and keep the tablist as the primary control. A carousel rotates through a set of slides and needs controls that let users change the displayed slide; those controls may be previous/next buttons, slide pickers implemented as tabs or buttons, or both. When slide picker controls are tabs, those controls and their panels must follow the Tabs pattern in addition to the carousel rules.

### Carousel vs. List

A list exposes all items in normal reading order. A carousel shows only a subset of items at a time and requires controls to reveal the rest. Use a list when the item set is short, when all items are important, or when users need to scan the entire collection quickly.

### Contained Components

This component is a composite container.

- **Carousel container** - wrapper for the controls and slides (`role="region"` or `role="group"` with `aria-roledescription="carousel"`).
- **Rotation control** - optional button that starts and stops automatic rotation (`<button>` or `role="button"`).
- **Next and previous controls** - buttons that display the next or previous slide (`<button>` or `role="button"`).
- **Slide set** - wrapper around the slide elements; may use `aria-live` to announce user-requested slide changes.
- **Slide** - one content container in the carousel (`role="group"` with `aria-roledescription="slide"`, or `role="tabpanel"` in a tabbed carousel).
- **Slide picker controls** - optional controls for direct slide selection, implemented as either a Tabs pattern (`role="tablist"` + `role="tab"` + `role="tabpanel"`) or as a named group of buttons.

## Accessibility

Subsections follow this order: **Core Rules** (summary) -> **ARIA** (carousel container, controls, slide set, slide, and slide picker controls, each split into role, properties, states) -> **Accessible Name** (container, controls, slides, and pickers) -> **Keyboard** (carousel controls and optional slide picker controls) -> **Color and Contrast** -> **Code Examples** -> **Checklist**.

### Core Rules
- Prefer No Auto-Rotation: magentaA11y recommends avoiding auto-advancing carousels; APG permits automatic rotation only when users can stop and restart it. For this repository, prefer a non-rotating carousel. If automatic rotation exists, it must meet every auto-rotation rule below.
- Rotation Control: If slides rotate automatically, provide a visible rotation control button that stops and restarts rotation.
- Pause on Focus and Hover: If slides rotate automatically, rotation must stop when keyboard focus enters the carousel and while the mouse hovers over carousel content. After rotation stops because focus entered the carousel, it must not resume unless the user activates the rotation control. A pause-on-focus or pause-on-hover mechanism does not replace the required rotation control.
- Reduced Motion: If the user has chosen reduced motion or disabled animations in operating system settings, automatic rotation must be paused on load and motion transitions must be disabled.
- Keyboard Accessibility: Carousel controls must be reachable and operable by keyboard. Native buttons are recommended for rotation, previous, next, and grouped slide picker controls.
- Focus Management: Activating rotation, next, or previous controls must not move focus away from the activated control.
- State: Programmatic state must match visual state at all times.
- Structure: The carousel container must include both controls and slides and must expose a clear accessible name.
- Slide Position: Each slide must expose a meaningful accessible name. If a unique slide name is not available, position and set size may be used, such as "3 of 10".
- Live Region Behavior: If a slide set is a live region, use `aria-live="off"` while automatic rotation is running and `aria-live="polite"` when automatic rotation is stopped.
- Visible Focus Indicator: Focus must be clearly visible on every carousel control and on any interactive content inside a slide.
- Color Contrast: Text, controls, captions, icons, state indicators, and focus indicators must meet contrast requirements, especially when placed over images.
- Sufficient Target Size: Carousel controls and slide picker controls must meet a minimum touch target size of 24x24px.

### ARIA Roles, States, and Properties

#### Carousel container: `role="region"` / `role="group"`

##### Role

- **`region` / `group`** - The carousel container has either `role="region"` or `role="group"`. Use `region` only when the carousel is important enough to be a landmark; otherwise use `group`. A named `<section>` has an implicit `region` role.

##### Properties

- **Accessible name** - If the carousel has a visible label, use `aria-labelledby` on the container and reference the visible label. If no visible label exists, use `aria-label`. Because `aria-roledescription="carousel"` is present, the accessible name should not include the word "carousel".
- **`aria-roledescription="carousel"`** - Set on the carousel container so assistive technologies can present the container as a carousel rather than only as a region or group. Localize the value to the page language.

##### States

- No carousel-specific states apply to the carousel container.

#### Rotation, next, and previous controls: `<button>` / `role="button"`

##### Role

- **`button`** - Rotation, next, and previous controls are native `<button>` elements when possible. Custom controls must implement the button pattern.

##### Properties

- **Accessible name** - Every control has a clear accessible name that describes the action it performs.
- **Rotation control name** - The rotation control label changes to the next action: for example, use "Stop slide rotation" while slides are rotating and "Start slide rotation" while rotation is stopped.
- **`aria-controls`** - A control may reference the slide set it controls with `aria-controls`.

##### States

- **No `aria-pressed` on rotation control** - The APG carousel pattern does not specify `aria-pressed` for the rotation control because the changing accessible name communicates the action.

#### Slide set: live region container

##### Role

- No role is required for the slide set wrapper.

##### Properties

- **`aria-atomic="false"`** - If the slide set is a live region, `aria-atomic="false"` may be used so assistive technologies do not have to announce the whole set for each change.
- **`aria-live="off"`** - Use when slides are automatically rotating so slide changes do not repeatedly interrupt screen reader users.
- **`aria-live="polite"`** - Use when slides are not automatically rotating so user-requested next, previous, or picker actions can announce the newly displayed slide at the next available opportunity.

##### States

- No additional states apply to the slide set wrapper.

#### Slide: `role="group"` / `role="tabpanel"`

##### Role

- **`group`** - In a basic or grouped carousel, each slide container has `role="group"`.
- **`tabpanel`** - In a tabbed carousel, each slide container has `role="tabpanel"` instead of `group`, following the Tabs pattern.

##### Properties

- **`aria-roledescription="slide"`** - For slides with `role="group"`, set `aria-roledescription="slide"`. APG tabbed carousel examples also use `aria-roledescription="slide"` on `tabpanel` slides. Localize the value to the page language.
- **Accessible name** - If a slide has a visible label, use `aria-labelledby`. Otherwise, use `aria-label`. Because `aria-roledescription="slide"` is present for grouped slides, the accessible name must not include the word "slide".
- **Position and set size fallback** - If unique slide names are not available, use a name like "3 of 10" for grouped slides. This is an APG carousel exception because `group` does not support `aria-posinset` or `aria-setsize`.

##### States

- **Hidden inactive slides** - Slides that are not displayed must be hidden from both visual presentation and the accessibility tree. Do not leave inactive slide content only off-screen where it can still be read unexpectedly.

#### Slide picker controls: `role="tablist"` / `role="group"`

##### Role

- **`tablist` / `tab` / `tabpanel`** - A tabbed carousel uses the Tabs pattern for slide picker controls. Each picker is a `tab`, the picker set is a `tablist`, and each slide is a `tabpanel`.
- **`group`** - A grouped carousel may place picker buttons in a `role="group"` container. This style creates one tab stop per picker button and is the least friendly carousel picker style for keyboard users.
- **`button`** - Grouped picker controls are native `<button>` elements when possible, or custom controls that implement the button pattern.

##### Properties

- **Tablist accessible name** - A tabbed carousel's `tablist` has an accessible name, such as "Choose slide to display".
- **Tab accessible name** - Each tab name indicates which slide it displays. A unique slide name is preferred; a slide number is acceptable when no unique name is available.
- **Grouped picker group name** - A grouped picker container has an accessible name, such as "Choose slide to display".
- **Grouped picker button name** - Each grouped picker button's accessible name matches the slide it displays. One technique is to use `aria-labelledby` referencing the slide container.
- **`aria-controls`** - In a tabbed carousel, each tab references its associated `tabpanel`.

##### States

- **`aria-selected`** - In a tabbed carousel, the active tab has `aria-selected="true"` and inactive tabs have `aria-selected="false"`.
- **`tabindex="-1"`** - In a tabbed carousel, inactive tabs are removed from the page tab sequence so only the selected tab is tabbable.
- **`aria-disabled="true"`** - In a grouped carousel, the picker button for the currently displayed slide has `aria-disabled="true"` and remains in the page tab sequence.

### Accessible Name

This section expands the **Accessible name** and related bullets for the **Carousel container**, **Rotation, next, and previous controls**, **Slide**, and **Slide picker controls** in the ARIA section above: visible labels, `aria-labelledby`, `aria-label`, dynamic button labels, slide position labels, and picker labels.

#### Carousel container

- **`aria-labelledby`** references a visible heading or label that names the carousel. Use this when visible text names the carousel.
- **`aria-label`** provides a direct name when no visible label exists.
- **Omit the component type** from the accessible name because `aria-roledescription="carousel"` already communicates it.

#### Rotation, next, and previous controls

- **Text content** is the preferred accessible name source for visible button labels.
- **`aria-label`** may name icon-only buttons or controls whose visible symbol is not descriptive.
- **Rotation control labels** describe the next action and change when rotation state changes. Do not use a constant label like "Pause" if the button later starts rotation.
- **Previous and next labels** identify the slide movement, such as "Previous slide" and "Next slide".

#### Slide

- **`aria-labelledby`** references a visible slide title or caption when one exists.
- **`aria-label`** provides a direct name when the slide has no visible label.
- **Position labels** such as "2 of 5" are acceptable when unique slide names are not available for grouped slides.
- **Do not include the word "slide"** in grouped slide names when `aria-roledescription="slide"` is present.

#### Slide picker controls

- **Tabbed picker names** identify the slide each tab displays, using a unique slide name when available or a slide number when names are unavailable.
- **Grouped picker button names** match the target slide's name or reference the slide with `aria-labelledby`.
- **Picker group names** describe the purpose of the controls, such as "Choose slide to display".

### Keyboard Interaction

#### Carousel controls

| Key | Behavior |
|-----|----------|
| **Tab** | Moves focus through the interactive elements of the carousel according to the page tab sequence. If a rotation control exists, it is the first focusable element inside the carousel. |
| **Shift + Tab** | Moves focus backward through the interactive elements of the carousel according to the page tab sequence. |
| **Enter** | Activates the focused button. Rotation, next, and previous controls do not move focus after activation. |
| **Space** | Activates the focused button. Rotation, next, and previous controls do not move focus after activation. |

If automatic rotation is available, focus entering the carousel stops rotation. After this focus-triggered stop, rotation remains stopped until the user activates the rotation control.

#### Tabbed slide picker controls

| Key | Behavior |
|-----|----------|
| **Tab** | Moves focus into or out of the tablist according to the Tabs pattern. |
| **Right Arrow** | Moves focus to the next tab and shows its associated slide. If focus is on the last tab, moves focus to the first tab. |
| **Left Arrow** | Moves focus to the previous tab and shows its associated slide. If focus is on the first tab, moves focus to the last tab. |
| **Home** | Moves focus to the first tab and shows the first slide. |
| **End** | Moves focus to the last tab and shows the last slide. |

#### Grouped slide picker controls

| Key | Behavior |
|-----|----------|
| **Tab** | Moves focus to each picker button in page tab order. |
| **Enter** | Activates the focused picker button and displays the associated slide. |
| **Space** | Activates the focused picker button and displays the associated slide. |

Grouped picker controls create more tab stops than tabbed picker controls. Prefer tabbed pickers when direct slide selection is required.

### Color and Contrast

- **Text contrast:** Slide text, captions, button labels, and any visible picker labels must meet a minimum 4.5:1 contrast ratio against their background (WCAG 1.4.3). Large text (18px+ or 14px+ bold) requires 3:1.
- **Non-text contrast:** Button boundaries, icons, picker dots, selected indicators, disabled indicators, and other graphical objects that convey controls or state must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Focus indicator contrast:** The focus indicator for every carousel control and interactive slide element must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate state.** Current slide, selected picker, paused/playing state, hover, focus, and disabled states must be distinguishable through a non-color cue such as text, icon, shape, border, or position (WCAG 1.4.1).
- **Controls over images:** Controls and captions placed over images must maintain contrast across all slide images. A solid or sufficiently opaque background behind controls and captions is safer than placing text directly on changing imagery.
- **Disabled state contrast:** Disabled controls are exempt from contrast requirements, but disabled/current picker controls must remain visually recognizable.

### Code Examples

Canonical good and bad HTML code examples for the Carousel component live in a separate file: [`./Examples/Carousel.md`](./Examples/Carousel.md).

## Checklist

### Markup
- [ ] The carousel container is a named `<section>` or uses explicit `role="region"` or `role="group"`, and has `aria-roledescription="carousel"`. [1.3.1, 4.1.2]
- [ ] The carousel container has an accessible name via `aria-labelledby` or `aria-label`, and the name does not include the word "carousel". [1.3.1, 4.1.2]
- [ ] Rotation, next, previous, and grouped picker controls use native `<button>` elements or implement the button pattern. [2.1.1, 4.1.2]
- [ ] Next and previous controls are present unless direct slide picker controls provide equivalent navigation. [2.1.1, 2.5.1]
- [ ] Each grouped slide has `role="group"` and `aria-roledescription="slide"`. [1.3.1, 4.1.2]
- [ ] Each tabbed slide has `role="tabpanel"` and follows the Tabs pattern. [1.3.1, 4.1.2]
- [ ] Each slide has an accessible name from `aria-labelledby`, `aria-label`, or a position label such as "3 of 10". [1.3.1, 4.1.2]
- [ ] Inactive slides are hidden from both visual presentation and the accessibility tree. [1.3.1, 4.1.2]
- [ ] The slide set uses `aria-live="off"` during automatic rotation and `aria-live="polite"` when rotation is stopped if slide changes should be announced. [4.1.2]
- [ ] Tabbed slide picker controls use a named `tablist`, `tab` controls, `tabpanel` slides, `aria-selected`, `aria-controls`, and roving `tabindex`. [1.3.1, 4.1.2]
- [ ] Grouped slide picker controls are contained in a named `role="group"` and each picker button has an accessible name matching its target slide. [1.3.1, 4.1.2]

### States
- [ ] Programmatic state matches visual state for current slide, selected tab, disabled/current picker, live region mode, and rotation state. [4.1.2]
- [ ] If automatic rotation exists, a visible rotation control can stop and restart rotation, even when focus or hover also pauses rotation. [2.2.2, 4.1.2]
- [ ] If automatic rotation exists, rotation pauses when focus enters the carousel and does not resume unless the user activates the rotation control. [2.2.2]
- [ ] If automatic rotation exists, rotation pauses while the mouse hovers over carousel content. [2.2.2]
- [ ] If the user prefers reduced motion or disabled animations, automatic rotation is paused on load and motion transitions are disabled. [2.2.2]
- [ ] The rotation control accessible name changes to the action it will perform and does not use `aria-pressed`. [4.1.2]
- [ ] In grouped slide pickers, the current slide picker uses `aria-disabled="true"` instead of the native `disabled` attribute. [4.1.2]

### Keyboard
- [ ] Tab and Shift + Tab move through carousel controls according to the page tab sequence without custom scripting for Tab. [2.1.1, 2.4.3]
- [ ] If a rotation control exists, it is first in the carousel tab sequence before rotating content. [2.1.1, 2.4.3]
- [ ] Rotation, next, previous, and grouped picker buttons activate with Enter and Space. [2.1.1]
- [ ] Activating rotation, next, or previous controls does not move focus away from the activated control. [2.4.3]
- [ ] Tabbed slide picker controls implement Tabs keyboard behavior: arrow keys move between tabs, Home moves to the first tab, and End moves to the last tab. [2.1.1]
- [ ] Focus is not trapped inside the carousel or inside slide content. [2.1.2]
- [ ] Swipe or path-based slide gestures have button alternatives for previous, next, or direct slide selection. [2.5.1]

### Visual
- [ ] Slide text, captions, and visible control text meet 4.5:1 contrast ratio against the background (3:1 for large text). [1.4.3]
- [ ] Control boundaries, icons, picker dots, selected indicators, and disabled/current indicators meet 3:1 contrast ratio when they convey controls or state. [1.4.11]
- [ ] Current slide, selected picker, paused/playing state, hover, focus, and disabled states are distinguishable by more than color alone. [1.4.1]
- [ ] Focus outline is not removed without replacement. [2.4.7]
- [ ] The focus indicator provides a 3:1 contrast ratio with surrounding content. [1.4.11]
- [ ] Controls and captions over images retain required contrast for every slide image or use a stable background treatment. [1.4.3, 1.4.11]
- [ ] Carousel controls and slide picker controls are at least 24x24px. [2.5.8]
- [ ] Carousel content and controls reflow at 320 CSS px without loss of content or function, except where two-dimensional layout is essential. [1.4.10]

---

## Design Pattern References
- https://www.w3.org/WAI/ARIA/apg/patterns/carousel/
- https://www.w3.org/WAI/ARIA/apg/patterns/carousel/examples/carousel-1-prev-next/
- https://www.w3.org/WAI/ARIA/apg/patterns/carousel/examples/carousel-2-tablist/

## WCAG 2.2 References
- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References
- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#region
- https://www.w3.org/TR/wai-aria/#group
- https://www.w3.org/TR/wai-aria/#button
- https://www.w3.org/TR/wai-aria/#tablist
- https://www.w3.org/TR/wai-aria/#tab
- https://www.w3.org/TR/wai-aria/#tabpanel
- https://www.w3.org/TR/wai-aria/#aria-roledescription
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-labelledby
- https://www.w3.org/TR/wai-aria/#aria-controls
- https://www.w3.org/TR/wai-aria/#aria-live
- https://www.w3.org/TR/wai-aria/#aria-atomic
- https://www.w3.org/TR/wai-aria/#aria-selected
- https://www.w3.org/TR/wai-aria/#aria-disabled
