# Utility Functions

`aria.js` has a few utility functions on the global `ARIA` object.

Utility functions:
- [`ARIA.addAlias`](#ariaaddalias)
- [`ARIA.createClass`](#ariacreateclass)
- [`ARIA.getAttribute`](#ariagetattribute)
- [`ARIA.getById`](#ariagetbyid)
- [`ARIA.getFactory`](#ariagetfactory)
- [`ARIA.getPrevious`](#ariagetprevious)
- [`ARIA.getSuffix`](#ariagetsuffix)
- [`ARIA.hasAttribute`](#ariahasattribute)
- [`ARIA.identify`](#ariaidentify)
- [`ARIA.isNode`](#ariaisnode)
- [`ARIA.makeFactory`](#ariamakefactory)
- [`ARIA.normalise`](#arianormalise)
- [`ARIA.removeAttribute`](#ariaremoveattribute)
- [`ARIA.restorePrevious`](#ariarestoreprevious)
- [`ARIA.runFactory`](#ariarunfactory)
- [`ARIA.setAttribute`](#ariasetattribute)

## `ARIA.addAlias`

```js
/**
 * @param  {String} source
 *         Source attribute for the alias.
 * @param  {Array.<String>|String} aliases
 *         Either a single alias or an array of aliases.
 * @throws {ReferenceError}
 *         The source attribute must have a related factory.
 */
```

Adds one or more aliases for a source factory. The source and aliases should be the suffix of the attribute (see [`ARIA.getSuffix`](#ariagetsuffix)).

```js
var div = document.createElement("div");
div.aria.budy = true; // Typo
div; // -> <div></div>

ARIA.addAlias("busy", "budy");
div.aria.budy = true; // Still a typo
div; // -> <div aria-busy="true"></div>
```

The source must relate to an entry in `ARIA.factories` (see [`ARIA.getFactory`](#ariagetfactory)). If not, an error will be thrown.

```js
ARIA.addAlias("does-not-exist", "whatever");
// throws ReferenceError: "ARIA.factories.does-not-exist does not exist"
```

## `ARIA.createClass`

```js
/**
 * @param  {Object} [Base=Object]
 *         Optional parent class to inherit from. If omitted, Object is
 *         assumed.
 * @param  {Object} proto
 *         Methods and properties that should be added to the newly created
 *         constructor's prototype.
 * @return {Function}
 *         The constructor function.
 */
```

Creates a constructor function. See the [[classes]] page for more information.

## `ARIA.getAttribute`

```js
/**
 * @param  {Element} element
 *         Element whose attribute should be returned.
 * @param  {String} string
 *         Name of the attribute whose value should be returned.
 * @return {String|null}
 *         The value of the attribute or null if the attribute is not assigned
 *         to the element.
 */
```

A wrapper for [`Element.getAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute) that's used throughout `aria.js` instead of interacting with the DOM directly. This is to aid any developer that may wish to work with a **virtual DOM**.

```js
// <div id="example">
var div = document.getElementById("example");
ARIA.getAttribute(div, "id"); // -> "example"
ARIA.getAttribute(div, "class"); // -> null
```

## `ARIA.getById`

```js
/**
 * @param  {String} id
 *         ID of the element to find.
 * @return {Element|null}
 *         Element with the given ID or null if the element cannot be found.
 */
```

A wrapper for [`document.getElementById`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById) that's used throughout `aria.js` instead of interacting with the DOM directly. This is to aid any developer that may wish to work with a **virtual DOM**.

```js
// <div id="exists">
ARIA.getById("exists"); // -> <div id="exists">
ARIA.getById("does-not-exist"); // -> null
```

## `ARIA.getFactory`

```js
/**
 * @param  {String} attribute
 *         Attribute whose factory should be returned.
 * @return {Function}
 *         Factory for creating the attribute.
 */
```

As a property is created on [[ARIA.Element]], it is created using a "factory". `ARIA.getFactory` will get the factory for the attribute and return it. Factories can be made using [`ARIA.makeFactory`](#ariamakefactory).

```js
ARIA.factories.atomic = ARIA.makeFactory("aria-atomic", ARIA.State);
ARIA.getFactory("atomic"); // -> function (element) { ... }
ARIA.getFactory("does-not-exist"); // -> undefined
```

To ensure the factory exists an pass parameters to it, use [`ARIA.runFactory`](#ariarunfactory).

## `ARIA.getPrevious`

```js
/**
 * @return {?}
 *         The previous value of ARIA.
 */
```

Returns the previous value of `ARIA`.

```html
<script>var ARIA = "I am previous";</script>
<script src="path/to/aria.js"></script>
<script>
ARIA.getPrevious(); // -> "I am previous"
</script>
```

This utility function is used to restore the previous version in [`ARIA.restorePrevious`](#ariarestoreprevious)

## `ARIA.getSuffix`

```js
/**
* @param  {String} attribute
*         Attribute whose suffix should be returned.
* @return {String}
*         Suffix of the attribute.
 */
```

A WAI-ARIA attribute is made of two parts: the `aria-` prefix and the suffix. `ARIA.getSuffix` returns the suffix.

```js
ARIA.getSuffix("aria-label"); // -> "label"
```

If the WAI-ARIA prefix cannot be identified, the value is returned.

```js
ARIA.getSuffix("data-attribute"); // -> "data-attribute"
```

Whenever a suffix is identified, the result is added to `ARIA.suffixMap`. This allows you to add your own modification in if `ARIA.getSuffix` wouldn't normally make the conversion correctly.

```js
ARIA.suffixMap["data-attribute"] = "attribute";
ARIA.getSuffix("data-attribute"); // -> "attribute"
```

This function will only seek to remove the prefix. As a result, it's frequently combined with [`ARIA.normalise`](#arianormalise).

```js
ARIA.getSuffix("  ARIA-CONTROLS  "); // -> "  ARIA-CONTROLS  "
ARIA.getSuffix(ARIA.normalise("  ARIA-CONTROLS  ")); // -> "controls"
```

## `ARIA.hasAttribute`

```js
/**
 * @param  {Element} element
 *         Element whose attribute should be checked.
 * @param  {String} string
 *         Name of the attribute that should be checked.
 * @return {Boolean}
 *         true if the element has the given attribute, false otherwise.
 */
```

A wrapper for [`Element.hasAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/hasAttribute) that's used throughout `aria.js` instead of interacting with the DOM directly. This is to aid any developer that may wish to work with a **virtual DOM**.

```js
// <div id="example">
var div = document.getElementById("example");
ARIA.hasAttribute(div, "id"); // -> true
ARIA.hasAttribute(div, "class"); // -> false
```

## `ARIA.identify`

```js
/**
 * @param  {Element} element
 *         Element whose ID should be returned.
 * @param  {String} [prefix=ARIA.defaultIdentifyPrefix]
 *         Optional prefix for the generated ID.
 * @return {String}
 *         ID of the element.
 */
```

Identifies an element by returning its ID. If the element does not have an ID, a unique one is generated and assigned to the element before being returned.

```js
// Markup is:
// <div id="one" class="one">One</div>
// <div class="two">Two</div>

ARIA.identify(document.getElementById("one")); // -> "one"
ARIA.identify(document.querySelector(".two")); // -> "anonymous-element-0"
// Markup is now:
// <div id="one" class="one">One</div>
// <div class="two" id="anonymous-element-0">Two</div>
```

The generated IDs are a simple counter that increases with each assignment and a prefix. The prefix can be passed to `ARIA.identify` as the second parameter.

```js
// Markup is: <div class="three">Three</div>
ARIA.identify(document.querySelector(".three"), "abc"); // -> "abc1"
// Markup is now: <div class="three" id="abc1">Three</div>
```

If the prefix parameter isn't defined, it defaults to `ARIA.defaultIdentifyPrefix`.

```js
// Markup is: <div class="four">Four</div>
ARIA.defaultIdentifyPrefix = "unknown-";
ARIA.identify(document.querySelector(".two")); // -> "unknown-2"
// Markup is: <div class="four" id="unknown-2">Four</div>
```

## `ARIA.isNode`

```js
/**
 * @param  {?} element
 *         Element to check.
 * @return {Boolean}
 *         true if the given element is a Node, false otherwise.
 */
```

A simple check to see if whether or not the given element is a node.

```js
ARIA.isNode(document.createElement("div")); // -> true
ARIA.isNode(document.createTextNode("text")); // -> true

ARIA.isNode({}); // -> false
ARIA.isNode("text"); // -> false
```

## `ARIA.makeFactory`

```js
/**
 * @param  {String} attribute
 *         Normalised name of the attribute whose factory is created.
 * @param  {Function} Constructor
 *         Constructor for ARIA.Property (or sub-class) that will create the
 *         property.
 * @return {Function}
 *         A factory function that takes the element and returns the instance.
 */
```

When creating a factory, there are a few properties that need to be correctly set up. For instance, `ARIA.tokens` will need an array of valid tokens (even if that array is empty). `ARIA.makeFactory` handles that, requiring only the normalised name of the attribute (see [`ARIA.normalise`](#arianormalise)) and the constructor function for creating the property.

```js
ARIA.factories.custom = ARIA.makeFactory("aria-custom", ARIA.State);
var div = document.createElement("div");
div.aria.custom = true;
div; // -> <div aria-custom="true"></div>
```

## `ARIA.normalise`

```js
/**
 * @param  {String} attribute
 *         Attribute to normalise.
 * @return {String}
 *         Normalised attribute.
 */
```

`ARIA.normalise` adds the WAI-ARIA prefix to the given attribute if it's not already there.

```js
ARIA.normalise("busy"); // -> "aria-busy"
ARIA.normalise("aria-hidden"); // -> "aria-hidden"
ARIA.normalise("  MY_crazy-aTTRibuTE   "); // -> "aria-my_crazy-attribute"
```

After the prefix has been added, the results are checked against `ARIA.translate` to see if a modified version should be returned instead. This allows you to correct any spelling mistakes or localisation preferences.

```js
ARIA.normalise("labeledby"); // -> "aria-labelledby"

ARIA.normalise("budy"); // -> "aria-budy" (D'oh!)
ARIA.translate["aria-budy"] = "aria-busy";
ARIA.normalise("budy"); // -> "aria-busy" (Woohoo!)
```

`ARIA.normalise` has an alias of `ARIA.normalize` for developers who prefer American English. The two methods are completely interchangeable and changing one will update the other.

```js
// These two calls do the same thing.
ARIA.normalise("errormessage"); // -> "aria-errormessage"
ARIA.normalize("errormessage"); // -> "aria-errormessage"
```

## `ARIA.removeAttribute`

```js
/**
 * @param {Element} element
 *        Element whose attribute should be removed.
 * @param {String} string
 *        Name of the attribute that should be removed.
 */
```

A wrapper for [`Element.removeAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/removeAttribute) that's used throughout `aria.js` instead of interacting with the DOM directly. This is to aid any developer that may wish to work with a **virtual DOM**.

```js
// <div id="example">
var div = document.getElementById("example");
ARIA.removeAttribute(div, "id"); // -> true
// <div>
```

## `ARIA.restorePrevious`

```js
/**
 * @return {Object}
 *         The current version of ARIA.
 */
```

Restores the previous version of `ARIA` (see [`ARIA.getPrevious`](#ariagetprevious)) and returns the current version. This function will allow multiple versions of `aria.js` to run on the same page (assuming that at most one of them has the "extendNode" plugin) using different namespaces.

```html
<script>var ARIA = "I am previous";</script>
<script src="path/to/aria.js"></script>
<script>
var myAria = ARIA.restorePrevious();
myAria; // -> aria.js
ARIA; // -> "I am previous"
</script>
```

## `ARIA.runFactory`

```js
/**
 * @param  {String} attribute
 *         Attribute whose factory should be executed.
 * @param  {Element} element
 *         Element that should be passed to the factory.
 * @return {ARIA.Property}
 *         Instance of ARIA.Property (or sub-class) created by the factory.
 * @throws {ReferenceError}
 *         There must be a factory for the given attribute.
 */
```

`ARIA.runFactory` will create the property for the given attribute and element combination. The instance of [[ARIA.Property]] is returned.

```js
var div = document.createElement("div");
var readonly = ARIA.runFactory("readonly", div);

readonly.set(true);
div; // -> <div aria-readonly="true"></div>
```

If the factory can't be found by [`ARIA.getFactory`](#ariagetfactory) then a ReferenceError is thrown.

```js
var div = document.createElement("div");
var readonly = ARIA.runFactory("does-not-exist", div);
// throws ReferenceError: "does-not-exist is not a recognised factory"
```

## `ARIA.setAttribute`

```js
/**
 * @param {Element} element
 *        Element whose attribute should be set.
 * @param {String} string
 *        Name of the attribute whose value should be set.
 * @param {?} value
 *        Value of the attribute to set.
 */
```

A wrapper for [`Element.setAttribute`](https://developer.mozilla.org/en-US/docs/Web/API/Element/setAttribute) that's used throughout `aria.js` instead of interacting with the DOM directly. This is to aid any developer that may wish to work with a **virtual DOM**.

```js
// <div id="example">
var div = document.getElementById("example");
ARIA.setAttribute(div, "class", "abc123");
// <div id="example" class="abc123">
```
