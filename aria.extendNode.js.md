# aria.extendNode.js

Many of the examples in this documentation recommend assigning the instance of [[ARIA.Element]] to the `aria` property of the element. For example:

```js
var div1 = document.getElementById("extend-1");
div1.aria = new ARIA.Element(div1);
```

This keeps the [[ARIA.Element]] instance in a logical place and allows the code to read logically (`div.aria.checked` refers to the `aria-checked` attribute of `div`).

The `aria.extendNode.js` does this automatically.

```js
var div2 = document.getElementById("extend-2");
div2.aria; // -> ARIA.Element
```

The plugin also creates a `role` property as a short-cut for the `role` property from [[ARIA.Element]].

```js
div2.role; // -> []
```

The `aria` properties are lazy-loaded to save on processing power.
