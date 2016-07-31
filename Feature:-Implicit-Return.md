Whenever a CoffeeScript function is invoked, if no explicit return statement is executed, the function will implicitly return the value of the last expression to be evaluated in the function body. This is known as an *implicit return*.

## The Issue

In CoffeeScript, (almost) everything is an expression. Blocks evaluate to the value of the last expression to be evaluated during the execution of the block. Implicit returns are consistent with this, however, the feature has always been controversial.

There is a (disputed) performance cost associated with generating and returning values that are immediately garbage collected where a function is invoked for its side effects, and the return value is not used.

## Status

Within this project, no consensus has been established yet. The options are:

1. Keep the current behaviour.
2. Introduce syntax (for example, new function operators) that disable the feature on specific functions.
3. Introduce compiler options, so the feature can be disabled on specific files (possibly for a whole project).
3. Remove the feature entirely.

Option 4 is unlikely, as it is at odds with the design of CoffeeScript. Ashkenas has always favoured Option 1.

## Background

This has been discussed many times. This is an incomplete list:

- [CoffeeScript Gripes?][1] (CS6 #13)
- [Remove implicit returns?][2] (CS #2477)
- [Hate this implicit return statement. Proposal to add returnless function arrow][3] (CS #4210)
- [!-> define no return function, can you add this new feature?][4] (CS #4173)
- [Add a "returns" keyword so that code avoiding implicit returns makes more sense.][5] (CS #3081)
- [Empty returns][6] (CS #2923)

[1]: https://github.com/coffeescript6/discuss/issues/13
[2]: https://github.com/jashkenas/coffeescript/issues/2477
[3]: https://github.com/jashkenas/coffeescript/issues/4210
[4]: https://github.com/jashkenas/coffeescript/issues/4173
[5]: https://github.com/jashkenas/coffeescript/issues/3081
[6]: https://github.com/jashkenas/coffeescript/issues/2923