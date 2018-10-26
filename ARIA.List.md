# ARIA.List

A version of [`ARIA.Property`](#) that can contain multiple, unique values which are rendered in the attribute as a space-separated string. Individual items can be accessed using the `.item()` method but not through numeric indices.

The `ARIA.List` is based on the [`DOMTokenList`](https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList) (such as [`classList`](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)) so attempting to set a value containing whitespace or an empty string will throw an exception.

A brief example of working with an `ARIA.List`:

```js
// Markup: <div id="example" role="button">
var div = document.getElementById("example");

div.role.length; // -> 1
div.role[0]; // -> undefined
div.role.item(0); // -> "button"
div.role.add("heading");
div.role.length; // -> 2
div.role.get(); // -> ["button" "heading"]
div.role.value; // -> "button heading"
```

## Adding to a list

The easiest way to add items to an `ARIA.List` is by using the `.add()` method. Any number of items can be added as separate arguments.

```js
div.role.add("alert", "application", "article");
div.role.value; // -> "alert application article";

// Only unique values will be added.
div.role.add("alert", "banner");
div.role.value; // -> "alert application article banner";
```

The items being added are checked against a pattern (see `.setPattern()` in [`ARIA.Property`](#)) or a white-list of tokens (see `.setToken()` in [`ARIA.Property`](#)). For example, with "role", abstract roles are not white-listed.

```js
// Assuming:
div.role.length; // -> 0

// Then:
div.role.add("window"); // an abstract role
div.role.length; // -> 0
```

You can replace existing items using `.replace()`. The `.replace()` method will do nothing if it does not find the value to replace.

```js
// Assuming:
div.role.value; // -> "alert application article";

// Then:
div.role.replace("application", "document");
div.role.value; // -> "alert document article"

div.role.replace("banner", "form");
div.role.value; // -> "alert document article"
```

You can replace all values using the `.set()` method. Unlike other methods, `.set()` only accepts a single value but will interpret a space-separated string as different values.

```js
// Assuming:
div.role.length; // -> 0

// Then:
div.role.set("alert application article");
div.role.length; // -> 3

div.role.set("document");
div.role.value; // -> "document"
```

Modifying the attribute without using the `ARIA.List` methods will automatically update the the internal array as if `.set()` had been called. The same occurs if you assign a value to an `ARIA.List` instance property.

```js
// Assuming markup is: <div class="example">A</div><div class="example">B</div>
var divs = document.querySelectorAll(".example");

divs[0].setAttribute("role", "cell");
// Markup is now: <div class="example" role="cell">A</div>
divs[0].role.length; // -> 1

divs[1].role = "note img";
// Markup is now: <div class="example" role="note img">B</div>
divs[1].role.length; // -> 2
```

## Removing from a list

The `ARIA.List` has a `.remove()` method that will accept any number of arguments as item to remove. No exception is thrown when attempting to remove an item that isn't there.

```js
// Assuming:
div.role.value = "alert application article";

// Then:
div.role.remove("alert", "application");
div.role.value; // -> "article";
```

Calling `.remove()` without any arguments will remove the attribute itself and reset the internal array. Removing all items from an `ARIA.List` will also remove the attribute.

```js
// Assuming markup is: <div id="example" role="form cell">
var div = document.getElementById("example");

div.remove();
// Markup is now: <div id="example">

div.role.set("banner");
// Markup is now: <div id="example" role="banner">

div.remove("banner");
// Markup is now: <div id="example">
```

## Accessing list items

The `.value` property will return the attribute value. To access a specific item of an `ARIA.List`, you can use the `.item()` method. Attempting to access an item at an index that does not exist will return `null`.

```js
// Assuming:
div.role.value; // -> "menuitem group"

// Then:
div.role.item(0); // -> "menuitem"
div.role.item(1); // -> "group"
div.role.item(2); // -> null
```

The value passed to `.item()` is converted into a number and decimals are dropped.

```js
div.role.item("1"); // -> "group"
div.role.item(1.5); // -> "group"
```

## Looping over the list items

The `ARIA.List` has a `.get()` method that returns an array of values.

```js
// Assuming:
div.role.value; // -> "menuitem group"

// Then:
div.role.get(); // -> ["menuitem", "group"]
```

There is also a `.toArray()` method which does the same, but optionally allows you to pass in a mapping function and context for that function.

```js
div.role.toArray(); // -> ["menuitem", "group"]
div.role.toArray(function (listItem, index, listArray) {
    return listItem.toUpperCase();
}); // -> ["MENUITEM", "GROUP"]
```

For simply looping over the items there is a `.forEach()` method.

```js
div.role.forEach(function (listItem, index, listArray) {
    console.log("item(%d) = %s", index, listItem);
});
// Logs: "item(0) = menuitem"
// Logs: "item(1) = group"
```

There are also a few iterators. `.keys()` exposes the indices, `.values()` exposes the values and `.entries()` exposes arrays containing the index and value.

```js
var iterator = div.role.enties();
var entry = iterator.next();

while (!entry.done) {
    console.log("item(%d) = %s", entry[0], entry[1]);
    entry = iterator.next();
}
// Logs: "item(0) = menuitem"
// Logs: "item(1) = group"
```

If your browser understands, you can also use [`Symbol.iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator) or [`for...of`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of).

```js
// Assuming:
div.role.value; // -> "menuitem group"

// Then:
for (let listItem of div.role) {
    console.log(listItem);
}
// Logs: "menuitem"
// Logs: "group"
```

## Hierarchy

1. [`ARIA.Property`](#)
2. `ARIA.List`

## Properties that use `ARIA.List`

- `aria.dropeffect` ¹
- `aria.relevant` ¹
- `role`

¹ These attributes have a white-list of accepted tokens. See the main page for more details.
