---
'@spectrum-web-components/combobox': patch
---

**Fixed**: Expose a public `selectedItemValue` getter on `<sp-combobox>` that returns the raw `value` attribute of the selected menu item, distinct from the `value` property which holds the display text (`itemText`).
