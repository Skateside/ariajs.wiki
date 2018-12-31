# Utility Functions

`aria.js` has a few utility functions on the global `ARIA` object.

Utility functions:
- [`ARIA.addAlias`](#ariaaddalias)
- [`ARIA.addPrefix`](#ariaaddprefix)
- [`ARIA.createClass`](#ariacreateclass)
- [`ARIA.getAttribute`](#ariagetattribute)
- [`ARIA.getById`](#ariagetbyid)
- [`ARIA.getFactory`](#ariagetfactory)
- [`ARIA.getPrevious`](#ariagetprevious)
- [`ARIA.hasAttribute`](#ariahasattribute)
- [`ARIA.identify`](#ariaidentify)
- [`ARIA.isNode`](#ariaisnode)
- [`ARIA.makeFactory`](#ariamakefactory)
- [`ARIA.memoize`](#ariamemoize)
- [`ARIA.removeAttribute`](#ariaremoveattribute)
- [`ARIA.removePrefix`](#ariaremoveprefix)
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

Adds one or more aliases for a source factory. The source and aliases should be the suffix of the attribute (see [`ARIA.removePrefix`](#ariaremoveprefix)).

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

## `ARIA.addPrefix`

```js
/**
 * @param {String} attribute
 *        Attribute that should be prefixed with "aria-", if it isn't already.
 */
```

Adds the "aria-" prefix to an attribute if the prefix isn't already there. It also trims the value and converts it into lower case.

```js
ARIA.addPrefix("busy"); // -> "aria-busy"
ARIA.addPrefix("BUSY"); // -> "aria-busy"
ARIA.addPrefix("  busy  "); // -> "aria-busy"
ARIA.addPrefix("aria-busy"); // -> "aria-busy"
```

This function is memoized (see [`ARIA.memoize`](#ariamemoize)) and the cache is called `ARIA.prefixCache`.

```js
ARIA.prefixCache; // -> {}
ARIA.addPrefix("busy"); // -> "aria-busy"
ARIA.prefixCache; // -> { busy: "aria-busy" }
```

`ARIA.prefixCache` maps the raw value given to a result. Although you can use it to add translations for spelling mistakes, a better place to put them would be `ARIA.translate` - a map of conversions to results after the given value has been trimmed and converted to lower case.

```js
ARIA.translate.budy = "aria-busy"; // Common typo
ARIA.addPrefix("budy"); // -> "aria-busy"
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

When creating a factory, there are a few properties that need to be correctly set up. For instance, `ARIA.tokens` will need an array of valid tokens (even if that array is empty). `ARIA.makeFactory` handles that, requiring only the normalised name of the attribute (see [`ARIA.addPrefix`](#ariaaddprefix)) and the constructor function for creating the property.

```js
ARIA.factories.custom = ARIA.makeFactory("aria-custom", ARIA.State);
var div = document.createElement("div");
div.aria.custom = true;
div; // -> <div aria-custom="true"></div>
```

## `ARIA.memoize`

```js
/**
 * @param  {Function} func
 *         Function to cache,
 * @param  {Function} [keyMaker]
 *         Optional function to create the cache's key.
 * @param  {Object} [cache]
 *         Optional cache for the function.
 * @return {Function}
 *         Memoized function.
 */
```

Caches a function so that results come from the cache rather than the function execution. The only required argument is the function itself that needs caching.

```js
var double = ARIA.memoize(function (n) {
    return n * 2;
});
double(2); // -> 4
double(2); // -> 4 *cache hit*
double(3); // -> 6
double(2); // -> 4 *cache hit*
```

The key for the cache needs to be a string since it will be stored in an object literal. This is usually done by passing the arguments through `JSON.stringify` but you can pass in a function to define the key yourself.

```js
var double = ARIA.memoize(
    function (n) {
        return n * 2;
    },
    function (n) {
        return n;
    }
);
```

The cache is a hidden object literal by default. If you want to control the cache, pass in a reference to the function.

```js
var doubleCache = {};
var double = ARIA.memoize(
    function (n) {
        return n * 2;
    },
    function (n) {
        return n;
    },
    doubleCache
);

double(2); // -> 4
doubleCache; // -> { 2: 4 }
double(2); // -> 4 *cache hit*
double(3); // -> 6
doubleCache; // -> { 2: 4, 3: 6 }
double(2); // -> 4 *cache hit*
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

## `ARIA.removePrefix`

```js
/**
 * @param {String} attribute
 *        Attribute that should have the "aria-" prefix removed.
 */
```

This function removes the "aria-" prefix from an attribute, if it has one. The value is also trimmed and converted to lower case before the prefix is removed. This is actually the same process as [`ARIA.addPrefix`](#ariaaddprefix).

```js
ARIA.removePrefix("aria-busy"); // -> "busy"
ARIA.removePrefix("data-busy"); // -> "data-busy"
```

The function is memoized and the cache is `ARIA.suffixCache`.

```js
ARIA.suffixCache; // -> {}
ARIA.removePrefix("aria-busy"); // -> "busy"
ARIA.suffixCache; // -> { "aria-busy": "busy" }
```

The cache stores the raw values given to the function. If you want to create a special process for removing the prefix, add the value to `ARIA.untranslate` - this is a map that contains the processed value (trimmed and converted to lower-case) and the result.

```js
ARIA.removePrefix("x-ms-aria-flowfrom"); // -> "x-ms-aria-flowfrom"
delete ARIA.suffixCache["x-ms-aria-flowfrom"];
ARIA.translate["x-ms-aria-flowfrom"] = "flowfrom";
ARIA.removePrefix("x-ms-aria-flowfrom"); // -> "flowfrom"
ARIA.removePrefix("  x-ms-ARIA-flowFrom  "); // -> "flowfrom"
```

The prefix is identified using the regular expression stored in `ARIA.PREFIX_REGEXP`, meaning you could also adjust this regular expression to match different values.

```js
ARIA.PREFIX_REGEXP = (/^((?:x\-ms\-)?aria\-)/);
ARIA.removePrefix("x-ms-aria-flowfrom"); // -> "flowfrom"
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
