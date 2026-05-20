# Table

## Overview

**Type:** Document structure
**Interaction Models:** None
**Equivalent HTML element:** `<table>`

A table is a static structure containing data organized into rows and columns. Each row contains one or more cells, and cells may serve as column headers, row headers, or data cells. Tables present information in a grid-like format that allows users to perceive relationships between data along two axes.

Tables are not interactive widgets. When a table contains interactive elements (links, buttons, form controls), those elements are independent tab stops within the page's tab sequence. If the table itself needs to be interactive — with cell selection, arrow-key navigation, or in-place editing — use a grid instead. See the Accessibility section for required roles and structure.

### When to Use
- To present structured data that has meaningful relationships between rows and columns.
- To display tabular information such as schedules, comparisons, statistics, or records.
- To allow users to look up values at the intersection of a row and column.

### When Not to Use
- **Do not use a table purely for visual layout.** Use CSS layout techniques (flexbox, grid) instead.
- Do not use a table when the data has only a single column with no row headers. A list (`<ul>` or `<ol>`) is more appropriate.
- Do not use a table when cells need to be individually focusable, selectable, or editable via arrow keys. Use a grid or treegrid pattern instead.
- Do not use a table for content that does not have a meaningful row-column relationship (e.g., key-value pairs better suited to a definition list).

### Table vs. Grid

Both patterns present data in rows and columns, but they differ fundamentally in interactivity. A table (`role="table"`) is a static document structure — the table itself has no keyboard interaction, and any interactive elements inside cells are independent tab stops. A grid (`role="grid"`) is an interactive composite widget with cell-based arrow-key navigation, optional selection, and in-place editing. Use a table when the purpose is to present data for reading; use a grid when cells themselves must be operable. For full keyboard and ARIA details, see the grid pattern.

### Contained Components

This component is atomic (not composite in the APG sense — it has no roving tabindex or managed focus). However, it uses several structural sub-elements:

- **Table container** — the outermost element with `role="table"` or the native `<table>` element. Provides the table semantics and accessible name.
- **Row group** — optional grouping container (`<thead>`, `<tbody>`, `<tfoot>`, or `role="rowgroup"`) that organizes rows into header, body, and footer sections.
- **Row** — a container for cells (`<tr>` or `role="row"`). Must be a DOM child of the table or a row group.
- **Column header** — a cell that labels a column (`<th scope="col">` or `role="columnheader"`).
- **Row header** — a cell that labels a row (`<th scope="row">` or `role="rowheader"`).
- **Data cell** — a cell containing data (`<td>` or `role="cell"`).

## Accessibility

Subsections follow this order: **Core Rules** (summary) → **ARIA** (table container, row group, row, column header, row header, cell — role, properties, states for each) → **Accessible Name** (table and header cells) → **Keyboard** (not applicable) → **Color and Contrast** → **Code Examples** → **Checklist**.

### Core Rules
- Semantic Markup: Use native HTML table elements (`<table>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>`, `<td>`) whenever possible. Native elements provide implicit roles and screen reader keyboard shortcuts that ARIA table roles cannot fully replicate in all assistive technologies.
- Accessible Name: The table must have an accessible name that describes its purpose. Use a `<caption>` element, `aria-labelledby`, or `aria-label`.
- Header Association: Column headers must use `<th scope="col">`, row headers must use `<th scope="row">`, and group headers use `scope="colgroup"` or `scope="rowgroup"` when they label a group. For complex native HTML data tables where a data cell has multiple row, column, or group headers that cannot be expressed with `scope` alone, use `id` on header cells and `headers` on data cells and subordinate header cells.
- Spanning Cells: When cells span multiple rows or columns, use the `colspan` and `rowspan` attributes (or `aria-colspan` and `aria-rowspan` for ARIA tables) so assistive technologies can correctly compute cell position.
- Not Interactive: A table is a static structure. It does not manage focus or provide keyboard interaction beyond the page's natural tab sequence for any interactive widgets contained within cells.
- Visible Focus Indicator: When interactive elements inside table cells receive focus, they must display a visible focus indicator.
- Color Contrast: Table text, borders, and header backgrounds must meet contrast requirements.

### ARIA Roles, States, and Properties

#### Table container: `<table>` / `role="table"`

##### Role

- **`table`** — Native `<table>` elements carry this role implicitly. Custom elements (e.g., `<div>`) require `role="table"`. The table role identifies the element as a static tabular structure.
- **Required owned elements** — The table must contain elements with `role="row"` or `role="rowgroup"` (which in turn must contain `role="row"`).

##### Properties

- **Accessible name** — The table must have an accessible name. For native tables, use a `<caption>` child element. Alternatively, use `aria-labelledby` referencing an external heading or `aria-label` for a direct label.
- **`aria-describedby`** — When a longer description or caption-like summary is provided separately from the accessible name, reference it with `aria-describedby`.
- **`aria-colcount`** — When columns are hidden and the DOM does not contain all columns, set `aria-colcount` on the table element to the total number of columns in the full data set.
- **`aria-rowcount`** — When rows are hidden (e.g., virtual scrolling or pagination) and the DOM does not contain all rows, set `aria-rowcount` on the table element to the total number of rows in the full data set.

##### States

- No states apply to the table container.

#### Row group: `<thead>` / `<tbody>` / `<tfoot>` / `role="rowgroup"`

##### Role

- **`rowgroup`** — Native `<thead>`, `<tbody>`, and `<tfoot>` elements carry this role implicitly. Custom elements require `role="rowgroup"`. Row groups organize rows into logical sections (header, body, footer).
- **Required owned elements** — A row group must contain elements with `role="row"`.
- **Required context role** — A row group must be contained within a `table`, `grid`, or `treegrid`.

##### Properties

- No specific properties apply to row groups beyond those inherited from the table.

##### States

- No states apply to row groups.

#### Row: `<tr>` / `role="row"`

##### Role

- **`row`** — Native `<tr>` elements carry this role implicitly. Custom elements require `role="row"`. Each row contains the cells for a single data record.
- **Required owned elements** — A row must contain elements with `role="cell"`, `role="columnheader"`, `role="rowheader"`, or `role="gridcell"`.
- **Required context role** — A row must be contained within a `table`, `grid`, `treegrid`, or `rowgroup`.

##### Properties

- **`aria-rowindex`** — When the table uses `aria-rowcount` because not all rows are in the DOM, each row must set `aria-rowindex` to its position (1-based) in the full data set.

##### States

- No states apply to rows in a static table. (`aria-selected` and `aria-expanded` apply only in grid or treegrid contexts.)

#### Column header: `<th scope="col">` / `role="columnheader"`

##### Role

- **`columnheader`** — Native `<th>` elements with `scope="col"` (or `<th>` in `<thead>` where scope is inferred) carry this role implicitly. Custom elements require `role="columnheader"`. Identifies a cell as the label for all cells in its column.
- **Required context role** — Must be contained within a `row`.

##### Properties

- **Accessible name** — The column header's text content serves as its accessible name. This name is announced by screen readers when a user navigates to a data cell in the same column.
- **`aria-colindex`** — When the table uses `aria-colcount`, set `aria-colindex` to the column's position (1-based) in the full data set.
- **`aria-colspan`** — When the header spans multiple columns, set `aria-colspan` to the number of columns spanned (use the native `colspan` attribute for HTML tables).
- **`aria-sort`** — When the column is sortable, set `aria-sort` on the column header to indicate the current sort direction: `"ascending"`, `"descending"`, `"none"` (sortable but not currently sorted), or `"other"`.

##### States

- **`aria-sort`** — While classified as a property in WAI-ARIA, `aria-sort` changes dynamically in response to user interaction with sort controls. Values: `"ascending"`, `"descending"`, `"none"`, `"other"`. Only one column header in a table should have `aria-sort` set to `"ascending"` or `"descending"` at a time; all other sortable headers should use `"none"`.

#### Row header: `<th scope="row">` / `role="rowheader"`

##### Role

- **`rowheader`** — Native `<th>` elements with `scope="row"` carry this role implicitly. Custom elements require `role="rowheader"`. Identifies a cell as the label for all cells in its row.
- **Required context role** — Must be contained within a `row`.

##### Properties

- **Accessible name** — The row header's text content serves as its accessible name. This name is announced by screen readers when a user navigates to a data cell in the same row.
- **`aria-rowindex`** — When the table uses `aria-rowcount`, set `aria-rowindex` to the row's position.
- **`aria-rowspan`** — When the header spans multiple rows, set `aria-rowspan` to the number of rows spanned (use the native `rowspan` attribute for HTML tables).

##### States

- No states specific to row headers in a static table.

#### Data cell: `<td>` / `role="cell"`

##### Role

- **`cell`** — Native `<td>` elements carry this role implicitly. Custom elements require `role="cell"`. Contains data for a single cell in the table.
- **Required context role** — Must be contained within a `row`.

##### Properties

- **`aria-colindex`** — When the table uses `aria-colcount`, set `aria-colindex` to the cell's column position (1-based).
- **`aria-rowindex`** — When the table uses `aria-rowcount`, set `aria-rowindex` to the cell's row position (1-based). Alternatively, set `aria-rowindex` on the parent row.
- **`aria-colspan`** — When the cell spans multiple columns (use native `colspan` for HTML tables).
- **`aria-rowspan`** — When the cell spans multiple rows (use native `rowspan` for HTML tables).
- **`headers`** — In complex native HTML data tables where a data cell has multiple associated headers and `scope` is not sufficient, set `headers` on each `<td>` to the space-separated `id` values of the related `<th>` header cells. Subordinate header cells may also use `headers` to reference their parent group header. Do not use `headers` for layout tables.

##### States

- No states apply to data cells in a static table.

### Accessible Name

This section expands the **Accessible name** bullets under **Properties** for the **Table container**, **Column header**, and **Row header** in the ARIA section above: caption, `aria-labelledby`, `aria-label`, header text content, header associations, and sort state announcement.

#### Table container

- **`<caption>`** is the preferred naming mechanism for native HTML tables. The caption element is the first child of `<table>` and provides a visible, programmatically associated name.
- **`aria-labelledby`** references a visible heading or other element that names the table. Use when the table's name is provided by an external heading (e.g., an `<h2>` preceding the table).
- **`aria-label`** provides a name directly on the table element. Use only when no visible text names the table.
- **`<figure>` + `<figcaption>`** — Wrapping the table in a `<figure>` element with a `<figcaption>` provides a visible caption. The `<figcaption>` text becomes the figure's accessible name, but note that the table element itself still needs its own accessible name (via `<caption>`, `aria-labelledby`, or `aria-label`) for screen readers that announce table roles independently.
- **Do not duplicate** the table name in multiple mechanisms (e.g., both `<caption>` and `aria-label`) — some screen readers announce both, causing redundant output.

#### Column header and row header

- **Text content** is the default source for header accessible names. The inner text of the `<th>` or element with `role="columnheader"` / `role="rowheader"` is announced when navigating cells in the associated column or row.
- **`headers` associations** are used only for complex native HTML data tables where `scope` cannot express all relevant row, column, or group headers for a cell or subordinate header.
- **Keep header text concise** — headers are announced repeatedly as users navigate cells, so verbose headers create a poor experience.
- **When `aria-sort` is present** on a column header, screen readers announce the sort state alongside the header name (e.g., "Name, column header, sorted ascending"). The `aria-sort` value augments — not replaces — the accessible name.

### Keyboard Interaction

Not applicable. A table is a static document structure and does not define any keyboard interaction. Interactive elements within table cells (links, buttons, sort controls) participate in the page's standard tab sequence. When a table contains many interactive elements across rows, consider whether a grid pattern would reduce the tab sequence length.

### Color and Contrast

- **Text contrast:** All table text (headers and data cells) must meet a minimum 4.5:1 contrast ratio against the cell background (WCAG 1.4.3). Large text (18px+ or 14px+ bold) requires 3:1.
- **Non-text contrast:** Table borders, row separators, and any graphical elements that convey structure (e.g., alternating row backgrounds used to distinguish rows) must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Focus indicator contrast:** When interactive elements inside cells receive focus, the focus ring must meet a minimum 3:1 contrast ratio against adjacent colors (WCAG 1.4.11).
- **Do not rely solely on color to indicate state.** Sorted columns, selected rows, or other states must be distinguishable through means other than color alone (e.g., sort icon, bold text, underline) (WCAG 1.4.1).
- **Disabled state contrast:** While WCAG does not require disabled elements to meet contrast minimums, ensure disabled interactive elements within cells remain visually recognizable.

### Code Examples

Canonical good and bad HTML code examples for the Table component live in a separate file: [`./Examples/Table.md`](./Examples/Table.md).

## Checklist

### Markup
- [ ] The table uses native HTML `<table>`, `<tr>`, `<th>`, `<td>` elements, or equivalent ARIA roles (`table`, `row`, `columnheader`, `rowheader`, `cell`). [1.3.1, 4.1.2]
- [ ] The table has an accessible name — from `<caption>`, `aria-labelledby`, or `aria-label`. [1.3.1, 4.1.2]
- [ ] Column headers use `<th scope="col">` or `role="columnheader"`. [1.3.1]
- [ ] Row headers use `<th scope="row">` or `role="rowheader"`. [1.3.1]
- [ ] Group headers use `scope="colgroup"` or `scope="rowgroup"` when they label a column or row group. [1.3.1]
- [ ] Complex native HTML data tables that cannot express all header relationships with `scope` use `id` on header cells and `headers` on data cells and subordinate header cells. [1.3.1]
- [ ] Cells spanning multiple rows or columns use `colspan`/`rowspan` (or `aria-colspan`/`aria-rowspan`). [1.3.1]
- [ ] When not all rows or columns are in the DOM, `aria-rowcount`/`aria-colcount` are set on the table and `aria-rowindex`/`aria-colindex` on rows or cells. [1.3.1, 4.1.2]
- [ ] Row groups (`<thead>`, `<tbody>`, `<tfoot>` or `role="rowgroup"`) are used to organize header, body, and footer rows. [1.3.1]
- [ ] ARIA table roles are used only when native HTML table elements cannot be used. [1.3.1]

### States
- [ ] Sortable column headers have `aria-sort` set to `"ascending"`, `"descending"`, `"none"`, or `"other"` reflecting the current sort state. [4.1.2]
- [ ] Only one column header has `aria-sort` set to `"ascending"` or `"descending"` at a time; other sortable headers use `"none"`. [4.1.2]
- [ ] Programmatic state (`aria-sort`) matches the visual sort indicator at all times. [4.1.2]

### Keyboard
- [ ] Interactive elements inside table cells (links, buttons, sort controls) are focusable via Tab. [2.1.1, 2.4.3]
- [ ] Focus is not trapped within the table. [2.1.2]
- [ ] Focus order follows a logical reading sequence through interactive elements. [2.4.3]

### Visual
- [ ] Table text (headers and data cells) meets 4.5:1 contrast ratio against the cell background (3:1 for large text). [1.4.3]
- [ ] Table borders and row separators meet 3:1 contrast ratio when they convey structure. [1.4.11]
- [ ] Sort indicators and other graphical state cues meet 3:1 contrast ratio. [1.4.11]
- [ ] Sorted or selected states are distinguishable by more than color alone. [1.4.1]
- [ ] Focus outline on interactive elements within cells is not removed without replacement. [2.4.7]
- [ ] The focus indicator provides a 3:1 contrast ratio with surrounding content. [1.4.11]
- [ ] Interactive elements within cells meet a minimum touch target of 24x24px. [2.5.8]
- [ ] The table reflows or scrolls horizontally at 320 CSS px without loss of content. [1.4.10]

---

## Design Pattern References
- https://www.w3.org/WAI/ARIA/apg/patterns/table/
- https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/table/

## WCAG 2.2 References
- https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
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
- https://www.w3.org/TR/wai-aria/#table
- https://www.w3.org/TR/wai-aria/#row
- https://www.w3.org/TR/wai-aria/#rowgroup
- https://www.w3.org/TR/wai-aria/#columnheader
- https://www.w3.org/TR/wai-aria/#rowheader
- https://www.w3.org/TR/wai-aria/#cell
- https://www.w3.org/TR/wai-aria/#aria-sort
- https://www.w3.org/TR/wai-aria/#aria-colcount
- https://www.w3.org/TR/wai-aria/#aria-rowcount
- https://www.w3.org/TR/wai-aria/#aria-colindex
- https://www.w3.org/TR/wai-aria/#aria-rowindex
- https://www.w3.org/TR/wai-aria/#aria-colspan
- https://www.w3.org/TR/wai-aria/#aria-rowspan
- https://www.w3.org/TR/wai-aria/#aria-describedby
- https://www.w3.org/TR/wai-aria/#aria-labelledby
- https://www.w3.org/TR/wai-aria/#aria-label
