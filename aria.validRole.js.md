# aria.validRole.js

Emits warnings whenever a WAI-ARIA attribute is set on an element that requires a specific role. As a result, we recommend you set the `role` before any WAI-ARIA attributes.

## Requirements

This plugin requires both [[aria.tokens.js]] and [[aria.focus.js]].

## New utility functions

This plugin creates 2 new utility functions.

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

    Checks to see if the given element has a role that it needs.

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
    // having one of these roles: 'checkbox', 'option', 'radio', 'switch',
    // 'menuitemcheckbox', 'menuitemradio', 'treeitem'"

    two.aria.role = "checkbox";
    // <span id="tickbox2" role="checkbox"></span>
    two.aria.checked = true;
    // <span id="tickbox2" role="checkbox" aria-checked="true"></span>
    // no warning
    ```

    Please be aware that the WAI-ARIA specs may have the abstract roles listed in the roles list. These will not appear in the warning and they will not be considered valid roles due to a line in the [WAI-ARIA 1.1](https://www.w3.org/TR/wai-aria-1.1/#abstract_roles) specifications:

    > Authors **_MUST NOT_** use abstract roles in content.

## New settings

This plugin creates 2 new settings:

* `ARIA.failOnInvalidRole`

    If this is set to `true` then attempting to set a WAI-ARIA attribute on an element without the correct `role` will fail. The warning will be emitted whether this is `true` or `false`.

    The default value is `false`.

* `ARIA.WARNING_INVALID_ROLE`

    The error message emitted when the element has the incorrect role.

    This message has two placeholders:
    - `{0}`: the attribute being set.
    - `{1}`: the list of valid roles.

## Adding validation rules

The validation rules are stored in `ARIA.validRoles` - an object of attributes to accepted roles. Each key is the normalised attribute (including prefix) and the value is an array of all valid roles.

```js
ARIA.validRoles["aria-checked"];
// -> ["checkbox", "option", "radio", "switch", "menuitemcheckbox",
//    "menuitemradio", "treeitem"]
```

You can change this object at any point but be aware that previous results will not be re-validated.
