# ARIA.Reference

A version of [[ARIA.Property]] that accepts an element.

```js
// Markup is:
// <div id="example-1">
//     <div id="example-2"></div>
// </div>
var parent = document.getElementById("example-1");
var child = document.getElementById("example-2");

parent.aria.activedescendant = child;
// Markup is now:
// <div id="example-1" aria-activedescendant="example-2">
//     <div id="example-2"></div>
// </div>
```

The value can be set using either the element or the element's ID. As such, these calls achieve the same thing:

```js
parent.aria.activedescendant = document.getElementById("example-3");
parent.aria.activedescendant = "example-3";
```

If the assigned element does not have an ID, a unique one is generated and set on that element before being set in the assignee element's attribute.

```js
// Markup is:
// <p class="text">Lorem ipsum dolor ...</p>
// <p class="error">Error: Lorem ipsum dolor ...</p>
var text = document.querySelector(".text");
var error = document.querySelector(".error");

text.aria.errormessage = error;
// Markup is now:
// <p class="text" aria-errormessage="anonymous-element-0">Lorem ipsum dolor ...</p>
// <p class="error" id="anonymous-element-0">Error: Lorem ipsum dolor ...</p>
```

The value of the attribute is always passed through `ARIA.getById` (see [[Working with a Virtual DOM]]) and so the returned value will be `null` if the element cannot be found.

```js
// Markup is: <div id="example-3" aria-activedescendant="does-not-exist">
document.getElementById("example-3").aria.activedescendant; // -> null
```

## Default value

Before the attribute has been assigned, the value will be `null`.

```js
// Markup: <div id="example-4">
document.getElementById("example-4").aria.details; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. **ARIA.Reference**

## Properties that use `ARIA.Reference`

- `aria.activedescendant`
- `aria.details`
- `aria.errormessage`

