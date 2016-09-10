# jashkenas/coffeescript
===
A breakdown of the original Coffeescript parser, to help understand and eventually provide a guide to adding to.
Based on the thread [here](https://github.com/coffeescript6/discuss/issues/25): 

The original Coffeescript Parser

## Pros

- It gets the job done.
- There’s coffeelint.
- The "standard" to ensure compatibility with.

## Cons

- Codebase is crufty and convoluted
- Many pull requests are mired and may never be integrated
- Adding new features is complicated
- It is too permissive: It accepts more input code as legal than was intended, while still outputting valid JavaScript. This has led to disagreements on what is legal CoffeeScript and what is not.


# Parser Overview 


## Parser Details:
Excerpt from CS [Pull Request](https://github.com/GeoffreyBooth/coffeescript/pull/2#issuecomment-236114725) by JimPanic


## ES2013 Compliance:

## ES2015 compliance: