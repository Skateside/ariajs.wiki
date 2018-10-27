# ARIA.UndefinedState

A version of [[ARIA.State]] that also allows the value to be `undefined`. Either the `undefined` literal or the string `"undefined"` will be accepted. If no arguments are passed to the `.set()` method, it is treated as though `undefined` was passed. The `.get()` method can return `undefined`.

```js
// Markup: <div id="example">
var div = document.getElementById("example");

div.aria.checked.get(); // -> ""
div.aria.checked = undefined;
// Markup is now: <div id="example" aria-hidden="undefined">
div.aria.checked.get(); // -> undefined
div.aria.checked = true;
// Markup is now: <div id="example" aria-hidden="true">
div.aria.checked.get(); // -> true
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.State]]
3. **ARIA.UndefinedState**

## Properties that use `ARIA.UndefinedState`

- `aria.expanded`
- `aria.grabbed`
- `aria.hidden`
- `aria.selected`
