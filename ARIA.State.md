# ARIA.State

A version of [[ARIA.Property]] that accepts and returns boolean values. The values can be either boolean literals (`true` or `false`) or strings (`"true"` or `"false"`).

```js
// Markup: <div id="example" aria-busy="true">
var div = document.getElementById("example");

div.aria.busy.get(); // -> true
div.aria.busy = "false";
// Markup is now: <div id="example" aria-busy="false">
div.aria.busy.get(); // -> false
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.State**

## Properties that use `ARIA.State`

- `aria.atomic`
- `aria.busy`
- `aria.disabled`
- `aria.modal`
- `aria.multiline`
- `aria.multiselectable`
- `aria.readonly`
- `aria.required`
