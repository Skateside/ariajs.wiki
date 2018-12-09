# Using `aria.js` as a third-party

By default, `aria.js` will create a global variable (`ARIA`), replacing the previous value with the latest library's version. The examples in this documentation also encourage you to assign the instance created by [[ARIA.Element]] to an `aria` property on the element for ease of reference. When using `aria.js` as a third-party, there are 3 things you should consider.

1. Don't assign the `aria` property.

    Simply store the instance of [[ARIA.Element]] in another value. Although this isn't necessary, it's wise to leave as small a foot-print as possible when writing third-party scripts.

    ```js
    var aria = new ARIA.Element(document.getElementById("my-div"));
    ```

2. Don't include the `aria.extendNode.js` plugin.

    The `aria.extendNode.js` plugin will add the `aria` property to elements automatically. In keeping with the previous point, simply don't include this plugin.

3. Remove the global variable using `ARIA.restorePrevious()`

    `aria.js` creates a global variable called `ARIA` which contains the constructors and utility functions. You can remove this variable and restore the previous version using `ARIA.restorePrevious()`.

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

    // Your code here.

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
