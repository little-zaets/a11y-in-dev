# Table — Code Examples

Canonical good and bad HTML code examples for the Table component. See [`../Table.md`](../Table.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

**How to read this file:** **Good Examples** show recommended patterns; **Bad Examples** show common mistakes and what to avoid.

## Good Examples

**Semantic HTML table with caption and scoped headers (recommended)**

A native `<table>` element with a `<caption>` providing the accessible name. Column headers use `<th scope="col">` and row headers use `<th scope="row">`, enabling screen readers to announce the correct header when navigating any cell.

```html
<table>
  <caption>Students enrolled in WAI-ARIA 101</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Company</th>
      <th scope="col">Email</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Jane Doe</th>
      <td>Acme Corp</td>
      <td>jane@example.com</td>
    </tr>
    <tr>
      <th scope="row">John Smith</th>
      <td>Widget Inc</td>
      <td>john@example.com</td>
    </tr>
  </tbody>
</table>
```

**Complex table with multiple headers per data cell**

For complex data tables where each data cell relates to multiple headers, `scope` alone may not express every relationship. This native table uses `id` on header cells and `headers` on data cells so each value is associated with its location, bedroom count, and accommodation type.

```html
<table>
  <caption>Availability of holiday accommodation</caption>
  <thead>
    <tr>
      <td></td>
      <th id="stud" scope="col">Studio</th>
      <th id="apt" scope="col">
        <abbr title="Apartment">Apt</abbr>
      </th>
      <th id="chal" scope="col">Chalet</th>
      <th id="villa" scope="col">Villa</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th id="par" colspan="5" scope="colgroup">Paris</th>
    </tr>
    <tr>
      <th id="pbed1" headers="par">1 bedroom</th>
      <td headers="par pbed1 stud">11</td>
      <td headers="par pbed1 apt">20</td>
      <td headers="par pbed1 chal">25</td>
      <td headers="par pbed1 villa">23</td>
    </tr>
    <tr>
      <th id="pbed2" headers="par">2 bedroom</th>
      <td headers="par pbed2 stud">-</td>
      <td headers="par pbed2 apt">43</td>
      <td headers="par pbed2 chal">52</td>
      <td headers="par pbed2 villa">32</td>
    </tr>
    <tr>
      <th id="pbed3" headers="par">3 bedroom</th>
      <td headers="par pbed3 stud">-</td>
      <td headers="par pbed3 apt">13</td>
      <td headers="par pbed3 chal">15</td>
      <td headers="par pbed3 villa">40</td>
    </tr>
    <tr>
      <th id="rome" colspan="5" scope="colgroup">Rome</th>
    </tr>
    <tr>
      <th id="rbed1" headers="rome">1 bedroom</th>
      <td headers="rome rbed1 stud">13</td>
      <td headers="rome rbed1 apt">21</td>
      <td headers="rome rbed1 chal">22</td>
      <td headers="rome rbed1 villa">3</td>
    </tr>
    <tr>
      <th id="rbed2" headers="rome">2 bedroom</th>
      <td headers="rome rbed2 stud">-</td>
      <td headers="rome rbed2 apt">23</td>
      <td headers="rome rbed2 chal">43</td>
      <td headers="rome rbed2 villa">30</td>
    </tr>
    <tr>
      <th id="rbed3" headers="rome">3 bedroom</th>
      <td headers="rome rbed3 stud">-</td>
      <td headers="rome rbed3 apt">16</td>
      <td headers="rome rbed3 chal">32</td>
      <td headers="rome rbed3 villa">40</td>
    </tr>
  </tbody>
</table>
```

**Table with sortable column and aria-sort**

A table with a sortable column. The active sort column header has `aria-sort="ascending"` to communicate the current sort direction. The sort button inside the header provides the interactive control. Other sortable headers use `aria-sort="none"`.

```html
<table aria-labelledby="table-heading">
  <caption id="table-heading">Employee directory</caption>
  <thead>
    <tr>
      <th scope="col" aria-sort="ascending">
        <button>Name</button>
      </th>
      <th scope="col" aria-sort="none">
        <button>Department</button>
      </th>
      <th scope="col">Email</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Alice Johnson</th>
      <td>Engineering</td>
      <td>alice@example.com</td>
    </tr>
    <tr>
      <th scope="row">Bob Williams</th>
      <td>Design</td>
      <td>bob@example.com</td>
    </tr>
  </tbody>
</table>
```

**ARIA table using div elements**

When native HTML table elements cannot be used (e.g., due to framework constraints), ARIA roles replicate the table structure. The container uses `role="table"` with `aria-label`. Row groups, rows, column headers, and cells each carry their respective roles.

```html
<div role="table" aria-label="Conference schedule">
  <div role="rowgroup">
    <div role="row">
      <span role="columnheader">Time</span>
      <span role="columnheader">Session</span>
      <span role="columnheader">Speaker</span>
    </div>
  </div>
  <div role="rowgroup">
    <div role="row">
      <span role="cell">9:00 AM</span>
      <span role="cell">Opening Keynote</span>
      <span role="cell">Dr. Smith</span>
    </div>
    <div role="row">
      <span role="cell">10:30 AM</span>
      <span role="cell">Accessibility Workshop</span>
      <span role="cell">Jane Doe</span>
    </div>
  </div>
</div>
```

**Table wrapped in figure with figcaption**

A `<figure>` element provides an additional visible caption context. The table still uses its own `<caption>` for its accessible name, and the `<figcaption>` labels the figure.

```html
<figure>
  <figcaption>Table 1: Quarterly revenue by region (in thousands)</figcaption>
  <table>
    <caption>Quarterly revenue by region</caption>
    <thead>
      <tr>
        <th scope="col">Region</th>
        <th scope="col">Q1</th>
        <th scope="col">Q2</th>
        <th scope="col">Q3</th>
        <th scope="col">Q4</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">North</th>
        <td>$120</td>
        <td>$135</td>
        <td>$142</td>
        <td>$158</td>
      </tr>
      <tr>
        <th scope="row">South</th>
        <td>$98</td>
        <td>$104</td>
        <td>$110</td>
        <td>$121</td>
      </tr>
    </tbody>
  </table>
</figure>
```

## Bad Examples

**Table used for layout**

Using a `<table>` element purely for visual layout forces screen readers to announce content as tabular data, confusing users. The content below has no meaningful row-column relationship.

```html
<!-- Bad: table used for layout -->
<table>
  <tr>
    <td><img src="logo.png" alt="Company logo"></td>
    <td><h1>Welcome to Our Site</h1></td>
  </tr>
  <tr>
    <td>Navigation links here</td>
    <td>Main content here</td>
  </tr>
</table>
```

**Missing scope on header cells**

Without `scope`, assistive technologies cannot reliably associate header cells with their data cells, especially in complex tables. Users navigating cells will not hear the relevant header announced.

```html
<!-- Bad: th elements without scope -->
<table>
  <caption>Product prices</caption>
  <thead>
    <tr>
      <th>Product</th>
      <th>Price</th>
      <th>Stock</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Widget A</td>
      <td>$10.00</td>
      <td>42</td>
    </tr>
  </tbody>
</table>
```

**Table without accessible name**

A table with no `<caption>`, `aria-label`, or `aria-labelledby` has no accessible name. Screen readers announce it as "table" with no context for what data it contains, making it difficult for users to understand its purpose.

```html
<!-- Bad: no caption or aria-label -->
<table>
  <thead>
    <tr>
      <th scope="col">Date</th>
      <th scope="col">Event</th>
      <th scope="col">Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Jan 15</td>
      <td>Team Meeting</td>
      <td>Room 301</td>
    </tr>
  </tbody>
</table>
```

**ARIA table with missing structural roles**

When building an ARIA table, omitting required roles (e.g., `role="row"` or `role="cell"`) breaks the table's structure for assistive technologies. Screen readers cannot navigate cells or announce headers.

```html
<!-- Bad: missing role="row" and role="cell" -->
<div role="table" aria-label="Tasks">
  <div role="rowgroup">
    <div role="row">
      <span role="columnheader">Task</span>
      <span role="columnheader">Status</span>
    </div>
  </div>
  <div role="rowgroup">
    <div>
      <span>Fix bug #123</span>
      <span>In progress</span>
    </div>
  </div>
</div>
```

