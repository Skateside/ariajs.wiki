# ARIA.State

A version of [[ARIA.Property]] that accepts and returns boolean values. The values can be either boolean literals (`true` or `false`) or strings (`"true"` or `"false"`).

```js
// Markup: <div id="example-1" aria-busy="true">
var div = document.getElementById("example-1");
div.aria = new ARIA.Element(div);

div.aria.busy; // -> true
div.aria.busy = "false";
// Markup is now: <div id="example-1" aria-busy="false">
div.aria.busy; // -> false
```

Unlike most [[ARIA.Property]] instances, `ARIA.State` breaks the reference link to `ARIA.tokens`. As such, adding to `ARIA.tokens` for any of the properties that use `ARIA.State` (or its sub-classes [[ARIA.Tristate]] and [[ARIA.UndefinedState]]) will not modify the white-list of valid tokens for those properties.

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-2">
var aria = new ARIA.Element(document.getElementById("example-2"));
aria.atomic; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.State**

## Properties that use `ARIA.State`

- `atomic`
- `busy`
- `disabled`
- `modal`
- `multiline`
- `multiselectable`
- `readonly`
- `required`
