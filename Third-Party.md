# Using `aria.js` as a third-party

By default, `aria.js` will modify the DOM and create a global variable. This can be mitigated and/or undone using 3 simple steps.

1. Use `aria.noExtend.js` instead of `aria.js`

    In the `dist` folder you will find both versions as well as minified variants (`aria.noExtend.min.js` instead of `aria.min.js`). The "noExtend" versions are the same as the main files, except that the `aria` and `role` properties aren't added to `Node.prototype` (the file is also slightly smaller as a result).

2. Use `ARIA.Element` instead of the `aria` property.

    The `aria` property is just a wrapper for `ARIA.Element` with the DOM node already passed to the constructor. As such, you can get the same functionality by creating your own instance of `ARIA.Element`.

    ```js
    // <div id="my-div">
    var aria = new ARIA.Element(document.getElementById("my-div"));

    aria.label = "Hello world";
    // <div id="my-div" aria-label="Hello world">
    ```

    The `aria` property has a `role` property which will manipulate the element's `role` attribute.

    ```js
    aria.role = "button";
    // <div id="my-div" aria-label="Hello world" role="button">
    ```

3. Remove the global variable using `ARIA.restorePrevious()`

    The various flavours of `aria.js` create a global variable called `ARIA` which contains the constructors and utility functions. You can remove this variable and restore the previous version using `ARIA.restorePrevious()`.

    ```js
    var ARIA = "I am previous";

    // Include aria.js here

    ARIA; // -> aria.js
    var myAria = ARIA.restorePrevious();
    ARIA; // -> "I am previous";
    myAria; // -> aria.js
    ```

    You can check to see whether or not this is needed using `ARIA.getPrevious()`.

    ```js
    var ARIA = "I am previous";

    // Include aria.js here

    ARIA; // -> aria.js
    ARIA.getPrevious(); // -> "I am previous";
    ```

    However, unless you're trying to ensure that a global version of `aria.js` exists, use `ARIA.restorePrevious()`.

Here is a module pattern that you can use when creating third-party scripts which rely on `aria.js`:

```html
<script src="path/to/aria.noExtend.min.js"></script>
<script>
(function (ARIA) {

    "use strict";

    // You code here.

}(ARIA.restorePrevious()));
</script>
```

## Checking for pre-existing versions of `aria.js`

Since `aria.js` creates a global variable, you can test against that to see if a version of `aria.js` already exists. Whenever I write plugins, I usually check for `ARIA` and a known property (either something I'm going to use or a generic property). Here's an example:

```js
if (window.ARIA && ARIA.VERSION) {
    // aria.js exists.
}
```
