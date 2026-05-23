# Dialog - Code Examples

Canonical good and bad HTML code examples for the Dialog component. See [`../Dialog.md`](../Dialog.md) for the full rule file (ARIA, accessible name, keyboard interaction, color and contrast, and checklist).

## Good Examples

**Native modal dialog with a visible title**

A native `<dialog>` opened with `showModal()` provides the dialog container. The visible heading names the dialog through `aria-labelledby`, and focus returns to the trigger when the dialog closes.

```html
<button type="button" id="open-settings">
  Open notification settings
</button>

<dialog id="settings-dialog"
        aria-modal="true"
        aria-labelledby="settings-dialog-title">
  <h2 id="settings-dialog-title">Notification settings</h2>
  <p>Choose how often you want to receive product updates.</p>

  <form method="dialog">
    <label for="digest-frequency">Digest frequency</label>
    <select id="digest-frequency" name="digest-frequency">
      <option>Daily</option>
      <option>Weekly</option>
      <option>Monthly</option>
    </select>

    <button type="submit" value="cancel">Cancel</button>
    <button type="submit" value="save">Save settings</button>
  </form>
</dialog>

<script>
  const settingsTrigger = document.getElementById('open-settings');
  const settingsDialog = document.getElementById('settings-dialog');

  settingsTrigger.addEventListener('click', () => {
    settingsDialog.showModal();
  });

  settingsDialog.addEventListener('close', () => {
    settingsTrigger.focus();
  });
</script>
```

**Custom modal dialog with a concise description**

A custom container uses `role="dialog"`, `aria-modal="true"`, and a visible title referenced by `aria-labelledby`. The short explanatory paragraph is appropriate for `aria-describedby`.

```html
<div class="dialog-backdrop">
  <div role="dialog"
       aria-modal="true"
       aria-labelledby="profile-dialog-title"
       aria-describedby="profile-dialog-description">
    <h2 id="profile-dialog-title">Edit display name</h2>
    <p id="profile-dialog-description">
      This name appears on comments and shared project activity.
    </p>

    <label for="display-name">Display name</label>
    <input id="display-name" name="display-name" type="text">

    <button type="button">Cancel</button>
    <button type="button">Save</button>
  </div>
</div>
```

**Large-content dialog with static initial focus**

For long or structured content, initial focus can move to a static element near the start of the dialog with `tabindex="-1"`. The dialog omits `aria-describedby` so users can navigate the structure rather than hearing the content flattened into one announcement.

```html
<div role="dialog"
     aria-modal="true"
     aria-labelledby="terms-dialog-title">
  <h2 id="terms-dialog-title" tabindex="-1">Updated terms</h2>
  <p>The updated terms include the following sections.</p>
  <ul>
    <li>Account ownership</li>
    <li>Billing changes</li>
    <li>Data export options</li>
  </ul>

  <button type="button">Close</button>
</div>
```

## Bad Examples

**Dialog container without role or accessible name**

This modal is only a visual overlay. It does not expose dialog semantics, modal state, or a programmatic name.

```html
<div class="modal is-open">
  <h2>Notification settings</h2>
  <button type="button">Close</button>
</div>
```

**`aria-modal` without modal behavior**

This dialog claims to be modal, but content outside the dialog remains reachable. `aria-modal="true"` must match actual focus and interaction behavior.

```html
<div role="dialog"
     aria-modal="true"
     aria-labelledby="newsletter-title">
  <h2 id="newsletter-title">Subscribe to updates</h2>
  <button type="button">Close</button>
</div>

<a href="/pricing">View pricing</a>
```

**Dialog inside an `aria-hidden` ancestor**

Legacy inert-layer implementations must not place the dialog inside content hidden with `aria-hidden="true"`. This hides the dialog from assistive technologies.

```html
<main aria-hidden="true">
  <div role="dialog"
       aria-modal="true"
       aria-labelledby="payment-title">
    <h2 id="payment-title">Update payment method</h2>
    <button type="button">Close</button>
  </div>
</main>
```

**Making the dialog container focusable**

The dialog container itself should not be the initial focus target. Focusing the entire dialog makes focus location hard to perceive and can cause the dialog title and content to be announced as one large string.

```html
<div role="dialog"
     tabindex="0"
     aria-modal="true"
     aria-labelledby="report-title">
  <h2 id="report-title">Export report</h2>
  <p>Select an export format.</p>
  <button type="button">Close</button>
</div>
```

**Using `aria-describedby` for long structured content**

This description points to several paragraphs and a list, so assistive technologies may announce the content as one flattened string. Move initial focus to the title or first paragraph instead.

```html
<div role="dialog"
     aria-modal="true"
     aria-labelledby="release-title"
     aria-describedby="release-notes">
  <h2 id="release-title">Release notes</h2>
  <div id="release-notes">
    <p>This release changes account permissions.</p>
    <p>Review the following updates before continuing.</p>
    <ul>
      <li>Team owners can approve exports.</li>
      <li>Billing admins can view invoices.</li>
      <li>Guests cannot create projects.</li>
    </ul>
  </div>
  <button type="button">Close</button>
</div>
```
