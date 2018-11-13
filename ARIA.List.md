# ARIA.List

A version of [[ARIA.Property]] that can contain multiple, unique values which are rendered in the attribute as a space-separated string.

```js
// Markup: <div id="example-1" role="button">
var div = document.getElementById("example-1");

div.role; // -> ["button"]
div.role = "heading";
// Markup is now: <div id="example-1" role="heading">
```

When setting an `AIRA.List`, you can use either a space-separated string or an array of strings. The value is trimmed before being assigned. As a result, the following calls achieve the same thing.

```js
div.role = "menuitem";
div.role = ["menuitem"];
div.role = "  menuitem  ";
div.role = [, "menuitem", ];
div.role = [, "  menuitem  ", ];
```

Only unique values are included.

```js
// Markup: <div id="example-2">
var div = document.getElementById("example-2");

div.aria.relevant = "additions text additions";
// Markup is now: <div id="example-2" aria-relevant="additions text">
```

Please be aware that modifying the returned array does not affect the attribute value. The modified array must be assigned to the `aria` property again.

```js
// Markup: <div id="example-3" role="button">
var div = document.getElementById("example-3");

div.role.push("note");
// Markup is still: <div id="example-3" role="button">

var role = div.role;
role.push("note");
div.role = role;
// Markup is now: <div id="example-3" role="button note">
```

## Default value

Before the attribute has been assigned, the value will be an empty array (`[]`).

```js
// Markup: <div id="example-4">
document.getElementById("example-4").aria.dropeffect; // -> []
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.List**

## Properties that use `ARIA.List`

- `aria.dropeffect` ¹
- `aria.relevant` ¹
- `role` ¹ ²

¹ These attributes have a white-list of accepted tokens. See [[home]] for more details.

² The `role` property is a short-cut for `aria.role`.
