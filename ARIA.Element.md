# ARIA.Element

`ARIA.Element` is the main interface for `aria.js`. It takes a single argument: the element being manipulated. The instance can be stored in any variable, but a convention I use is to store it as the `aria` property of the element itself. Not only does this keep the instance in a logical place, it allows the code to "read" logically (i.e. `div.aria.checked` is referring to the "aria-checked" attribute of "div").

```js
// Markup is:
// <div id="one"></div>
var div = document.getElementById("one");
div.aria = new ARIA.Element(div);
```

The instance has a property for each of the WAI-ARIA attributes. The property name is the attribute without the "aria-" prefix. The only exception is the `role` property which related to the `role` attribute. Each property is an instance of one of the `aria.js` constructors - check the [[Home]] page for a comprehensive list.

```js
div.aria.label = "Something descriptive";
// Markup is now:
// <div id="one" aria-label="Something descriptive"></div>
div.aria.label; // -> "Something descriptive"
```

The instances of the constructors are all lazy loaded as they're needed. Since there are almost 50 attributes supported out-of-the-box, the lazy-loading prevents unnecessary processing.

By default, the properties are managed using the ES6 [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) function. For browsers that don't understand Proxy, a fall-back based on `requestAnimationFrame` (which has a fall-back based on `setTimeout`) is used.

`ARIA.Element` uses a `MutationObserver` to keep track of changes made directly on the element. You can disconnect this observer using the `disconnectAttributes` method.


