# ARIA.UndefinedState

A version of [[ARIA.State]] that also allows the value to be `undefined`. Either the `undefined` literal or the string `"undefined"` will be accepted. The value can return `undefined`.

```js
// Markup: <div id="example-1">
var div = document.getElementById("example-1");
div.aria = new ARIA.Element(div);

div.aria.grabbed = "undefined";
// Markup is now: <div id="example-1" aria-grabbed="undefined">
div.aria.grabbed; // -> undefined
div.aria.grabbed = true;
// Markup is now: <div id="example-1" aria-grabbed="true">
div.aria.grabbed; // -> true
```

## Default value

Before the attribute has been assigned, the value will be `null`. Be sure to check against `null` with strict equality (`===`) so that you do not confuse `null` (attribute not set) with `undefined` (attribute value is `"undefined"`).

```js
// Markup: <div id="example-2">
var aria = new ARIA.Element(document.getElementById("example-2"));
aria.expanded; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.State]]
3. **ARIA.UndefinedState**

## Properties that use `ARIA.UndefinedState`

- `expanded`
- `grabbed`
- `hidden`
- `selected`
