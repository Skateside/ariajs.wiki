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

Limits can be set on `ARIA.Number`. Currently, there are no instances that have this limitation, but there is an attribute made with [[ARIA.Integer]] (sub-class of `ARIA.Number`) that has a limitation.

```js
// Markup is: <div id="example-2">
var number = new ARIA.Number(document.getElementById("element-2"), "data-number");

number.setMin(10);
number.setMax(20);

number.set(15);
// Markup is now: <div id="example-2" data-number="15">
number.set(5);
// warns: "aria.js: The value for the 'data-number' attribute should be at least 10, 5 given"
number.set(25);
// warns: "aria.js: The value for the 'data-number' attribute should be at most 20, 25 given"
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
