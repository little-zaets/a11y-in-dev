# Grid - Code Examples

Canonical good and bad HTML code examples for the Grid component. See [`../Grid.md`](../Grid.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

**How to read this file:** **Good Examples** show recommended patterns; **Bad Examples** show common mistakes and what to avoid.

## Good Examples

**Layout grid of related links**

A layout grid can group related widgets into one keyboard stop. Only one link is in the page tab sequence at a time; script updates the `tabindex` values as arrow-key navigation moves focus.

```html
<h2 id="related-documents-heading">Related documents</h2>
<div role="grid" aria-labelledby="related-documents-heading">
  <div role="row">
    <span role="gridcell">
      <a href="/aria" tabindex="0">ARIA specification</a>
    </span>
    <span role="gridcell">
      <a href="/core-aam" tabindex="-1">Core accessibility API mappings</a>
    </span>
    <span role="gridcell">
      <a href="/wcag" tabindex="-1">WCAG overview</a>
    </span>
  </div>
  <div role="row">
    <span role="gridcell">
      <a href="/html" tabindex="-1">HTML specification</a>
    </span>
    <span role="gridcell">
      <a href="/svg" tabindex="-1">SVG specification</a>
    </span>
    <span role="gridcell">
      <a href="/wai" tabindex="-1">WAI resources</a>
    </span>
  </div>
</div>
```

**Data grid built on an HTML table**

When the data is tabular and interactive, an HTML table can carry the grid role. Native rows and cells provide the row and cell structure, while roving `tabindex` makes one cell active in the page tab sequence.

```html
<h2 id="transactions-heading">Transactions January 1 through January 6</h2>
<table role="grid" aria-labelledby="transactions-heading">
  <thead>
    <tr>
      <th scope="col">Date</th>
      <th scope="col">Type</th>
      <th scope="col">Description</th>
      <th scope="col">Amount</th>
      <th scope="col">Balance</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td tabindex="0">01-Jan-16</td>
      <td tabindex="-1">Deposit</td>
      <td tabindex="-1">Cash Deposit</td>
      <td tabindex="-1">$1,000,000.00</td>
      <td tabindex="-1">$1,000,000.00</td>
    </tr>
    <tr>
      <td tabindex="-1">02-Jan-16</td>
      <td tabindex="-1">Debit</td>
      <td tabindex="-1">Downtown Grocery</td>
      <td tabindex="-1">$250.00</td>
      <td tabindex="-1">$999,750.00</td>
    </tr>
  </tbody>
</table>
```

**Virtualized data grid with row and column positions**

When only part of a large data set is present, the grid exposes the total row and column counts and provides 1-based row and column positions for the visible subset.

```html
<h2 id="directory-heading">Employee directory</h2>
<div
  role="grid"
  aria-labelledby="directory-heading"
  aria-rowcount="2000"
  aria-colcount="16"
>
  <div role="rowgroup">
    <div role="row" aria-rowindex="1">
      <span role="columnheader" aria-colindex="2">First name</span>
      <span role="columnheader" aria-colindex="3">Last name</span>
      <span role="columnheader" aria-colindex="4">Company</span>
      <span role="columnheader" aria-colindex="9">Phone</span>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row" aria-rowindex="100">
      <span role="gridcell" aria-colindex="2" tabindex="0">Fred</span>
      <span role="gridcell" aria-colindex="3" tabindex="-1">Jackson</span>
      <span role="gridcell" aria-colindex="4" tabindex="-1">Acme, Inc.</span>
      <span role="gridcell" aria-colindex="9" tabindex="-1">555-1234</span>
    </div>
    <div role="row" aria-rowindex="101">
      <span role="gridcell" aria-colindex="2" tabindex="-1">Sara</span>
      <span role="gridcell" aria-colindex="3" tabindex="-1">James</span>
      <span role="gridcell" aria-colindex="4" tabindex="-1">Acme, Inc.</span>
      <span role="gridcell" aria-colindex="9" tabindex="-1">555-1235</span>
    </div>
  </div>
</div>
```

**Selectable grid with row selection**

Selectable rows expose the selected state on the row. A multi-select grid also sets `aria-multiselectable="true"` on the grid container.

```html
<h2 id="plans-heading">Plans</h2>
<div role="grid" aria-labelledby="plans-heading" aria-multiselectable="true">
  <div role="row">
    <span role="columnheader">Plan</span>
    <span role="columnheader">Status</span>
  </div>
  <div role="row" aria-selected="true">
    <span role="gridcell" tabindex="0">Starter</span>
    <span role="gridcell" tabindex="-1">Active</span>
  </div>
  <div role="row" aria-selected="false">
    <span role="gridcell" tabindex="-1">Growth</span>
    <span role="gridcell" tabindex="-1">Available</span>
  </div>
</div>
```

## Bad Examples

**Static data incorrectly marked as a grid**

This is static tabular data with no cell-level interaction or managed focus. Marking it as a grid creates an interactive widget contract that the implementation does not fulfill.

```html
<!-- Bad: static data should be a table, not a grid -->
<table role="grid" aria-label="Office hours">
  <tr>
    <th>Day</th>
    <th>Hours</th>
  </tr>
  <tr>
    <td>Monday</td>
    <td>9:00 AM to 5:00 PM</td>
  </tr>
</table>
```

**Broken row and cell structure**

Grid cells must be contained in rows, and rows must be contained in or owned by the grid or a row group. A flat list of grid cells does not provide the required structure.

```html
<!-- Bad: gridcell elements are not owned by row elements -->
<div role="grid" aria-label="Contacts">
  <span role="gridcell" tabindex="0">Ari</span>
  <span role="gridcell" tabindex="-1">Noa</span>
  <span role="gridcell" tabindex="-1">Maya</span>
</div>
```

**Every item is in the page tab sequence**

A grid should expose one current cell or widget in the page tab sequence. If every widget is tabbable, the grid loses the keyboard efficiency that defines the pattern.

```html
<!-- Bad: every link is tabbable -->
<div role="grid" aria-label="Related documents">
  <div role="row">
    <span role="gridcell"><a href="/aria">ARIA specification</a></span>
    <span role="gridcell"><a href="/wcag">WCAG overview</a></span>
    <span role="gridcell"><a href="/html">HTML specification</a></span>
  </div>
</div>
```

**Missing accessible name**

A grid must have a programmatic name so users know what collection or data set they entered.

```html
<!-- Bad: no accessible name -->
<div role="grid">
  <div role="row">
    <span role="columnheader">Name</span>
    <span role="columnheader">Department</span>
  </div>
  <div role="row">
    <span role="gridcell" tabindex="0">Lee</span>
    <span role="gridcell" tabindex="-1">Engineering</span>
  </div>
</div>
```

