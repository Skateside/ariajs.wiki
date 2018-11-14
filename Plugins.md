# Plugins

Plugins allow for additional functionality to be added to `aria.js` or for existing functionality to be modified. There are a few plugins that can be found in the [plugins folder](https://github.com/Skateside/ariajs/tree/master/plugins).

## Plugins I've Written

I've written a few plugins for additional functionality that some developers might like or optional features of the `aria.js` library.

- aria.extendNode.js ¹

    Adds the `aria` and `role` properties to `Node.prototype` (see [[the DOM]]). `aria.js` already has this plugin included. `aria.noExtend.js` is the `aria.js` library without this plugin (see [[third party]]).

- aria.flowfrom.js

    Adds support for the [Microsoft proprietary `x-ms-aria-flowfrom` attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/x-ms-aria-flowfrom).

- aria.focus.js

    Adds utility functions for checking whether or not an element should be naturally focusable.

- aria.tokens.js ¹

    Adds white-lists for the WAI-ARIA attributes and issues warnings for any value that isn't in the attribute's white-list (if the attribute has one).

    - aria.tokens.digitalPublishing.js
    
        Adds the [Digital Publishing](https://www.w3.org/TR/dpub-aria-1.0/) roles to the white-list of valid tokens for the `role` attribute.
    
¹ I recommend using `aria.js` with these plugins.

## Writing Your Own Plugin

The module pattern that I use when writing a plugin looks like this:

```js
(function (ARIA) {

    "use strict";

    if (ARIA && ARIA.VERSION) {
        // Plugin code here.
    }

}(window.ARIA));
```

The naming convention I've been using is `aria.(name of the plugin).js`. If one plugin depends on another, I've been adding the dependency name to the file name in the format `aria.(name of dependency).(name of the plugin).js`.

Before making your own plugin, it's worth familiarising yourself with the [[utility functions]], how `aria.js` interacts with [[the DOM]] and `aria.js` [[classes]].
