# Breadcrumb — Code Examples

Canonical good and bad HTML code examples for the Breadcrumb component. See [`../Breadcrumb.md`](../Breadcrumb.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

## Good Examples

**Semantic breadcrumb with current page link**

This breadcrumb uses a named navigation landmark, an ordered list, native links, and `aria-current="page"` on the link that represents the current page.

```html
<nav class="breadcrumbs" aria-label="Breadcrumb">
  <ol>
    <li>
      <a href="/">Home</a>
    </li>
    <li>
      <a href="/web/">Web</a>
    </li>
    <li>
      <a href="/checklist-web/breadcrumbs/" aria-current="page">Breadcrumbs</a>
    </li>
  </ol>
</nav>
```

**Current page as static text**

When the current page item is not a link, `aria-current` is optional. The parent pages remain native links in an ordered list inside the named breadcrumb landmark.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/products/">Products</a></li>
    <li><a href="/products/software/">Software</a></li>
    <li>Analytics Suite</li>
  </ol>
</nav>
```

**Breadcrumb named by a visible label**

Use `aria-labelledby` when a visible heading or label names the breadcrumb navigation. The referenced label identifies this navigation landmark as breadcrumbs.

```html
<h2 id="breadcrumb-label">Breadcrumb</h2>
<nav aria-labelledby="breadcrumb-label">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/docs/">Docs</a></li>
    <li><a href="/docs/components/">Components</a></li>
    <li><a href="/docs/components/breadcrumb/" aria-current="page">Breadcrumb</a></li>
  </ol>
</nav>
```

## Bad Examples

**Breadcrumb without a navigation landmark**

This trail is only a generic container. It does not expose a breadcrumb navigation landmark, so users cannot discover it as navigation.

```html
<div class="breadcrumbs">
  <a href="/">Home</a>
  <a href="/docs/">Docs</a>
  <a href="/docs/components/">Components</a>
</div>
```

**Navigation landmark without an accessible name**

A breadcrumb navigation landmark must be named so users can distinguish it from other navigation landmarks on the page.

```html
<nav>
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/docs/">Docs</a></li>
    <li><a href="/docs/components/" aria-current="page">Components</a></li>
  </ol>
</nav>
```

**Current page link missing `aria-current`**

When the current page item is a link, `aria-current="page"` identifies that link as the current page in the breadcrumb set.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/account/">Account</a></li>
    <li><a href="/account/security/">Security</a></li>
  </ol>
</nav>
```

**Multiple current page links**

Only the item representing the current page should be marked current. Marking multiple links as current gives assistive technologies conflicting state information.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/" aria-current="page">Home</a></li>
    <li><a href="/settings/" aria-current="page">Settings</a></li>
    <li><a href="/settings/profile/" aria-current="page">Profile</a></li>
  </ol>
</nav>
```

**Unclear breadcrumb link names**

Breadcrumb link names must make their destinations understandable from the link text or programmatically determined context. Generic labels force users to infer destination from position alone.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/products/">Section</a></li>
    <li><a href="/products/software/" aria-current="page">Page</a></li>
  </ol>
</nav>
```
