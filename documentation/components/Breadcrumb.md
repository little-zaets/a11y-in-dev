# Breadcrumb

## Overview

**Type:** Landmark
**Interaction Models:** Navigation
**Equivalent HTML element:** `<nav>`

A breadcrumb is a navigation pattern that shows the user's location in a site or application hierarchy. It presents links to parent pages in order, ending with the current page or location.

### When to Use

- To help users understand where the current page sits in a hierarchy.
- To provide quick navigation back to parent pages.
- To supplement, not replace, primary navigation when a page has a meaningful path through parent sections.

### When Not to Use

- **Do not use breadcrumbs for flat sites or flows where pages do not have a meaningful hierarchy.**
- Do not use breadcrumbs as the only way to navigate the site. Provide primary navigation separately.
- Do not use breadcrumbs for sequential task progress, such as checkout steps or setup steps. Use a stepper or progress indicator instead.
- Do not use breadcrumbs for filters, tags, or search refinements that are not parent pages.

### Breadcrumb vs. Primary Navigation

Breadcrumbs show the current page's hierarchical path. Primary navigation shows major destinations across the site or application. Breadcrumbs should supplement primary navigation, not duplicate it.

### Breadcrumb vs. Stepper

Breadcrumbs navigate a hierarchy of pages. Steppers represent progress through a linear task. Use breadcrumbs for page ancestry and steppers for ordered workflows.

### Contained Components

This component is a composite container composed of document structure and navigation elements.

- **Breadcrumb navigation** - the named navigation region that contains the trail, equivalent HTML element: `<nav>`.
- **Ordered list** - the ordered sequence of breadcrumb items, equivalent HTML element: `<ol>`.
- **List item** - one item in the breadcrumb trail, equivalent HTML element: `<li>`.
- **Breadcrumb link** - a link to a parent page or, when linked, the current page, equivalent HTML element: `<a>`.

## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (breadcrumb navigation, ordered list, list item, and breadcrumb link/current item — each split into role, properties, states) → **Accessible Name** (navigation and link names) → **Keyboard** (native link behavior only) → **Color and Contrast** → **Code Examples** → **Checklist**.

### Core Rules

- Semantic Markup: Breadcrumbs must be contained in a navigation landmark and structured as an ordered list of breadcrumb items.
- Accessible Name: The breadcrumb navigation landmark must have an accessible name, such as "Breadcrumb", provided with `aria-label` or `aria-labelledby`.
- Link Names: Breadcrumb link names must clearly identify their destinations. Destination page titles are a useful source for clear breadcrumb labels.
- Current Page: If the current page item is a link, set `aria-current="page"` on that link. If the current page item is not a link, `aria-current` is optional.
- State: Programmatic state must match visual state at all times. Only the breadcrumb item representing the current page should be marked current.
- Visual Separators: Separators between breadcrumb items must be visual presentation only and must not add redundant text to the accessibility tree.
- Keyboard Accessibility: Breadcrumb links must use native link behavior and remain reachable and operable from the keyboard.
- Visible Focus Indicator: Each breadcrumb link must show a visible focus indicator when focused.
- Color Contrast: Breadcrumb link text, separators, and focus indicators must meet contrast requirements.
- Sufficient Target Size: Breadcrumb links must meet the minimum pointer target size or spacing exception.

### ARIA Roles, States, and Properties

#### Breadcrumb navigation: `role="navigation"`

##### Role

- **`navigation`** — The breadcrumb trail is contained in a navigation landmark region. Native `<nav>` elements expose this landmark implicitly; custom containers require `role="navigation"`.

##### Properties

- **Accessible name** — The breadcrumb navigation landmark must have an accessible name that identifies the navigation as breadcrumbs.
- **`aria-label`** — Provides a direct name for the breadcrumb navigation landmark when no visible label names it.
- **`aria-labelledby`** — References a visible element that names the breadcrumb navigation landmark.

##### States

- No states apply to the breadcrumb navigation container.

#### Ordered list: `role="list"`

##### Role

- **`list`** — The breadcrumb trail is structured as an ordered list. Native `<ol>` elements expose ordered list semantics without an explicit ARIA role.
- **Required owned elements** — A list contains list item elements. Use native `<li>` children when using `<ol>`.

##### Properties

- No specific ARIA properties apply to the ordered list beyond its native list semantics.

##### States

- No states apply to the ordered list.

#### List item: `role="listitem"`

##### Role

- **`listitem`** — Each breadcrumb item is represented by a list item. Native `<li>` elements expose list item semantics without an explicit ARIA role.
- **Required context role** — A list item is contained within a list.

##### Properties

- No specific ARIA properties apply to list items in a breadcrumb.

##### States

- No states apply to breadcrumb list items.

#### Breadcrumb link: `role="link"`

##### Role

- **`link`** — Parent breadcrumb items are links to parent pages. Native `<a>` elements with `href` expose link semantics without an explicit ARIA role.

##### Properties

- **Accessible name** — Each breadcrumb link must have an accessible name. Text content is the default source. `aria-label` or `aria-labelledby` may be used when the visible text alone does not identify the destination.

##### States

- **`aria-current="page"`** — Set on the link that represents the current page. If the current page item is not a link, `aria-current` is optional.

### Accessible Name

This section expands the **Accessible name** bullets under **Properties** for the **Breadcrumb navigation** and each **Breadcrumb link** in the ARIA section above: `aria-label`, `aria-labelledby`, text content, destination names, and current-page indication.

#### Breadcrumb navigation

- **`aria-label`** provides a direct name such as "Breadcrumb" when there is no visible label for the breadcrumb navigation.
- **`aria-labelledby`** references a visible heading or label that names the breadcrumb navigation.
- The landmark name must identify the region as breadcrumb navigation so users can distinguish it from other navigation landmarks.

#### Breadcrumb link

- **Text content** is the default accessible name for breadcrumb links.
- **Destination names** must identify the linked destination. Destination page titles are a useful source for clear breadcrumb labels.
- **`aria-label`** may clarify a breadcrumb link when the visible text is abbreviated or ambiguous. When visible text is present, the accessible name must contain the visible text.
- **Current page link** uses `aria-current="page"` to indicate that the link represents the current page.

### Keyboard Interaction

Not applicable. The breadcrumb pattern defines no custom keyboard interaction. Breadcrumb links use native link behavior: they participate in the page's normal tab sequence and activate according to native link behavior.

### Color and Contrast

- **Text contrast:** Breadcrumb link text and current-page text must meet a minimum 4.5:1 contrast ratio against the background (WCAG 1.4.3). Large text (18 pt / 24 px, or 14 pt / 18.5 px bold) requires 3:1.
- **Link distinction:** Breadcrumb links must be distinguishable from surrounding text by more than color alone, or the link text must have at least 3:1 contrast against surrounding text with a non-color indicator on hover or focus (WCAG 1.4.1).
- **Non-text contrast:** Separators and other meaningful graphical indicators must meet a minimum 3:1 contrast ratio against adjacent colors when they convey structure or state (WCAG 1.4.11).
- **Focus indicator contrast:** Breadcrumb link focus indicators must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate current state.** The current page item must be distinguishable through a programmatic state and, when visually indicated, by more than color alone (WCAG 1.4.1).
- **Disabled state contrast:** Disabled breadcrumb controls are exempt from contrast requirements.

### Code Examples

Canonical good and bad HTML code examples for the Breadcrumb component live in a separate file: [`./examples/Breadcrumb.md`](./examples/Breadcrumb.md).

## Checklist

### Markup

- [ ] The breadcrumb trail is contained in a `<nav>` element or an element with `role="navigation"`. [1.3.1, 4.1.2]
- [ ] The breadcrumb navigation landmark has an accessible name via `aria-label` or `aria-labelledby`. [1.3.1, 4.1.2]
- [ ] Breadcrumb items are structured as an ordered list using `<ol>` and `<li>` or equivalent list/listitem semantics. [1.3.1]
- [ ] Parent breadcrumb items are native links with valid `href` values. [2.1.1, 2.4.4, 4.1.2]
- [ ] Breadcrumb link names clearly identify their destinations from the link text or programmatically determined context. [2.4.4]
- [ ] If `aria-label` is used on a breadcrumb link with visible text, the accessible name contains the visible text. [2.5.3]
- [ ] Visual separators are decorative or hidden from assistive technologies so they are not announced as redundant content. [1.3.1]

### States

- [ ] If the current page item is a link, that link has `aria-current="page"`. [4.1.2]
- [ ] Only the item representing the current page is marked current. [4.1.2]
- [ ] Programmatic current-page state matches the visually indicated current item. [4.1.2]

### Keyboard

- [ ] Breadcrumb links are reachable in the natural page tab sequence. [2.1.1, 2.4.3]
- [ ] Breadcrumb links activate with native link keyboard behavior. [2.1.1]
- [ ] Focus order through breadcrumb links follows the visual and hierarchical order of the trail. [2.4.3]

### Visual

- [ ] Breadcrumb link text and current-page text meet 4.5:1 contrast ratio against the background (3:1 for large text). [1.4.3]
- [ ] Breadcrumb links are distinguishable by more than color alone, or meet the link distinction exception described in WCAG 1.4.1. [1.4.1]
- [ ] The current page item is visually distinguishable by more than color alone when a visual current state is provided. [1.4.1]
- [ ] Separators and meaningful graphical state indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Focus indicators are visible and not removed without replacement. [2.4.7]
- [ ] Focus indicators meet 3:1 contrast ratio against adjacent colors. [1.4.11]
- [ ] Breadcrumb links meet the 24 x 24 CSS pixel minimum target size or spacing exception. [2.5.8]

---

## Design Pattern References

- https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/
- https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/examples/breadcrumb/

## WCAG 2.2 References

- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References

- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#navigation
- https://www.w3.org/TR/wai-aria/#list
- https://www.w3.org/TR/wai-aria/#listitem
- https://www.w3.org/TR/wai-aria/#link
- https://www.w3.org/TR/wai-aria/#aria-current
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-labelledby
