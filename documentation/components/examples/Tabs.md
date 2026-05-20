# Tabs — Code Examples

Canonical good and bad HTML code examples for the Tabs component. See [`../Tabs.md`](../Tabs.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

## Good Examples

**Automatic activation tabs (recommended)**

The active tab has `aria-selected="true"` and `tabindex="0"`; inactive tabs have `aria-selected="false"` and `tabindex="-1"`. Each tab's `aria-controls` points to its panel; each panel's `aria-labelledby` points back to its tab. The tablist has an accessible name via `aria-labelledby`.

```html
<div class="tabs">
  <div role="tablist">
    <button role="tab"
            aria-selected="true"
            aria-controls="alpha-tab"
            id="alpha">
            Alpha
    </button>
    <button role="tab"
            aria-selected="false"
            aria-controls="bravo-tab"
            id="bravo"
            tabindex="-1">
            Bravo
    </button>
    <button role="tab"
            aria-selected="false"
            aria-controls="charlie-tab"
            id="charlie"
            tabindex="-1">
            Charlie
    </button>
  </div>
  <div role="tabpanel"
       id="alpha-tab"
       aria-labelledby="alpha"
       tabindex="0">
    <p>Alpha is the first letter of the NATO alphabet</p>
  </div>
  <div role="tabpanel"
       id="bravo-tab"
       aria-labelledby="bravo"
       tabindex="0"
       hidden>
    <p>Bravo is the second letter of the NATO alphabet</p>
  </div>
  <div role="tabpanel"
       id="charlie-tab"
       aria-labelledby="charlie"
       tabindex="0"
       hidden>
    <p>Charlie is the third letter of the NATO alphabet</p>
  </div>
</div>
```

**Manual activation tabs**

In manual activation mode, arrow keys move focus between tabs without displaying their panels. The user must press Enter or Space to activate the focused tab. `aria-selected` does not change on arrow key focus movement — it only changes on activation.

```html
<div>
  <h2 id="settings-label">Account Settings</h2>
  <div role="tablist" aria-labelledby="settings-label">
    <button role="tab"
            aria-selected="true"
            aria-controls="profile-panel"
            id="profile-tab">
      Profile
    </button>
    <button role="tab"
            aria-selected="false"
            aria-controls="billing-panel"
            id="billing-tab"
            tabindex="-1">
      Billing
    </button>
    <button role="tab"
            aria-selected="false"
            aria-controls="security-panel"
            id="security-tab"
            tabindex="-1">
      Security
    </button>
  </div>
  <div role="tabpanel"
       id="profile-panel"
       aria-labelledby="profile-tab">
    <!-- Profile content -->
  </div>
  <div role="tabpanel"
       id="billing-panel"
       aria-labelledby="billing-tab"
       hidden>
    <!-- Billing content -->
  </div>
  <div role="tabpanel"
       id="security-panel"
       aria-labelledby="security-tab"
       hidden>
    <!-- Security content -->
  </div>
</div>
```

## Bad Examples

**`role="tab"` elements outside `role="tablist"`**

Tabs placed directly in the document without a `tablist` container violate the required context role. Assistive technologies expect `role="tab"` to appear within `role="tablist"`. Without this containment, the tab/panel relationship is not communicated correctly.

```html
<!-- ❌ Tabs not contained within a tablist -->
<div>
  <button role="tab" aria-selected="true" aria-controls="panel-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1">Content 1</div>
<div role="tabpanel" id="panel-2" hidden>Content 2</div>
```

**Using `aria-hidden` to hide inactive panels**

Setting `aria-hidden="true"` on inactive panels removes them from the accessibility tree but does not prevent keyboard interaction with their content. Users can still Tab into hidden panel content. Use the `hidden` attribute or `display: none` to fully remove inactive panels from both the accessibility tree and the interaction model.

```html
<!-- ❌ Inactive panel hidden with aria-hidden — keyboard users can still reach its content -->
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" aria-hidden="true">
  <a href="/billing">Manage billing</a>
</div>
```

**Missing `aria-controls` and `aria-labelledby` connections**

Tabs without `aria-controls` and panels without `aria-labelledby` have no programmatic relationship. Screen reader users cannot navigate from a tab to its panel or understand which tab labels which panel.

```html
<!-- ❌ No aria-controls on tabs, no aria-labelledby on panels -->
<div role="tablist" aria-label="Account">
  <button role="tab" aria-selected="true" id="tab-1">Profile</button>
  <button role="tab" aria-selected="false" id="tab-2" tabindex="-1">Billing</button>
</div>
<div role="tabpanel">Profile content</div>
<div role="tabpanel" hidden>Billing content</div>
```

**Buttons without `role="tab"` and a container without `role="tablist"`**

A visually styled tab component built with plain `<button>` elements inside a `<div>` has no tab semantics. Assistive technologies announce this as a group of buttons with no relationship to the panels below. The tab/tablist/tabpanel role structure must be explicit.

```html
<!-- ❌ No ARIA roles — announced as buttons, not tabs -->
<div class="tab-bar">
  <button class="tab active" onclick="show('panel-1')">Profile</button>
  <button class="tab" onclick="show('panel-2')">Billing</button>
  <button class="tab" onclick="show('panel-3')">Security</button>
</div>
<div class="panel" id="panel-1">Profile content</div>
<div class="panel" id="panel-2" style="display:none">Billing content</div>
<div class="panel" id="panel-3" style="display:none">Security content</div>
```

**Missing accessible name on the tab list**

A `tablist` without an accessible name gives screen reader users no context for what the tabs as a group represent. Every `tablist` must have an accessible name via `aria-label` or `aria-labelledby`.

```html
<!-- ❌ No aria-label or aria-labelledby on the tablist -->
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1" id="tab-1">Overview</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2" id="tab-2" tabindex="-1">Details</button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">Overview content</div>
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" hidden>Details content</div>
```
