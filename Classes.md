# Classes

Because `aria.js` has to work in IE11, it cannot use the `class` keyword. Instead, it uses `ARIA.createClass` to simplify the process of working with the `prototype` property.

## Creating a Simple Class

A class can be created simply by passing an object of methods to `ARIA.createClass`. The constructor function is the `init` method, although including it is optional.

```js
var Foo = ARIA.createClass({

    init: function (name) {
        this.name = name;
    },

    getName: function () {
        return this.name;
    }
    
});

var foo = new Foo("Alpha");
foo.getName(); // -> "Alpha"
```

## Sub-classing

To create a sub-class, pass the parent class to `ARIA.createClass` as the first parameter. Methods can have use a magic `$super` property which references the parent method.

```js
var Bar = ARIA.createClass(Foo, {

    init: function (name, age) {
        this.$super(name);
        this.age = age;
    },

    getAge: function () {
        return this.age;
    }
    
});

var bar = new Bar("Bravo", 50);
bar.getName(); // -> "Bravo"
bar.getAge(); // -> 50
```

## Adding Methods

You can add methods by manipulating the `prototype` property, but any methods added that way won't have access to the magic `$super` property. To add a method with access to the magic `$super` property, use either `addMethod` or `addMethods` properties (one is an alias of the other). Those methods will either take a single parameter (and object of method names to functions) or a string for the method name and function.

```js
Foo.prototype.getData = function () {
    return "Name: " + this.name;
};

Bar.addMethod("getData", function () {
    return this.$super() + ", Age: " + this.age;
});
// We also could have written:
// Bar.addMethod({ getData: function () { ... } });
// Bar.addMethods("getData", function () { ... });
// Bar.addMethods({ getData: function () { ... } });

foo.getData(); // -> "Name: Alpha"
bar.getData(); // -> "Name: Bravo, Age: 50"
```



