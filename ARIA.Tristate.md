# ARIA.Tristate

A version of [[ARIA.State]] that also allows for the value `"mixed"`. The value will either return a boolean or `"mixed"`.

```js
// Markup: <div id="example-1" aria-checked="true">
var div = document.getElementById("example-1");
div.aria = new ARIA.Element(div);

div.aria.checked; // -> true
div.aria.checked = "mixed";
// Markup is now: <div id="example" aria-checked="mixed">
div.aria.checked; // -> "mixed"
```

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-2">
var aria = new ARIA.Element(document.getElementById("example-2"));
aria.pressed; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.State]]
3. **ARIA.Tristate**

## Properties that use `ARIA.Tristate`

- `checked`
- `pressed`
