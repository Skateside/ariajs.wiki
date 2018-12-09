# ARIA.ReferenceList

A version of [[ARIA.List]] that accepts elements.

```js
// Markup is:
// <div id="example-1"></div>
// <div id="example-2"></div>
var one = document.getElementById("example-1");
one.aria = new ARIA.Element(one);
var two = document.getElementById("example-2");

one.aria.controls = child;
// Markup is now:
// <div id="example-1" aria-controls="example-2"></div>
// <div id="example-2"></div>
```

The value can be set using a single element, a space-separated list of IDs, an array of elements (or other collection, such as a NodeList) or an array containing a combination of IDs and elements. As such, these calls achieve the same thing:

```js
// Markup is:
// <div id="example-3"></div>
// <div id="example-4" class="div"></div>
// <div id="example-5" class="div"></div>
// <div id="example-6" class="div"></div>

var div = document.getElementById("example-3");
div.aria = new ARIA.Element(div);

div.aria.owns = "example-4 example-5 example-6";
div.aria.owns = document.querySelectorAll(".div");
div.aria.owns = [
    document.getElementById("example-4"),
    document.getElementById("example-5"),
    document.getElementById("example-6")
];
div.aria.owns = [
    document.getElementById("example-4"),
    "example-5",
    document.getElementById("example-6")
];
```

If the assigned element does not have an ID, a unique one is generated and set on that element before being set in the assignee element's attribute.

```js
// Markup is:
// <p class="text-1">Lorem ipsum dolor ...</p>
// <p class="text-2">Lorem ipsum dolor ...</p>
var text1 = document.querySelector(".text-1");
text1.aria = new ARIA.Element(text1);
var text2 = document.querySelector(".text-2");

text1.aria.flowto = text2;
// Markup is now:
// <p class="text-1" aria-flowto="anonymous-element-0">Lorem ipsum dolor ...</p>
// <p class="text-2" id="anonymous-element-0">Lorem ipsum dolor ...</p>
```

The IDs in the attribute value are always passed through `ARIA.getById` (see [[Utility Functions]]) when being returned so some values may end up being `null`.

```js
// Markup is:
// <div id="example-7" aria-labelledby="does-not-exist example-8">
// <div id="example-8">
var aria1 = new ARIA.Element(document.getElementById("example-8"));
aria1.labelledby; 
// -> [null, <div id="example-8">]
```

Despite the name, this constructor is not related to [[ARIA.Reference]], but some of the functionality is shared so you should familiarise yourself with that constructor as well.

## Default value

Before the attribute has been assigned, the value will be an empty array (`[]`).

```js
// Markup: <div id="example-9">
var aria2 = new ARIA.Element(document.getElementById("example-9"));
aria2.describedby; // -> null
```

## Hierarchy

1. [[ARIA.Property]]
2. [[ARIA.List]]
3. **ARIA.ReferenceList**

## Properties that use `ARIA.ReferenceList`

- `controls`
- `describedby`
- `flowto`
- `labelledby`
- `owns`
