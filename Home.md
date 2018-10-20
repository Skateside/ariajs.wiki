# aria.js

`aria.js` is a JavaScript library designed to simplify working with WAI-ARIA attributes.

## Example

Imagine a simple disclosure widget.

```html
<button type="button" aria-expanded="false" aria-controls="my-content">
    More information
</button>
<div id="my-content" hidden>
    Lorem ipsum dolor sit amet ...
</div>
```

`aria.js` can access the information in the WAI-ARIA attributes in a simple and intuative way.

```js
var button = document.querySelector("button");
button.aria.expanded.get(); // -> false
button.aria.controls.get(); // -> [<div id="my-content">]
```

You can also use `.set()` to manipulate the values or just assign the value as a short-cut.

```js
// These two statements do the same thing:
button.aria.expanded.set(true);
button.aria.expanded = true;
```

In either case, the markup will be updated.

```html
<button type="button" aria-expanded="true" aria-controls="my-content">
    More information
</button>
<div id="my-content" hidden>
    Lorem ipsum dolor sit amet ...
</div>
```

## Building up that widget

For a more complete example, imagine the same disclosure widget as raw markup and watch as we use `aria.js` to add all the necessary accessibility features.

```html
<button type="button">
    More information
</button>
<div>
    Lorem ipsum dolor sit amet ...
</div>
```

```js
var button = document.querySelector("button");
var content = document.querySelector("div");

button.aria.expanded = !content.hidden;
button.aria.controls = content;

button.addEventListener("click", function () {

    var wasExpanded = button.aria.expanded.get();

    content.hidden = wasExpanded;
    button.aria.expanded = !wasExpanded;

});
```

Now the markup will look like this and the button will toggle the visibility of the content.

```html
<button type="button" aria-expanded="true" aria-controls="anonymous-element-0">
    More information
</button>
<div id="anonymous-element-0">
    Lorem ipsum dolor sit amet ...
</div>
```

Of course, [`<details>` and `<summary>` will do the same thing](https://css-tricks.com/quick-reminder-that-details-summary-is-the-easiest-way-ever-to-make-an-accordion/).
