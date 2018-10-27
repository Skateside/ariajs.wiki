# ARIA.Tristate

A version of [[ARIA.State]] that also allows for the value `"mixed"`. The `.get()` method will either return a boolean or `"mixed"`.

```js
// Markup: <div id="example" aria-checked="true">
var div = document.getElementById("example");

div.aria.checked.get(); // -> true
div.aria.checked = "mixed";
// Markup is now: <div id="example" aria-checked="mixed">
div.aria.checked.get(); // -> "mixed"
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.State]]
3. **ARIA.Tristate**

## Properties that use `ARIA.Tristate`

- `aria.checked`
- `aria.pressed`
