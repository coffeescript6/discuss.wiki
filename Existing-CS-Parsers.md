Coffeescript has been through many iterations and forks, many to add functionality to the original language and sometimes to fix ambiguities and outstanding issues.

In addition the original parser has become convoluted and is harder to add more features to.  As a result there are a lot of variants of the original parser at many levels of completeness and support for recent changes in the ES2015+ ecosystem.

This page is the beginning of a eventually comprehensive list of parsers.  The goal is to understand where future efforts should focus and to assess the amount of work necessary to bring CS6 to parity with the core features of ES6+.

Parsers:

- [jashkenas/coffeescript](https://github.com/coffeescript6/discuss/wiki/Parser:-jashkenas-Coffeescript) ([github](https://github.com/jashkenas/)) - The Original
- icedcoffee ([github](https://github.com/maxtaco/))([website](http://maxtaco.github.io/coffee-script/)) - Async/Await oriented, based on jashkenas/coffeescript
- [coffeescript redux](https://github.com/coffeescript6/discuss/wiki/Parser:-Coffeescript-Redux-(CS2)) aka CS2 ([github](https://github.com/michaelficarra/CoffeeScriptRedux)) - An attempt to rewrite from scratch
- coco ([github](https://github.com/satyr/coco)) - Based on the original parser
- decaf ([github](https://github.com/rainforestapp/decaf)) A coffeescript to ES.next transpiler
- Others?  Please add variations here.

and for completeness:

- Decaffeinate ([github](https://github.com/decaffeinate/)) - Convert Coffeescript into Javascript
- Acorn ([github](https://github.com/ternjs/acorn)) - The parser behind Babel, ES5+ to ES3 parser
- Esprima ([github](https://github.com/jquery/esprima)) - A new JS-Parser
