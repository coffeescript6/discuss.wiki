One of the breaking changes that resulted from ES6 is the creation of the `class` keyword.  While there are quite a few shared idioms in the ES6 version, there are quite a few incompatibilities which have to be dealt with, especially since these features already existed in CS.

[Here is a reference on ES6 classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

[Here is a reference on CS classes](https://www.jimmycuadra.com/posts/coffeescript-classes-under-the-hood/)

In reality CS expands on the ES native function by adding member functions and member variables as prototype members of the function.   

Part of this is how ES deals with the `new` keyword (From [this post](https://github.com/jashkenas/coffeescript/issues/4233#issuecomment-226352724))
:   
> "using new with a constructor that returns an object will evaluate to the returned object, whereas returning any non-object will evaluate to the new instance." 

Basic CS Classes:

```
class A

class B extends class A
```

Which results in the following JS currently:
```
// Hoist our variables and a function to 'extend' one object by another
// by setting the child object's member prototypes from one object to another.
// The 'extend' function is only included if the `extend` keyword is used. 
var A,  
    B,
    extend = function(child, parent) { 
      for (var key in parent) { 
        // Set any non JS functions and properties to the child
        if (hasProp.call(parent, key)) child[key] = parent[key]; 
      } 
      // Establish prototype link, and correctly assign the constructor property 
      // for all instances of the child
      function ctor() { 
        this.constructor = child; 
      } 
      ctor.prototype = parent.prototype; 
      child.prototype = new ctor(); 
      child.__super__ = parent.prototype; 
      return child; 
    },
    // Shortcut function
    hasProp = {}.hasOwnProperty;

// Wrap this new function in a closure (and call it) to set our internal state
A = (function() {
  function A() {}

  return A;

})();

// Wrap this new function in a closure (and call it) to set our internal state
B = (function(superClass) {
  extend(B, superClass);

  function B() {
    return B.__super__.constructor.apply(this, arguments);
  }

  return B;

})(A = (function() {
  function A() {}

  return A;

})());
```

The equivelent CS6 -> ES6 code would be:

```
# Coffeescript
class A

class B extends A
```

transforms into:

```
// ES6
class A {};

class B extends A {}; 
```

## How ES6 changes from the original CS classes

* Addition of several keyword, such as `static` and `get/set`.
* How class inheritance is inferred (ES6 now uses Symbols for inheritance chains)
* Usage rules for `super`
* Inline statements within a class definition are not directly supported.

## ES6 Documentation

* [Here is a reference on ES6 classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
* Mozilla [ES6 classes in depth](https://hacks.mozilla.org/2015/07/es6-in-depth-classes/)
* A Great [ES6 Class](https://googlechrome.github.io/samples/classes-es6/index.html) example.


## CS Class Keywords/Sugar

* class
* new
* extends
* super
* constructor
* @ (this)

## ES6 Class Keywords

* class
* new
* extends
* constructor
* static
* get/set
* super
* const
* \_\_proto\_\_

#Oddities of ES6
ES6 doesn't do class hoisting: in other words definitions of a class must occur before they are called/created.

ES6 can have a class definition: `class Example {}` or named and unnamed class statements: `var ex = class Example {}` and `var ex = class {}`

Definitions inside a class are run as if the `strict` keyword is in effect.

ES6 classes allow only functions and methods, and don't support the notion of inline code within the class.  CoffeeScript allows declaration of variables and random execution in the class definition. 
  
ES6 uses the new [Symbol primary type](https://hacks.mozilla.org/2015/06/es6-in-depth-symbols/) to evaluate `instanceof` : 

> __Making instanceof extensible.__ In ES6, the expression `object instanceof constructor` is specified as a method of the constructor: `constructor[Symbol.hasInstance](object)`. This means it is extensible.


ES6 Class methods are [not enumerable](https://hacks.mozilla.org/2015/07/es6-in-depth-classes/)

In ES6 the `super` keyword can only be called once in the constructor. In derived classes, `super()` must be called before you can use `this`. Leaving this out will cause a reference error.

ES6 class prototype.constructor can't be changed. For instance the `MyClass.prototype.constructor` property is non-writeable, non-enumerable, and non-configurable