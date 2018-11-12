# ARIA.Integer

A version of [[ARIA.Number]] that only accepts integers.

```js
// Markup is:
// <div id="example-1" aria-colcount="10"></div>
var div = document.getElementById("example-1");

div.aria.colcount; // -> 10;
div.aria.colcount = 13;
// Markup is now:
// <div id="example-1" aria-colcount="13"></div>
```

The value can be set using a number or a string. Any decimals on the value are discarded. As such, these calls achieve the same thing.

```js
div.aria.level = 1;
div.aria.level = "1";
div.aria.level = 1.3;
div.aria.level = 1.8;
```

The value must be parsable as a number. If it is not, a warning will be raised.

```js
div.aria.posinset = "abc";
// warns: "aria.js: 'NaN' is not a valid token for the 'aria-posinset' attribute"
```

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-2">
document.getElementById("example-2").aria.rowspan; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.Number]]
3. **ARIA.Integer**

## Properties that use `ARIA.Integer`

- `aria.colcount`
- `aria.colindex`
- `aria.colspan`
- `aria.level`
- `aria.posinset`
- `aria.rowcount`
- `aria.rowindex`
- `aria.rowspan`
- `aria.setsize`
- `aria.tabindex` ¹

¹ This attribute has a range of accepted values. See [[home]] for more details.
