# aria.focus.js

Adds a utility function for checking whether or not an element should be naturally focusable.

```js
// Markup is:
// <a href="#" id="one"></a>
// <div id="two"></div>
// <div id="three" tabindex="-1"></div>

ARIA.isFocusable(document.getElementById("one")); // -> true
ARIA.isFocusable(document.getElementById("two")); // -> false
ARIA.isFocusable(document.getElementById("three")); // -> true
```

This can be used as a check before assigning [an element's tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex) so any existing tab order isn't modified.

```js
var element = document.getElementById("example");

if (!ARIA.isFocusable(element)) {
    element.tabIndex = -1;
}
```

The `isFocusable` method works by checking the element against a CSS selector of elements that are already part of the tab order by default. The CSS selector itself is stored as the property `ARIA.focusable` and can be modified if necessary. The checking is done with a new utility function called `ARIA.is` in keeping with `aria.js`'s policy of not interacting with the DOM directly so future developers can work with a **virtual DOM** (as well as acting as a fall-back for older browsers that don't understand [Element#matches](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches)).

```js
var div = document.querySelector("div");
ARIA.is(div, "div"); // -> true
ARIA.is(div, "span"); // -> false
```
