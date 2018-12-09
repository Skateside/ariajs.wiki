# ARIA.Property

`ARIA.Property` is the base constructor for all WAI-ARIA attributes in `aria.js`. It takes and returns strings without modifying them (sub-classes can interpret the values and return things other than strings).

```js
// Markup is:
// <div id="example-1" aria-label="abc123"></div>
var div = document.getElementById("example-1");
div.aria = new ARIA.Element(div);

div.aria.label; // -> "abc123";
div.aria.label = "def456";
// Markup is now:
// <div id="example-1" aria-label="def456"></div>
```

## Creating the constructor

The constructor takes 2 parameters:

1. The element being manipulated.
2. The name of the attribute.

```js
var div = document.createElement("div");
var property = new ARIA.Property(div, "data-property");
```

Values can then be set using the `.set()` method and retrieved using the `.get()` method.

```js
property.set("testing");
// div = <div data-property="testing">
property.get(); // -> "testing"
```

Unless otherwise stated, all sub-classes have the same constructor signature.

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-2">
var aria = new ARIA.Element(document.getElementById("example-2"));
aria.sort; // -> null
```

## Hierarchy

1. **ARIA.Property**

## Properties that use `ARIA.Property`

- `autocomplete`
- `current`
- `haspopup`
- `invalid`
- `keyshortcuts`
- `label`
- `live`
- `orientation`
- `placeholder`
- `roledescription`
- `sort`
- `valuetext`
