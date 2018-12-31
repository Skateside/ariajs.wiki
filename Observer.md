# Observer

`aria.js` has an observer for when WAI-ARIA attributes are set, removed or accessed. The observer itself is also a class, allowing it to be modified if you wish.

## `ARIA.Observer`

**Please note the leading capital letter in "Observer".**

`ARIA.Observer` is a simple observer that relies on `CustomEvent` (with a fallback is in place for browsers that don't understand it, such as IE11) being dispatched on an element. The element that handles the events is usually a custom `<div>` but that can be changed by changing the `getEventElement` method.

Add a handler to the event using `addEventListener`.

```js
var observer = new ARIA.Observer();
observer.addEventListener("my-event", function (e) {
    console.log("hi");
});
observer.dispatchEvent("my-event");
// Logs: "hi"
```

Remove a handler using `removeEventListener`. Be aware that in JavaScript, functions are passed by reference, so you will need a reference to the function you with to remove.

```js
var observer = new ARIA.Observer();
var handler = function () {
    console.log("You won't see me");
};
observer.addEventListener("my-event", handler);
observer.addEventListener("my-event", function (e) {
    console.log("hi");
});
observer.removeEventListener("my-event", handler);
observer.dispatchEvent("my-event");
// Logs: "hi"
```

Dispatch an event using `dispatchEvent`. No error is thrown if you dispatch an event that doesn't have any event listeners.

```js
var observer = new ARIA.Observer();
observer.dispatchEvent("my-event");
```

You can pass additional information to the event using the second parameter. This information will be the `detail` property of the event argument passed to the listeners.

```js
var observer = new ARIA.Observer();
observer.addEventListener("my-event", function (e) {
    console.log(e.detail);
});
observer.dispatchEvent("my-event", "hello world");
// Logs: "hello world"
```

You can create an event using `createEvent`. This function also allows custom information to be passed as a second parameter. If `dispatchEvent` method is passed a string as the first argument, the string and the optional second parameter is passed to `createEvent` - `dispatchEvent` can understand either a string for the event name to dispatch or an event created using `createEvent`.

```js
var observer = new ARIA.Observer();
var event = observer.createEvent("my-event"); // -> CustomEvent
```

## `ARIA.observer`

**Please note the lower-case "O" of "observer".**

`ARIA.observer` is an instance of `ARIA.Observer` that's used with `ARIA.on`, `ARIA.off` and `ARIA.trigger`. Each of those methods are a simple wrapper for `ARIA.observer` methods: `ARIA.observer.addEventListener`, `ARIA.observer.removeEventListener` and `ARIA.observer.dispatchEvent` respectively.

## Events

There are a few events that `aria.js` has set up.

Property | Value | `e.detail` | `e.preventDefault()` does: | Description
--- | --- | --- | --- | ---
`ARIA.EVENT_PRE_SET` | ariajs-pre-set | An object with the keys `element` (the element that will have a value set), `attribute` (the attribute that will be set), `raw` (the raw value of the attribute being set) and `value` (the interpretted value of the value) | Prevents the value being set. | An event that fires before the value of an attribute is set.
`ARIA.EVENT_POST_SET` | ariajs-post-set | An object with the keys `element` (the element that had a value set), `attribute` (the attribute that was set), `raw` (the raw value of the attribute that was set) and `value` (the interpretted value of the attribute) | Nothing. | An event that fires after the value of an attribute is set.
`ARIA.EVENT_PRE_GET` | ariajs-pre-get | An object with the keys `element` (the element that will have an attribute value retrieved) and `attribute` (the attribute whose value will be retrieved) | Prevents the value being retrieved. | An event that fires before the value of an attribute is retrieved.
`ARIA.EVENT_POST_GET` | ariajs-post-get | An object with the keys `element` (the element that had an attribute value retrieved), `attribute` (the attribute whose value was retrieved) and `value` (the interpretted value of the attribute) | Nothing. | An event that fires after the value of an attribute is retrieved.
`ARIA.EVENT_PRE_REMOVE` | ariajs-pre-remove | An object with the keys `element` (the element that will have an attribute removed) and `attribute` (the attribute will be removed) | Prevents the attribute being removed. | An event that fires before an attribute is removed.
`ARIA.EVENT_POST_REMOVE` | ariajs-post-remove | An object with the keys `element` (the element that has an attribute removed) and `attribute` (the attribute that was removed) | Nothing. | An event that fires after an attribute has been removed.
