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

This is a similar system to the [`<details>` and `<summary>` elements](https://css-tricks.com/quick-reminder-that-details-summary-is-the-easiest-way-ever-to-make-an-accordion/).

## Suported attributes

Here is a list of all currently supported WAI-ARIA attributes, the `aria` property that works with that attribute, the constructor used for the attribute and any white-list of tokens.

<table>
    <caption>WAI-ARIA attributes supported by <code>aria.js</code></caption>
    <thead>
        <tr>
            <th scope="col">Attribute</th>
            <th scope="col"><code>aria</code> Property</th>
            <th scope="col">Constructor</th>
            <th scope="col">Accespted Tokens</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>aria-activedescendant</code></td>
            <td><code>activedescendant</code></td>
            <td><a href="#">ARIA.Reference</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-atomic</code></td>
            <td><code>atomic</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-autocomplete</code></td>
            <td><code>autocomplete</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>none</li>
                    <li>inline</li>
                    <li>list</li>
                    <li>both</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-busy</code></td>
            <td><code>busy</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-checked</code></td>
            <td><code>checked</code></td>
            <td><a href="#">ARIA.Tristate</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colcount</code></td>
            <td><code>colcount</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colindex</code></td>
            <td><code>colindex</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colspan</code></td>
            <td><code>colspan</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-controls</code></td>
            <td><code>controls</code></td>
            <td><a href="#">ARIA.ReferenceList</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-current</code></td>
            <td><code>current</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>false (either <code>false</code> or <code>"false"</code>)</li>
                    <li>true (either <code>true</code> or <code>"true"</code>)</li>
                    <li>page</li>
                    <li>step</li>
                    <li>location</li>
                    <li>date</li>
                    <li>time</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-describedby</code></td>
            <td><code>describedby</code></td>
            <td><a href="#">ARIA.ReferenceList</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-details</code></td>
            <td><code>details</code></td>
            <td><a href="#">ARIA.Reference</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-disabled</code></td>
            <td><code>disabled</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-dropeffect</code></td>
            <td><code>dropeffect</code></td>
            <td><a href="#">ARIA.List</a></td>
            <td>
                <ul>
                    <li>none</li>
                    <li>copy</li>
                    <li>execute</li>
                    <li>link</li>
                    <li>move</li>
                    <li>popup</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-errormessage</code></td>
            <td><code>errormessage</code></td>
            <td><a href="#">ARIA.Reference</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-expanded</code></td>
            <td><code>expanded</code></td>
            <td><a href="#">ARIA.UndefinedState</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-flowto</code></td>
            <td><code>flowto</code></td>
            <td><a href="#">ARIA.ReferenceList</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-grabbed</code></td>
            <td><code>grabbed</code></td>
            <td><a href="#">ARIA.UndefinedState</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-haspopup</code></td>
            <td><code>haspopup</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>false (either <code>false</code> or <code>"false"</code>)</li>
                    <li>true (either <code>true</code> or <code>"true"</code>)</li>
                    <li>menu</li>
                    <li>listbox</li>
                    <li>tree</li>
                    <li>grid</li>
                    <li>dialog</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-hidden</code></td>
            <td><code>hidden</code></td>
            <td><a href="#">ARIA.UndefinedState</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-invalid</code></td>
            <td><code>invalid</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>false (either <code>false</code> or <code>"false"</code>)</li>
                    <li>true (either <code>true</code> or <code>"true"</code>)</li>
                    <li>grammar</li>
                    <li>spelling</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-keyshortcuts</code></td>
            <td><code>keyshortcuts</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-label</code></td>
            <td><code>label</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-labelledby</code></td>
            <td><code>labelledby</code> or <code>labeledby</code></td>
            <td><a href="#">ARIA.ReferenceList</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-level</code></td>
            <td><code>level</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-live</code></td>
            <td><code>live</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>off</li>
                    <li>assertive</li>
                    <li>polite</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-modal</code></td>
            <td><code>modal</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-multiline</code></td>
            <td><code>multiline</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-multiselectable</code></td>
            <td><code>multiselectable</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-orientation</code></td>
            <td><code>orientation</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>undefined (either <code>undefined</code> or <code>"undefined"</code>)</li>
                    <li>horizontal</li>
                    <li>vertical</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-owns</code></td>
            <td><code>owns</code></td>
            <td><a href="#">ARIA.ReferenceList</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-placeholder</code></td>
            <td><code>placeholder</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-posinset</code></td>
            <td><code>posinset</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-pressed</code></td>
            <td><code>pressed</code></td>
            <td><a href="#">ARIA.Tristate</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-readonly</code></td>
            <td><code>readonly</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-relevant</code></td>
            <td><code>relevant</code></td>
            <td><a href="#">ARIA.List</a></td>
            <td>
                <ul>
                    <li>additions</li>
                    <li>all</li>
                    <li>removals</li>
                    <li>text</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-required</code></td>
            <td><code>required</code></td>
            <td><a href="#">ARIA.State</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-roledescription</code></td>
            <td><code>roledescription</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowcount</code></td>
            <td><code>rowcount</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowindex</code></td>
            <td><code>rowindex</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowspan</code></td>
            <td><code>rowspan</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-selected</code></td>
            <td><code>selected</code></td>
            <td><a href="#">ARIA.UndefinedState</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-setsize</code></td>
            <td><code>setsize</code></td>
            <td><a href="#">ARIA.Integer</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-sort</code></td>
            <td><code>sort</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td>
                <ul>
                    <li>none</li>
                    <li>ascending</li>
                    <li>descending</li>
                    <li>other</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><code>aria-valuemax</code></td>
            <td><code>valuemax</code></td>
            <td><a href="#">ARIA.Number</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuemin</code></td>
            <td><code>valuemin</code></td>
            <td><a href="#">ARIA.Number</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuenow</code></td>
            <td><code>valuenow</code></td>
            <td><a href="#">ARIA.Number</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuetext</code></td>
            <td><code>valuetext</code></td>
            <td><a href="#">ARIA.Property</a></td>
            <td></td>
        </tr>
        <tr>
            <td><code>role</code></td>
            <td></td>
            <td><a href="#">ARIA.List</a></td>
            <td>
                <ul>
                    <li>alert</li>
                    <li>alertdialog</li>
                    <li>application</li>
                    <li>article</li>
                    <li>banner</li>
                    <li>button</li>
                    <li>cell</li>
                    <li>checkbox</li>
                    <li>columnheader</li>
                    <li>complementary</li>
                    <li>combobox</li>
                    <li>contentinfo</li>
                    <li>definition</li>
                    <li>dialog</li>
                    <li>directory</li>
                    <li>document</li>
                    <li>feed</li>
                    <li>figure</li>
                    <li>form</li>
                    <li>grid</li>
                    <li>gridcell</li>
                    <li>group</li>
                    <li>heading</li>
                    <li>img</li>
                    <li>link</li>
                    <li>list</li>
                    <li>listbox</li>
                    <li>listitem</li>
                    <li>log</li>
                    <li>main</li>
                    <li>marquee</li>
                    <li>math</li>
                    <li>menu</li>
                    <li>menubar</li>
                    <li>menuitem</li>
                    <li>menuitemcheckbox</li>
                    <li>menuitemradio</li>
                    <li>navigation</li>
                    <li>none</li>
                    <li>note</li>
                    <li>option</li>
                    <li>presentation</li>
                    <li>progressbar</li>
                    <li>radio</li>
                    <li>radiogroup</li>
                    <li>region</li>
                    <li>row</li>
                    <li>rowgroup</li>
                    <li>rowheader</li>
                    <li>scrollbar</li>
                    <li>search</li>
                    <li>searchbox</li>
                    <li>separator</li>
                    <li>slider</li>
                    <li>spinbutton</li>
                    <li>status</li>
                    <li>switch</li>
                    <li>tab</li>
                    <li>table</li>
                    <li>tablist</li>
                    <li>tabpanel</li>
                    <li>term</li>
                    <li>textbox</li>
                    <li>timer</li>
                    <li>toolbar</li>
                    <li>tooltip</li>
                    <li>tree</li>
                    <li>treegrid</li>
                    <li>treeitem</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
