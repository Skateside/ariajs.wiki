# Plugins

Plugins allow for additional functionality to be added to `aria.js` or for existing functionality to be modified. There are a few plugins that can be found in the [plugins folder](https://github.com/Skateside/ariajs/tree/master/plugins) or you can [write your own](#writingyourownplugins) as described below.

## Plugins I've Written

I've written a few plugins for additional functionality that some developers might like or optional features of the `aria.js` library.

- [[aria.digitalPublishing.js]]
- [[aria.extendNode.js]]
- [[aria.flowfrom.js]]
- [[aria.focus.js]]
- [[aria.tokens.js]]
- [[aria.validRole.js]]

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

The naming convention I've been using is `aria.(name of the plugin).js`.

Before making your own plugin, it's worth familiarising yourself with the [[utility functions]] and `aria.js` [[classes]]. Also read up on the events in [[Observer]] since you may be able to hook into them to perform the actions you want.
