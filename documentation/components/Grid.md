# Grid

## Overview

**Type:** Composite widget
**Interaction Models:** Navigation, Single Select, Multi-Select, Input
**Equivalent HTML element:** None

A grid is an interactive two-dimensional container. It lets users move through rows and cells with directional keyboard navigation. A grid can present editable or selectable tabular data, or it can group many related widgets into one efficient keyboard stop.

The grid pattern is not the same as CSS Grid layout. CSS Grid is a visual layout technique; the grid component described here is an interactive widget with managed focus. See the Accessibility section for required structure, state, and keyboard behavior.

### When to Use
- To present tabular information whose cells, rows, or contained widgets are interactive.
- To support cell editing, row or cell selection, sorting, or other data-grid behavior.
- To group a large collection of related links, buttons, checkboxes, or similar widgets into one keyboard stop.
- To provide directional keyboard navigation through a collection that would otherwise create an inefficient or very long tab sequence.

### When Not to Use
- **Do not use a grid for static tabular data.** Use a table instead.
- Do not use a grid only to create visual rows and columns. Use CSS Grid, flexbox, or another layout technique instead.
- Do not use a grid when each interactive item should remain an independent stop in the normal tab sequence.
- Do not use a grid for hierarchical, expandable rows. Use a treegrid instead.
- Do not use a grid when the contained widgets require arrow keys and there is no separate edit or interaction mode.

### Grid vs. Table

Both grids and tables can organize information into rows and columns. A table is static document structure; interactive elements inside table cells remain separate stops in the page tab sequence. A grid is a composite widget; it manages focus internally, uses directional navigation, and normally exposes only one contained cell or widget in the page tab sequence.

### Grid vs. CSS Grid Layout

CSS Grid controls visual layout only. It does not create keyboard behavior, row and cell relationships, selection state, or editing behavior. Use CSS Grid for layout wrappers and use this grid component only when the UI needs the interactive grid pattern described in the Accessibility section.

### Contained Components

This component is composite.

- **Grid container** - outer widget (`role="grid"`, no equivalent HTML element).
- **Row group** - optional grouping container for rows (`role="rowgroup"`, equivalent HTML elements: `<thead>`, `<tbody>`, `<tfoot>` when the grid is built on an HTML table).
- **Row** - container for cells in one logical row (`role="row"`, equivalent HTML element: `<tr>` when the grid is built on an HTML table).
- **Column header** - a cell that labels a column (`role="columnheader"`, equivalent HTML element: `<th scope="col">` when the grid is built on an HTML table).
- **Row header** - a cell that labels a row (`role="rowheader"`, equivalent HTML element: `<th scope="row">` when the grid is built on an HTML table).
- **Grid cell** - an interactive or focusable cell that does not provide row or column header information (`role="gridcell"`, equivalent HTML element: `<td>` when the grid is built on an HTML table with `role="grid"`).

## Accessibility

Note: magentaA11y source not available for this component. Code examples are derived from W3C ARIA APG examples.

Subsections follow this order: **Core Rules** (summary) -> **ARIA** (grid container, row group, row, column header, row header, and grid cell, each split into role, properties, states) -> **Accessible Name** (grid, headers, and cells) -> **Keyboard** (entering the grid, data grids, layout grids, and interaction/edit mode) -> **Color and Contrast** -> **Code Examples** -> **Checklist**.

### Core Rules
- Keyboard Accessibility: A grid must provide keyboard navigation inside the widget using directional navigation keys after focus enters the grid.
- Focus Management: Only one cell or widget inside the grid is included in the page tab sequence at a time; focus movement inside the grid must be managed by script.
- State: Programmatic state must match visual state at all times.
- Structure: The grid container must contain rows directly or through row groups, and each row must contain column headers, row headers, or grid cells.
- Focusable Cells: In data grids, every non-header cell must either be focusable or contain a focusable widget. Header cells that do not provide actions such as sort or filter do not need to be focusable.
- Cell Focus Strategy: When a cell contains one widget that does not need arrow keys, grid navigation may move focus to that widget. When a cell contains text, a graphic, multiple widgets, editable content, or a widget that needs arrow keys, grid navigation should move focus to the cell and provide a separate interaction or edit mode.
- Accessible Name: The grid container must have an accessible name. Header cells and focusable cells must expose meaningful names from their content or from author-provided labels.
- Visible Focus Indicator: Focus must be visibly apparent on the active cell or the active widget inside a cell.
- Color Contrast: Text, interactive state indicators, grid boundaries that convey structure, and focus indicators must meet contrast requirements.
- Sufficient Target Size: Interactive targets inside cells must meet a minimum touch target size of 24x24px.

### ARIA Roles, States, and Properties

#### Grid container: `role="grid"`

##### Role

- **`grid`** - Identifies the element that contains the interactive grid widget. The grid role may be applied to an HTML `<table>` when native table markup is used for the row and cell structure.
- **Required owned elements** - The grid must own `row` elements directly or own `rowgroup` elements that own `row` elements.

##### Properties

- **Accessible name** - The grid must have an accessible name. Use `aria-labelledby` when a visible heading or label exists. Use `aria-label` only when no visible label is available.
- **`aria-describedby`** - When a separate caption, summary, or instruction describes the grid, reference that element from the grid container.
- **`aria-colcount`** - When the DOM or accessibility tree contains only a portion of the available columns, set this value to the total number of columns. Use `-1` when the total is unknown.
- **`aria-rowcount`** - When the DOM or accessibility tree contains only a portion of the available rows, set this value to the total number of rows. Use `-1` when the total is unknown.
- **`aria-multiselectable`** - When users can select more than one row or cell, set `aria-multiselectable="true"` on the grid container. If it is omitted or `false`, only one item can be selected.
- **`aria-owns`** - Use only when the required row or rowgroup ownership cannot be represented by DOM nesting. DOM descendants are exposed before referenced owned elements unless DOM descendants are also listed in `aria-owns`.

##### States

- **`aria-readonly="true"`** - If the grid provides editing features but all editable cells are currently read-only, set `aria-readonly="true"` on the grid. Do not use `aria-readonly` on grids that do not provide editing.
- **`aria-busy="true"`** - When script updates would temporarily leave the grid without required owned rows or cells, mark the grid busy during the update and restore `aria-busy="false"` when the update is complete.

#### Row group: `role="rowgroup"`

##### Role

- **`rowgroup`** - Groups one or more rows inside a grid. Native `<thead>`, `<tbody>`, and `<tfoot>` elements carry this role when used inside an HTML table-based grid.
- **Required owned elements** - A row group must own one or more `row` elements.
- **Required context role** - A row group must be contained in or owned by a `grid`.

##### Properties

- No grid-specific properties apply to row groups beyond inherited global attributes.

##### States

- No grid-specific states apply to row groups.

#### Row: `role="row"`

##### Role

- **`row`** - Identifies a logical row of cells in the grid. Native `<tr>` elements carry this role when used inside an HTML table-based grid.
- **Required owned elements** - A row must own one or more `columnheader`, `rowheader`, or `gridcell` elements.
- **Required context role** - A row must be contained in or owned by a `grid` or `rowgroup`.

##### Properties

- **`aria-rowindex`** - When the grid uses `aria-rowcount` because only some rows are present, set `aria-rowindex` to the row's 1-based position in the full data set. Prefer setting it on the row; it may also be set on every owned cell when needed.
- **`aria-colindex`** - When only a contiguous subset of columns is present and no displayed cells span rows or columns, the row may set `aria-colindex` to the 1-based index of the first displayed column.

##### States

- **`aria-selected`** - If a row is selectable, set `aria-selected="true"` on the selected row and `aria-selected="false"` on selectable rows that are not selected. Do not set `aria-selected` on rows that are not selectable.

#### Column header: `role="columnheader"`

##### Role

- **`columnheader`** - Identifies a cell that labels all cells in the corresponding column. Native `<th scope="col">` elements provide equivalent semantics in an HTML table-based grid.
- **Required context role** - A column header must be contained in or owned by a `row`.

##### Properties

- **Accessible name** - The column header receives its accessible name from its text content by default. It may also be named with `aria-labelledby` or `aria-label` when the visible content is not sufficient.
- **`aria-colindex`** - When the grid uses `aria-colcount` because only some columns are present, set `aria-colindex` to the header's 1-based position in the full column set.
- **`aria-colspan`** - When the header spans multiple columns in an ARIA grid that is not built on an HTML table, set `aria-colspan` to the number of columns spanned. Use native `colspan` on HTML table-based grids.
- **`aria-rowspan`** - When the header spans multiple rows in an ARIA grid that is not built on an HTML table, set `aria-rowspan` to the number of rows spanned. Use native `rowspan` on HTML table-based grids.

##### States

- **`aria-sort`** - When the grid provides sorting, set `aria-sort` on the sorted column or row header. Valid values are `"ascending"`, `"descending"`, `"none"`, and `"other"`. Only one grid header should have `aria-sort` set to `"ascending"` or `"descending"` at a time.
- **`aria-selected`** - If the column header itself is selectable, set `aria-selected` to reflect whether it is selected. This does not automatically select every cell in the column; the implementation must update related cells when column selection is supported.
- **`aria-readonly="true"`** - Use only for an interactive grid header when the header is readable but not editable. Do not use it on static table headers.

#### Row header: `role="rowheader"`

##### Role

- **`rowheader`** - Identifies a cell that labels all cells in the corresponding row. Native `<th scope="row">` elements provide equivalent semantics in an HTML table-based grid.
- **Required context role** - A row header must be contained in or owned by a `row`.

##### Properties

- **Accessible name** - The row header receives its accessible name from its text content by default. It may also be named with `aria-labelledby` or `aria-label` when the visible content is not sufficient.
- **`aria-rowindex`** - When the grid uses `aria-rowcount` because only some rows are present, set `aria-rowindex` to the header's 1-based row position if the value is not already provided by the row.
- **`aria-rowspan`** - When the header spans multiple rows in an ARIA grid that is not built on an HTML table, set `aria-rowspan` to the number of rows spanned. Use native `rowspan` on HTML table-based grids.
- **`aria-colspan`** - When the header spans multiple columns in an ARIA grid that is not built on an HTML table, set `aria-colspan` to the number of columns spanned. Use native `colspan` on HTML table-based grids.

##### States

- **`aria-sort`** - When the grid provides sorting by row, set `aria-sort` on the sorted row header. Valid values are `"ascending"`, `"descending"`, `"none"`, and `"other"`.
- **`aria-selected`** - If the row header itself is selectable, set `aria-selected` to reflect whether it is selected. This does not automatically select every cell in the row; the implementation must update related cells when row selection is supported.
- **`aria-readonly="true"`** - Use only for an interactive grid header when the header is readable but not editable. Do not use it on static table headers.

#### Grid cell: `role="gridcell"`

##### Role

- **`gridcell`** - Identifies a non-header cell in a grid. Native `<td>` elements provide equivalent semantics when used inside an HTML table-based grid.
- **Required context role** - A grid cell must be contained in or owned by a `row`.

##### Properties

- **Accessible name** - The grid cell receives its accessible name from text content, an interactive descendant, `aria-labelledby`, or `aria-label`, depending on the cell design.
- **`aria-colindex`** - When the grid uses `aria-colcount` because only some columns are present, set `aria-colindex` to the cell's 1-based column position unless it is already provided by the row for a contiguous column set.
- **`aria-rowindex`** - When the grid uses `aria-rowcount` because only some rows are present, set `aria-rowindex` to the cell's 1-based row position if the value is not already provided by the row.
- **`aria-colspan`** - When the cell spans multiple columns in an ARIA grid that is not built on an HTML table, set `aria-colspan` to the number of columns spanned. Use native `colspan` on HTML table-based grids.
- **`aria-rowspan`** - When the cell spans multiple rows in an ARIA grid that is not built on an HTML table, set `aria-rowspan` to the number of rows spanned. Use native `rowspan` on HTML table-based grids.

##### States

- **`aria-selected`** - If the cell is selectable, set `aria-selected="true"` on selected cells and `aria-selected="false"` on selectable cells that are not selected. Do not set `aria-selected` on cells that are not selectable.
- **`aria-readonly="true"`** - If the grid provides editing and a specific cell is not editable, set `aria-readonly="true"` on that cell. Do not use `aria-readonly` on cells in grids that do not provide editing.
- **`aria-required="true"`** - If user input is required for an editable grid cell before submission, set `aria-required="true"` on that editable cell.

### Accessible Name

This section expands the **Accessible name** and related bullets for the **Grid container**, **Column header**, **Row header**, and **Grid cell** in the ARIA section above: visible labels, `aria-labelledby`, `aria-label`, text content, and descendant widgets.

#### Grid container

- **`aria-labelledby`** references a visible heading or label that names the grid. Use this when a visible label exists.
- **`aria-label`** provides a direct name on the grid container. Use only when no visible label is available.
- **`aria-describedby`** references longer descriptive text, such as grid instructions, a caption-like summary, or a note about virtualized rows and columns.
- **Do not duplicate** the same label with both `aria-labelledby` and `aria-label`.

#### Column header and row header

- **Text content** is the default accessible name for a header cell.
- **`aria-labelledby`** may reference visible text when the header label is built from content outside the header cell.
- **`aria-label`** may provide a direct name when the visible header content is not sufficient.
- **Keep header names concise** because they may be announced repeatedly as users navigate cells.

#### Grid cell

- **Text-only cells** receive their accessible name from text content.
- **Cells with one interactive widget** may move focus to that widget; the widget's own accessible name is then what users hear during navigation.
- **Cells with multiple widgets, editable content, or widgets that consume arrow keys** should keep grid navigation focus on the cell until the user enters interaction or edit mode.
### Keyboard Interaction

#### Entering and leaving the grid

| Key | Behavior |
|-----|----------|
| **Tab** | Moves focus into the grid to the one cell or widget that is currently in the page tab sequence. If focus is already inside the grid and grid navigation is active, moves focus to the next focusable element after the grid. |
| **Shift + Tab** | Moves focus to the previous focusable element before the grid, or from a later element back to the current grid cell or widget when navigating backward through the page. |

Only one cell or widget inside the grid has `tabindex="0"` at a time. Other focusable cells or widgets inside the grid use `tabindex="-1"` until grid navigation moves focus to them.

#### Data grid navigation

| Key | Behavior |
|-----|----------|
| **Right Arrow** | Moves focus one cell to the right. If focus is on the right-most cell in the row, focus does not move. |
| **Left Arrow** | Moves focus one cell to the left. If focus is on the left-most cell in the row, focus does not move. |
| **Down Arrow** | Moves focus one cell down. If focus is on the bottom cell in the column, focus does not move. |
| **Up Arrow** | Moves focus one cell up. If focus is on the top cell in the column, focus does not move. |
| **Page Down** | Moves focus down an author-determined number of rows, often scrolling so the bottom row in the currently visible set becomes one of the first visible rows. If focus is in the last row, focus does not move. |
| **Page Up** | Moves focus up an author-determined number of rows, often scrolling so the top row in the currently visible set becomes one of the last visible rows. If focus is in the first row, focus does not move. |
| **Home** | Moves focus to the first cell in the row that contains focus. |
| **End** | Moves focus to the last cell in the row that contains focus. |
| **Control + Home** | Moves focus to the first cell in the first row. |
| **Control + End** | Moves focus to the last cell in the last row. |

#### Layout grid navigation

| Key | Behavior |
|-----|----------|
| **Right Arrow** | Moves focus one cell to the right. Optionally wraps from the right-most cell to the first cell in the following row. If focus is on the last cell in the grid, focus does not move. |
| **Left Arrow** | Moves focus one cell to the left. Optionally wraps from the left-most cell to the last cell in the previous row. If focus is on the first cell in the grid, focus does not move. |
| **Down Arrow** | Moves focus one cell down. Optionally wraps from the bottom cell in a column to the top cell in the following column when every cell belongs to one logical set. If focus is on the last cell in the grid, focus does not move. |
| **Up Arrow** | Moves focus one cell up. Optionally wraps from the top cell in a column to the bottom cell in the previous column when every cell belongs to one logical set. If focus is on the first cell in the grid, focus does not move. |
| **Page Down** | When the layout grid is scrollable, moves focus down an author-determined number of rows. |
| **Page Up** | When the layout grid is scrollable, moves focus up an author-determined number of rows. |
| **Home** | Moves focus to the first cell in the row that contains focus. |
| **End** | Moves focus to the last cell in the row that contains focus. |
| **Control + Home** | Moves focus to the first cell in the first row. |
| **Control + End** | Moves focus to the last cell in the last row. |

Wrapping is appropriate only when the cells form one logical set and the row/column layout is not meaningful tabular data. Data grids should not wrap at row or column boundaries.

#### Interaction or edit mode inside a cell

| Key | Behavior |
|-----|----------|
| **Enter** | Disables grid navigation and moves focus into editable content or to the first widget inside the focused cell. For a single-line text field, a later Enter may restore grid navigation or move to a neighboring editable cell. |
| **F2** | Disables grid navigation and moves focus into editable content or to the first widget inside the focused cell. A later F2 restores grid navigation. |
| **Alphanumeric keys** | If the cell contains editable content, moves focus into the editable field. |
| **Escape** | Restores grid navigation. If content was being edited, it may also undo the edit. |
| **Right Arrow / Down Arrow** | When grid navigation is disabled and the cell contains multiple widgets, moves to the next widget inside the cell, optionally wrapping to the first widget. Otherwise, the focused widget receives the key event. |
| **Left Arrow / Up Arrow** | When grid navigation is disabled and the cell contains multiple widgets, moves to the previous widget inside the cell, optionally wrapping to the last widget. Otherwise, the focused widget receives the key event. |
| **Tab** | When grid navigation is disabled, moves to the next widget in the grid. Optionally wraps within a cell or within the grid. |
| **Shift + Tab** | When grid navigation is disabled, moves to the previous widget in the grid. Optionally wraps within a cell or within the grid. |

### Color and Contrast

- **Text contrast:** Grid text, including headers and editable cell text, must meet a minimum 4.5:1 contrast ratio against the cell background (WCAG 1.4.3). Large text (18px+ or 14px+ bold) requires 3:1.
- **Non-text contrast:** Grid boundaries, row and column separators, selection indicators, sort indicators, and other graphical objects that convey structure or state must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Focus indicator contrast:** The visible focus indicator for the active cell or contained widget must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate state.** Selection, sort, readonly, editable, error, and focus states must be distinguishable through a non-color cue such as icon, border, text, shape, or position (WCAG 1.4.1).
- **Focus and selection must be separately perceivable.** Users must be able to tell which cell has keyboard focus and which cells or rows are selected when those are not the same item.
- **Disabled state contrast:** Disabled controls are exempt from contrast requirements, but disabled controls inside grid cells must remain visually recognizable.

### Code Examples

Canonical good and bad HTML code examples for the Grid component live in a separate file: [`./Examples/Grid.md`](./Examples/Grid.md).

## Checklist

### Markup
- [ ] The grid container has `role="grid"` or is an HTML `<table>` with `role="grid"`. [1.3.1, 4.1.2]
- [ ] The grid has an accessible name via `aria-labelledby` or `aria-label`. [1.3.1, 4.1.2]
- [ ] The grid owns `row` elements directly or through `rowgroup` elements. [1.3.1, 4.1.2]
- [ ] Every row owns one or more `columnheader`, `rowheader`, or `gridcell` elements. [1.3.1, 4.1.2]
- [ ] Row groups, rows, headers, and cells use native table elements where appropriate, or equivalent ARIA roles when native table markup cannot be used. [1.3.1, 4.1.2]
- [ ] Header cells use `columnheader` or `rowheader` semantics when they label a column or row. [1.3.1]
- [ ] Only one cell or widget inside the grid has `tabindex="0"`; other focusable cells or widgets inside the grid have `tabindex="-1"`. [2.1.1, 2.4.3, 4.1.2]
- [ ] Data grid cells are focusable or contain a focusable widget, except non-actionable row or column headers. [2.1.1, 4.1.2]
- [ ] When not all rows or columns are present, the grid sets `aria-rowcount` or `aria-colcount`, and visible rows or cells set the corresponding `aria-rowindex` or `aria-colindex`. [1.3.1, 4.1.2]
- [ ] Cells that span rows or columns use native `rowspan` or `colspan` on HTML table-based grids, or `aria-rowspan` or `aria-colspan` on non-table ARIA grids. [1.3.1, 4.1.2]
- [ ] `aria-owns` is used only when DOM nesting cannot represent required row or rowgroup ownership. [1.3.1, 4.1.2]

### States
- [ ] Programmatic state matches visual state for selection, sort order, readonly/editable state, busy updates, and row or column position. [4.1.2]
- [ ] Selectable rows or cells use `aria-selected="true"` when selected and `aria-selected="false"` when selectable but not selected. [4.1.2]
- [ ] Non-selectable rows or cells do not use `aria-selected`. [4.1.2]
- [ ] Multi-select grids set `aria-multiselectable="true"` on the grid container. [4.1.2]
- [ ] Sortable grid headers use `aria-sort` with `"ascending"`, `"descending"`, `"none"`, or `"other"` as appropriate, and only one header is sorted ascending or descending at a time. [4.1.2]
- [ ] Editable grids use `aria-readonly="true"` only when the grid or a specific editable cell is currently read-only. [4.1.2]
- [ ] Dynamic updates that temporarily remove required owned rows or cells set `aria-busy="true"` until the update is complete. [4.1.2]

### Keyboard
- [ ] Tab moves focus into the grid to the current cell or widget and then out of the grid to the next page focus target. [2.1.1, 2.4.3]
- [ ] Arrow keys move focus among cells or contained widgets according to the grid type. [2.1.1]
- [ ] Data grids do not wrap focus at row or column boundaries. [2.1.1, 2.4.3]
- [ ] Layout grids wrap focus only when cells form one logical set and wrapping does not distort row or column meaning. [2.1.1, 2.4.3]
- [ ] Home and End move focus to the first and last cells in the current row. [2.1.1]
- [ ] Control + Home and Control + End move focus to the first and last cells in the grid. [2.1.1]
- [ ] Page Up and Page Down are implemented when the grid scrolls or virtualizes rows in chunks. [2.1.1]
- [ ] Cells with editable content, multiple widgets, or widgets that need arrow keys provide an interaction or edit mode through Enter, F2, or alphanumeric keys. [2.1.1]
- [ ] Escape, Enter, F2, Tab, or Shift + Tab restores grid navigation or moves focus according to the documented edit-mode behavior. [2.1.1, 2.1.2]
- [ ] Focus is not trapped inside the grid or inside an editable cell. [2.1.2]
- [ ] Focus order remains logical when entering, navigating inside, and leaving the grid. [2.4.3]

### Visual
- [ ] Grid text meets 4.5:1 contrast ratio against the cell background (3:1 for large text). [1.4.3]
- [ ] Grid boundaries, row and column separators, selection indicators, and sort indicators meet 3:1 contrast ratio when they convey structure or state. [1.4.11]
- [ ] Selection, sort, readonly, editable, error, and focus states are distinguishable by more than color alone. [1.4.1]
- [ ] Focus and selection are visually distinguishable from each other. [1.4.11, 2.4.7]
- [ ] Focus outline is not removed without replacement. [2.4.7]
- [ ] The focus indicator provides a 3:1 contrast ratio with surrounding content. [1.4.11]
- [ ] Interactive targets inside cells are at least 24x24px. [2.5.8]
- [ ] The grid reflows or scrolls at 320 CSS px without loss of content or function. [1.4.10]

---

## Design Pattern References
- https://www.w3.org/WAI/ARIA/apg/patterns/grid/
- https://www.w3.org/WAI/ARIA/apg/patterns/grid/examples/layout-grids/
- https://www.w3.org/WAI/ARIA/apg/patterns/grid/examples/data-grids/

## WCAG 2.2 References
- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html

## WAI-ARIA References
- https://www.w3.org/TR/wai-aria/
- https://www.w3.org/TR/wai-aria/#grid
- https://www.w3.org/TR/wai-aria/#rowgroup
- https://www.w3.org/TR/wai-aria/#row
- https://www.w3.org/TR/wai-aria/#columnheader
- https://www.w3.org/TR/wai-aria/#rowheader
- https://www.w3.org/TR/wai-aria/#gridcell
- https://www.w3.org/TR/wai-aria/#aria-label
- https://www.w3.org/TR/wai-aria/#aria-labelledby
- https://www.w3.org/TR/wai-aria/#aria-describedby
- https://www.w3.org/TR/wai-aria/#aria-owns
- https://www.w3.org/TR/wai-aria/#aria-multiselectable
- https://www.w3.org/TR/wai-aria/#aria-selected
- https://www.w3.org/TR/wai-aria/#aria-readonly
- https://www.w3.org/TR/wai-aria/#aria-required
- https://www.w3.org/TR/wai-aria/#aria-busy
- https://www.w3.org/TR/wai-aria/#aria-rowcount
- https://www.w3.org/TR/wai-aria/#aria-rowindex
- https://www.w3.org/TR/wai-aria/#aria-colcount
- https://www.w3.org/TR/wai-aria/#aria-colindex
- https://www.w3.org/TR/wai-aria/#aria-rowspan
- https://www.w3.org/TR/wai-aria/#aria-colspan
- https://www.w3.org/TR/wai-aria/#aria-sort
