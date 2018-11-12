# ARIA.Property

`ARIA.Property` is the base constructor for all WAI-ARIA attributes in `aria.js`. It takes and returns strings without modifying them (sub-classes can interpret the values and return things other than strings).

```js
// Markup is:
// <div id="example-1" aria-label="abc123"></div>
var div = document.getElementById("example-1");

div.aria.label; // -> "abc123";
div.aria.label = "def456";
// Markup is now:
// <div id="example-1" aria-label="def456"></div>
```

## White-listing properties

As an attribute is created, it accepts a white-list of valid tokens from `ARIA.tokens`. If tokens exists and a developer attempts to set a value that's not in the white-list, a warning is issued.

```js
// White-list for "aria-live" is "off", "assertive" and "polite"
div.aria.live = "probably";
// warns: "aria.js: 'probably' is not a valid token for the 'aria-live' attribute"
```

Modifying the values in `ARIA.tokens` will allow the value to pass validation.

```js
ARIA.tokens["aria-live"].push("abc");
div.aria.live = "abc";
// Markup is now: <div id="example-1" aria-label="def456" aria-live="abc">
```

## Creating the constructor

The constructor takes 3 parameters:

1. The element being manipulated.
2. The name of the attribute.
3. A white-list of tokens (optional).

The white-list is usually a reference to an entry in `ARIA.tokens`.

```js
var div = document.createElement("div");
var property = new ARIA.Property(div, "data-property");
var ariaSort = new ARIA.Property(div, "aria-sort", ARIA.tokens["aria-sort"]);
```

Values can then be set using the `.set()` method and retrieved using the `.get()` method.

```js
property.set("testing");
// div = <div data-property="testing">
property.get(); // -> "testing"

ariaSort.set("ascending");
// div = <div data-property="testing" aria-sort="ascending">
ariaSort.set("meh");
// warns: "aria.js: 'meh' is not a valid token for the 'aria-sort' attribute"
```

Unless otherwise stated, all sub-classes have the same constructor signature.

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-2">
document.getElementById("example-2").aria.sort; // -> null
```

## Hierarchy

1. **ARIA.Property**

## Properties that use `ARIA.Property`

- `aria.autocomplete` ¹
- `aria.current` ¹
- `aria.haspopup` ¹
- `aria.invalid` ¹
- `aria.keyshortcuts`
- `aria.label`
- `aria.live` ¹
- `aria.orientation` ¹
- `aria.placeholder`
- `aria.roledescription`
- `aria.sort` ¹
- `aria.valuetext`

¹ These attributes have a white-list of accepted tokens. See [[home]] for more details.
