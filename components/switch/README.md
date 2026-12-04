# Switch

Turns one setting on or off, applied straight away. Plain HTML and CSS: no JavaScript, no build
step.

- **CRD:** [`docs/crd/Switch_CRD.md`](../../docs/crd/Switch_CRD.md), the requirements this is built
  and tested against
- **Figma:** [`forms/switch`](https://www.figma.com/design/uLgeOTM7sj67wDOddePghU/?node-id=2010-505)

## Use it

Load the tokens, then the component:

```html
<link rel="stylesheet" href="tokens/tokens.css">
<link rel="stylesheet" href="components/switch/switch.css">
```

With a visible label:

```html
<label class="ds-switch">
  <span class="ds-switch__label">Wi-Fi</span>
  <input class="ds-switch__input" type="checkbox" role="switch" checked>
</label>
```

Label off, where the row or card names the setting. It still needs an accessible name:

```html
<span id="weekly-label">Weekly report emails</span>
<label class="ds-switch">
  <input class="ds-switch__input" type="checkbox" role="switch" aria-labelledby="weekly-label">
</label>
```

Disabled: add `disabled` to the input. Dark: Dark follows the system setting, or set
`data-theme="dark"` on any container.

The label's font is Poppins (`--font-family-body`). Load it on your page; the component doesn't.

## Files

| File | What it is |
|---|---|
| `switch.css` | The component |
| `demo.html` | Examples: a settings list, table rows, Dark |
| `test.html` | The tests, named by CRD statement ID. Open it in a browser to run them |
