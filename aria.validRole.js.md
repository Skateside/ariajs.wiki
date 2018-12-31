# aria.validRole.js

Emits warnings whenever a WAI-ARIA attribute is set on an element that requires a specific role. As a result, we recommend you set the `role` before any WAI-ARIA attributes.

## Requirements

This plugin requires [[aria.tokens.js]]. If you need to support IE11 and don't have a polyfill for [Element#closest](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest) then this plugin will also require [[aria.focus.js]].

## New utility functions

This plugin creates 3 new utility functions.

* `ARIA.makeRoleSelector`

    ```js
    /**
     * @param  {Array.<String>} roles
     *         Roles to convert into a CSS selector.
     * @return {String}
     *         CSS selector that matches any of the roles.
     */
    ```

    Converts the given array of strings into a CSS selector that matches any of them.

    ```js
    ARIA.makeRoleSelector(["button", "heading"]);
    // -> '[role~="button"],[role~="heading"]'
    ```

* `ARIA.closest`

    ```js
    /**
     * @param  {Element} element
     *         Starting element.
     * @param  {String} selector
     *         CSS selector of the element to find.
     * @return {Element|null}
     *         Either the closest element or null if the element can't be found.
     */
    ```

    Finds the closest element to the given element that matches the given CSS selector. Since the given element is checked first, it may be returned. If a matching element cannot be found, `null` is returned. This is a wrapper/fall-back for [Element#closest](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest).

    ```js
    // Markup is:
    // <html>
    //     <body>
    //         <div class="one">
    //             <article class="two">
    //                 <span id="the-span"></span>
    //             <article>
    //         </div>
    //     </body>
    // </html>
    var span = document.querySelector("span");
    ARIA.closest(span, "span"); // -> <span id="the-span">
    ARIA.closest(span, "[class]"); // -> <article class="two">
    ARIA.closest(span, ".one"); // -> <div class="one">
    ```

* `ARIA.isRoleValid`

    ```js
    /**
     * @param  {Element} element
     *         Element to check.
     * @param  {String} attribute
     *         Attribute to check.
     * @return {Boolean}
     *         false if the element or parent does not have the correct role and
     *         ARIA.failOnInvalidRole is set to true. In all other cases, this
     *         will be true.
     */
    ```

    Checks to see if the given element has a role that is needs or that it has a parent with an appropriate role.

    ```js
    // Markup is:
    // <span id="tickbox1"></span>
    // <span id="tickbox2"></span>
    var one = document.getElementById("tickbox1");
    one.aria = new ARIA.Element(one);
    var two = document.getElementById("tickbox2");
    two.aria = new ARIA.Element(two);

    one.aria.checked = true;
    // <span id="tickbox1" aria-checked="true"></span>
    // warns: "The 'aria-checked' attribute should be applied to an element
    // having one of these roles: 'checkbox', 'option', 'radio', 'switch'"

    two.aria.role = "checkbox";
    // <span id="tickbox2" role="checkbox"></span>
    two.aria.checked = true;
    // <span id="tickbox2" role="checkbox" aria-checked="true"></span>
    // no warning
    ```

## New settings

This plugin creates 3 new settings:

* `ARIA.failOnInvalidRole`

    If this is set to `true` then attempting to set a WAI-ARIA attribute on an element without the correct `role` will fail. The warning will be emitted whether this is `true` or `false`.

    The default value is `false`.

* `ARIA.WARNING_INVALID_ROLE`

    The error message emitted when the element has the incorrect role.

    This message has two placeholders:
    - `{0}`: the attribute being set.
    - `{1}`: the list of valid roles.

* `ARIA.WARNING_INVALID_PARENT_ROLE`

    The error message emitted when the element doesn't have a parent with the correct role.

    This message has two placeholders:
    - `{0}`: the attribute being set.
    - `{1}`: the list of valid roles.
