# aria.js

A helper library for working with WAI-ARIA attributes, designed to make manipulating them as simple as possible.

## How to use the library

The library optionally adds a new property to all elements: `aria`, containing properties for all WAI-ARIA attributes.

- Set attributes quickly and logically.

  ```js
  // <div id="set-1">
  document.getElementById("set-1").aria.label = "Just testing";
  // <div id="set-1" aria-label="Just testing">

  // <div id="set-2">
  document.getElementById("set-2").aria.checked = true;
  // <div id="set-2" aria-checked="true">

  // <div id="set-3-1">
  // <div id="set-3-2">
  document.getElementById("set-3-1").aria.controls = document.getElementById("set-3-2");
  // <div id="set-3-1" aria-controls="set-3-2">
  // <div id="set-3-2">
  ```

- White-list valid tokens and see warnings when trying to set different values (warnings can be disabled by setting a property on the global `ARIA` variable).

  ```js
  // <div id="white-list-1">
  document.getElementById("white-list-1").aria.live = "probably";
  // <div id="white-list-1">
  // warns: "aria.js: 'probably' is not a valid token for the 'aria-live' attribute"
  ```

- Get sensible values from the properties.

  ```js
  // <div id="get-1" aria-placeholder="Hello world">
  document.getElementById("get-1").aria.placeholder;
  // -> "Hello world"

  // <div id="get-2" aria-busy="true">
  document.getElementById("get-2").aria.busy;
  // -> true

  // <div id="get-3">
  // <div id="get-4" aria-activedescendant="get-3">
  document.getElementById("get-4").aria.activedescendant;
  // -> <div id="get-3">

  // <div id="get-5" aria-flowto="get-6">
  // <div id="get-6">
  document.getElementById("get-5").aria.flowto;
  // -> [<div id="get-6">]
  ```

- Remove the attributes easily.

  ```js
  // <div id="remove-1" aria-modal="true">
  document.getElementById("remove-1").aria.modal = "";
  // <div id="remove-1">

  // <div id="remove-2" aria-pressed="mixed">
  delete document.getElementById("remove-2").aria.pressed;
  // <div id="remove-2">
  ```

  **aria.js** uses the ES6 [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) function to listen for the `delete` operator and adds a `setTimeout`-based fallback for browsers that don't understand `Proxy`. As a result, older browsers will asynchronously remove properties with the `delete` operator. In all browsers, setting the property to an empty string (`""`) will remove the attribute instantly.

- Get and set roles with ease, with validation included.

  ```js
  // <div id="role-1">
  document.getElementById("role-1").role = "button";
  // <div id="role-1" role="button">
  document.getElementById("role-1").role;
  // -> ["button"]
  ```

- Enjoy some utility functions added to a global `ARIA` variable.

  ```js
  // <div id="util-1">
  // <div class="util-2">
  ARIA.identify(document.getElementById("util-1"));
  // -> "util-1"
  ARIA.identify(document.querySelector(".util-2"));
  // -> "anonymous-element-0"
  // <div class="util-2" id="anonymous-element-0">

  ARIA.normalise("selected");
  // -> "aria-selected"
  ARIA.normalise("aria-haspopup");
  // -> "aria-haspopup"
  ```

  `ARIA.normalise` has the alias `ARIA.normalize` to assist developers who know/prefer American English. The two methods are completely interchangeable - updating one will automatically change the other.

- Work without the `aria` property by using an alternative interface - perfect for third-party libraries which don't control the environment (see [[Third Party]]).

  ```js
  // <div id="interface-1" aria-valuenow="10">
  var element = new ARIA.Element(document.getElementById("interface-1"));
  element.valuenow;
  // -> 10
  element.required = true;
  // <div id="interface-1" aria-valuenow="10" aria-required="true">
  ```

## Suported attributes

Here is a list of all currently supported WAI-ARIA attributes, the `aria` property that works with that attribute, the constructor used for the attribute and any white-list of tokens.

<table>
    <caption>WAI-ARIA attributes supported by <code>aria.js</code></caption>
    <thead>
        <tr>
            <th scope="col">Attribute</th>
            <th scope="col"><code>aria</code> Property</th>
            <th scope="col">Constructor</th>
            <th scope="col">Valid Tokens</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>aria-activedescendant</code></td>
            <td><code>activedescendant</code></td>
            <td>[[ARIA.Reference]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-atomic</code></td>
            <td><code>atomic</code></td>
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-autocomplete</code></td>
            <td><code>autocomplete</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-checked</code></td>
            <td><code>checked</code></td>
            <td>[[ARIA.Tristate]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colcount</code></td>
            <td><code>colcount</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colindex</code></td>
            <td><code>colindex</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-colspan</code></td>
            <td><code>colspan</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-controls</code></td>
            <td><code>controls</code></td>
            <td>[[ARIA.ReferenceList]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-current</code></td>
            <td><code>current</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.ReferenceList]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-details</code></td>
            <td><code>details</code></td>
            <td>[[ARIA.Reference]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-disabled</code></td>
            <td><code>disabled</code></td>
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-dropeffect</code></td>
            <td><code>dropeffect</code></td>
            <td>[[ARIA.List]]</td>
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
            <td>[[ARIA.Reference]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-expanded</code></td>
            <td><code>expanded</code></td>
            <td>[[ARIA.UndefinedState]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-flowto</code></td>
            <td><code>flowto</code></td>
            <td>[[ARIA.ReferenceList]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-grabbed</code></td>
            <td><code>grabbed</code></td>
            <td>[[ARIA.UndefinedState]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-haspopup</code></td>
            <td><code>haspopup</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.UndefinedState]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-invalid</code></td>
            <td><code>invalid</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.Property]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-label</code></td>
            <td><code>label</code></td>
            <td>[[ARIA.Property]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-labelledby</code></td>
            <td><code>labelledby</code> or <code>labeledby</code></td>
            <td>[[ARIA.ReferenceList]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-level</code></td>
            <td><code>level</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-live</code></td>
            <td><code>live</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-multiline</code></td>
            <td><code>multiline</code></td>
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-multiselectable</code></td>
            <td><code>multiselectable</code></td>
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-orientation</code></td>
            <td><code>orientation</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.ReferenceList]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-placeholder</code></td>
            <td><code>placeholder</code></td>
            <td>[[ARIA.Property]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-posinset</code></td>
            <td><code>posinset</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-pressed</code></td>
            <td><code>pressed</code></td>
            <td>[[ARIA.Tristate]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-readonly</code></td>
            <td><code>readonly</code></td>
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-relevant</code></td>
            <td><code>relevant</code></td>
            <td>[[ARIA.List]]</td>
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
            <td>[[ARIA.State]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-roledescription</code></td>
            <td><code>roledescription</code></td>
            <td>[[ARIA.Property]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowcount</code></td>
            <td><code>rowcount</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowindex</code></td>
            <td><code>rowindex</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-rowspan</code></td>
            <td><code>rowspan</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-selected</code></td>
            <td><code>selected</code></td>
            <td>[[ARIA.UndefinedState]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-setsize</code></td>
            <td><code>setsize</code></td>
            <td>[[ARIA.Integer]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-sort</code></td>
            <td><code>sort</code></td>
            <td>[[ARIA.Property]]</td>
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
            <td>[[ARIA.Number]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuemin</code></td>
            <td><code>valuemin</code></td>
            <td>[[ARIA.Number]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuenow</code></td>
            <td><code>valuenow</code></td>
            <td>[[ARIA.Number]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>aria-valuetext</code></td>
            <td><code>valuetext</code></td>
            <td>[[ARIA.Property]]</td>
            <td></td>
        </tr>
        <tr>
            <td><code>role</code></td>
            <td><code>role</code> (optional)</td>
            <td>[[ARIA.List]]</td>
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

The `role` attribute can either be manipulated using the `aria.role` property or the `role` property.

```js
// These lines achieve the same thing:
document.getElementById("role-example").aria.role = "button";
document.getElementById("role-example").role = "button";
```
