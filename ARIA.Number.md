# ARIA.Number

A version of [[ARIA.Property]] that accepts numbers.

```js
// Markup is:
// <div id="example-1" aria-valuemax="10.5"></div>
var div = document.getElementById("example-1");
div.aria = new ARIA.Element(div);

div.aria.valuemax; // -> 10.5;
div.aria.valuemax = 13.75;
// Markup is now:
// <div id="example-1" aria-valuemax="13.75"></div>
```

The value can be set using a number or a string. As such, these calls achieve the same thing.

```js
div.aria.valuemax = 123.456;
div.aria.valuemax = "123.456";
```

The value must be parsable as a number. If it is not, a warning will be raised.
If the value cannot be converted into a number, the value `NaN` will be assigned.

```js
div.aria.valuemax = "abc";
// <div id="example-1" aria-valuemax="NaN"></div>
div.aria.valuemax; // -> NaN
```

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-3">
var aria = new ARIA.Element(document.getElementById("example-3"));
aria.valuenow; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.Number**

## Properties that use `ARIA.Number`

- `valuemax`
- `valuemin`
- `valuenow`
