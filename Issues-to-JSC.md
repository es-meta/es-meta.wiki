<!-- When you add, remove, or move an item on this page, also update its counts in Home.md. -->

GitHub repo: https://github.com/mbbill/JSC.js

## Issues

### Open

### Confirmed

1. [#324681](https://bugs.webkit.org/show_bug.cgi?id=324681) Reflect.ownKeys on an arguments object puts a String key after Symbol.iterator
1. [#324664](https://bugs.webkit.org/show_bug.cgi?id=324664) ArrayBuffer throws TypeError from GetFunctionRealm instead of propagating the Proxy get trap's exception
1. [#320831](https://bugs.webkit.org/show_bug.cgi?id=320831) Promise.withResolvers returns properties in the wrong order
1. [#247429](https://bugs.webkit.org/show_bug.cgi?id=247429) Order of properties for class as static field
1. [#247427](https://bugs.webkit.org/show_bug.cgi?id=247427) Setting `[[Prototype]]` of global object in JSC shell should not throw `TypeError`

### Fixed

1. [#320830](https://bugs.webkit.org/show_bug.cgi?id=320830) Array.prototype.toSpliced throws TypeError instead of RangeError when length is Infinity
1. [#247789](https://bugs.webkit.org/show_bug.cgi?id=247789) new-target Syntax Error
1. [#247788](https://bugs.webkit.org/show_bug.cgi?id=247788) Invalid postfix operator and nullish coaleascing inside a block in strict mode
1. [#247787](https://bugs.webkit.org/show_bug.cgi?id=247787) Order between tdz error and others in `for` statement or class
1. [#247785](https://bugs.webkit.org/show_bug.cgi?id=247785) TypeError in parameter destructuring in async function should be a rejected promise
1. [#247725](https://bugs.webkit.org/show_bug.cgi?id=247725) Computed Name in Async Method
1. [#247606](https://bugs.webkit.org/show_bug.cgi?id=247606) Access of template literal in LHS throws unexpected `SyntaxError`
1. [#247497](https://bugs.webkit.org/show_bug.cgi?id=247497) Access of import in LHS throws unexpected `SyntaxError`
1. [#247436](https://bugs.webkit.org/show_bug.cgi?id=247436) `in` operator inside for statement destructuring
1. [#247435](https://bugs.webkit.org/show_bug.cgi?id=247435) Property access of sparse array in LHS throws unexpected `SyntaxError`
1. [#247433](https://bugs.webkit.org/show_bug.cgi?id=247433) SyntaxError is thrown when parameter in array pattern and function have same name
1. [#247432](https://bugs.webkit.org/show_bug.cgi?id=247432) TypeError is expected when reassigning to `const` during destructuring in for statement
1. [#247431](https://bugs.webkit.org/show_bug.cgi?id=247431) Ignored TypeError upon optional function call chain
1. [#247428](https://bugs.webkit.org/show_bug.cgi?id=247428) Reassigning to class name during static field initialization
1. [#247426](https://bugs.webkit.org/show_bug.cgi?id=247426) Duplicated name in class static block should be normal but throws SyntaxError
1. [#247424](https://bugs.webkit.org/show_bug.cgi?id=247424) Wrong names of getter and setter "0" for class
