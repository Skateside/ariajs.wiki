# aria.flowfrom.js

Adds support for the [Microsoft proprietary `x-ms-aria-flowfrom` attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/x-ms-aria-flowfrom). The property is an instance of [[ARIA.Reference]].

```js
// Markup is:
// <div id="one"></div>
// <div id="two"></div>
var aria = new ARIA.Element(document.getElementById("two"));
aria.flowfrom = document.getElementById("one");
// Now markup is:
// <div id="two" x-ms-aria-flowfrom="one"></div>
aria.flowfrom; // -> <div id="one">
```
