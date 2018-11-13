# ARIA.Number

A version of [[ARIA.Property]] that accepts numbers.

```js
// Markup is:
// <div id="example-1" aria-valuemax="10.5"></div>
var div = document.getElementById("example-1");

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

```js
div.aria.valuemax = "abc";
// warns: "aria.js: 'NaN' is not a valid token for the 'aria-valuemax' attribute"
```

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-3">
document.getElementById("example-3").aria.valuenow; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.Number**

## Properties that use `ARIA.Number`

- `aria.valuemax`
- `aria.valuemin`
- `aria.valuenow`
