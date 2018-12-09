# aria.tokens.js

Adds white-lists for the WAI-ARIA attributes and issues warnings for any value that isn't in the attribute's white-list (if the attribute has one). A warning is also issued if a validation check fails, such as trying to assign a non-numeric value to an [[ARIA.Number]] instance.

## New utility functions

This plugin adds 2 new utility functions:

- `ARIA.warn`

    ```js
    /**
     * @param {String} message
     *        The warning message.
     */
    ```

    Simply passes a message to `console.warn`, prefixing it with "aria.js: ".

    ```js
    ARIA.warn("abc123");
    // warns: "aria.js: abc123"
    ```

    The warnings can be disabled by setting the new property `ARIA.enableWarnings` to false.

    ```js
    ARIA.warn("abc123");
    // warns: "aria.js: abc123"
    ARIA.enableWarnings = false;
    ARIA.warn("abc123");
    // Does nothing.
    ```

- `ARIA.supplant`

    ```js
    /**
     * @param  {String} string
     *         String containing placeholders.
     * @param  {Array|Object} info
     *         Info to fill the string placeholders.
     * @return {String}
     *         Populated string.
     */
    ```

    Replaces placeholders (identified using curly braces `{` and `}`).

    ```js
    ARIA.supplant("Hello {thing}", { thing: "world" });
    // -> "Hello world"
    ```

## White-list

Here are the white-listed values for attributes that this plugin adds. Please note that they are case-sensitive.

- `aria-autocomplete`
    - none
    - inline
    - list
    - both
- `aria-current`
    - false ¹
    - true ¹
    - page
    - step
    - location
    - date
    - time
- `aria-dropeffect`
    - none
    - copy
    - execute
    - link
    - move
    - popup
- `aria-haspopup`
    - false ¹
    - true ¹
    - menu
    - listbox
    - tree
    - grid
    - dialog
- `aria-invalid`
    - false ¹
    - true ¹
    - grammar
    - spelling
- `aria-live`
    - off
    - assertive
    - polite
- `aria-orientation`
    - undefined ¹
    - horizontal
    - vertical
- `aria-relevant`
    - additions
    - all
    - removals
    - text
- `aria-sort`
    - none
    - ascending
    - descending
    - other
- `role`
    - alert
    - alertdialog
    - application
    - article
    - banner
    - button
    - cell
    - checkbox
    - columnheader
    - complementary
    - combobox
    - contentinfo
    - definition
    - dialog
    - directory
    - document
    - feed
    - figure
    - form
    - grid
    - gridcell
    - group
    - heading
    - img
    - link
    - list
    - listbox
    - listitem
    - log
    - main
    - marquee
    - math
    - menu
    - menubar
    - menuitem
    - menuitemcheckbox
    - menuitemradio
    - navigation
    - none
    - note
    - option
    - presentation
    - progressbar
    - radio
    - radiogroup
    - region
    - row
    - rowgroup
    - rowheader
    - scrollbar
    - search
    - searchbox
    - separator
    - slider
    - spinbutton
    - status
    - switch
    - tab
    - table
    - tablist
    - tabpanel
    - term
    - textbox
    - timer
    - toolbar
    - tooltip
    - tree
    - treegrid
    - treeitem

Abstract roles are not included in the white-list for `role` because the [WAI-ARIA 1.1](https://www.w3.org/TR/wai-aria-1.1/#abstract_roles) specifications forbid it.

> Authors **_MUST NOT_** use abstract roles in content.

## Warnings

If you try to use a value that's not in the white-list, a warning is issued.

```js
// White-list for "aria-live" is "off", "assertive" and "polite"
var aria = new ARIA.Element(document.createElement("div"));
aria.live = "probably";
// warns: "aria.js: 'probably' is not a valid token for the 'aria-live' attribute"
```

All white-lists are stored in the new `ARIA.tokens` property and these are passed to the constructor by reference, meaning that manipulating them will add to the white-list for all existing instances.

```js
aria.live = "abc";
// warns: "aria.js: 'abc' is not a valid token for the 'aria-live' attribute"
ARIA.tokens["aria-live"].push("abc");
aria.live = "abc";
aria.element; // -> <div aria-live="abc">
```

Warnings are stored in `ARIA` properties to allow them to be localised. Currently there is only 1 warning added: `ARIA.WARNING_INVALID_TOKEN`. It has two placeholders: `0` for the invalid value and `1` for the attribute.

## Modifications to existing ARIA methods

The constructor function for [[ARIA.Property]] (and all sub-classes) is modified to accept 3 parameters.

1. The element being manipulated.
2. The name of the attribute.
3. A white-list of tokens (optional).

The white-list is usually a reference to an entry in `ARIA.tokens`.

```js
var div = document.createElement("div");
var property = new ARIA.Property(div, "data-property");
var ariaSort = new ARIA.Property(div, "aria-sort", ARIA.tokens["aria-sort"]);
```

Any token list passed to the [[ARIA.State]] constructor will automatically gain the values `true` ¹ and `false` ¹. The [[ARIA.Tristate]] and [[ARIA.UndefinedState]] constructors do not have the third parameter.

The `ARIA.makeFactory` method is modified to create the value in `ARIA.tokens` if it does not already exist.

¹ This can either be a string containing that value or the literal (e.g. `"true"` or `true`). When accessing the value, the literal is always returned.
