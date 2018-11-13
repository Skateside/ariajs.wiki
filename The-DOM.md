# How `aria.js` Interacts with the DOM

All DOM interactions are abstracted through a few methods on the `ARIA` variable. The methods and their signatures are:

- `ARIA.getAttribute(element, name)`

    Gets the value of the attribute `name` from `element`. A wrapper for [`Element.getAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute)

- `ARIA.setAttribute(element, name, value)`

    Sets the value of the attribute `name` on `element` to `value`. A wrapper for 
    [`Element.setAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute)

- `ARIA.hasAttribute(element, name)`

    Checks to see if `element` has the attribute `name`. A wrapper for [`Element.hasAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttribute)

- `ARIA.removeAttribute(element, name)`

    Removes the attribute `name` from `element`. A wrapper for [`Element.removeAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttribute)

- `ARIA.getById(id)`

    Gets the element with the ID `id`. A wrapper for [`document.getElementById`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)

If you are working with a virtual DOM, you may need to modify these functions to understand your element objects or to do DOM lookups.

## How `aria.js` Modifies the DOM

`aria.js` adds 2 properties to `Node.prototype`:

- `Node.aria` is an instance of [[ARIA.Element]]
- `Node.role` is a short-cut to `Node.aria.role`

These are only added when using the main flavour of `aria.js`, the "noExtend" version does not add these properties (see the [[Third Party]] page).

The names are defined using `ARIA.extendDOM`. If you want to change them, include the "noExtend" version of `aria.js`, modify this property and then include the "extendNode" plugin.

```html
<script src="path/to/aria.noExtend.min.js"></script>
<script>
// This property defines the "aria" property.
ARIA.extendDOM.aria = "myaria";

// This property defines the "role" short-cut.
ARIA.extendDOM.role = "myrole";
</script>
<script src="path/to/aria.extendNode.min.js"></script>
```

The property values have to be a string or the "extendNode" plugin won't add the properties. Properties are trimmed by the plugin and they cannot be the same. The "role" short-cut won't be added if "aria" isn't added.
