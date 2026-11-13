<!-- When you add, remove, or move an item on this page, also update its counts in Home.md. -->

GitHub repo: https://github.com/babel/babel

## Issues

### Open

### Confirmed

1. [#15186](https://github.com/babel/babel/issues/15186) Wrong TDZ logic (switch-case and class in function)
1. [#15155](https://github.com/babel/babel/issues/15155) Non-contructable functions become constructable
1. [#15139](https://github.com/babel/babel/issues/15139) Assigning `new.target` as a default parameter with same name throws `TypeError`
1. [#15000](https://github.com/babel/babel/issues/15000) Re-assignment to class during static field initialization
1. [#14999](https://github.com/babel/babel/issues/14999) Wrong evaluation order when using spread in function argument

### Fixed

1. [#15178](https://github.com/babel/babel/issues/15178) Symbol.toPrimitive returning non-primitive value in class computed field
1. [#15177](https://github.com/babel/babel/issues/15177) Nested iterators results in infinite loop
1. [#15175](https://github.com/babel/babel/issues/15175) Static scope should not be considered as TDZ
1. [#15172](https://github.com/babel/babel/issues/15172) Invalid yield* in `Symbol.iterator`
1. [#15171](https://github.com/babel/babel/issues/15171) Assignment to constant variables is not prevented using `tdz` option
1. [#15170](https://github.com/babel/babel/issues/15170) (Crash) Async arrow function with same parameter name under noNewArrow assumption
1. [#15169](https://github.com/babel/babel/issues/15169) Deleting super property
1. [#15168](https://github.com/babel/babel/issues/15168) Empty array destructuring with async generator function results in infinite loop
1. [#15154](https://github.com/babel/babel/issues/15154) Destructuring empty array with invalid Symbol.iterator
1. [#15150](https://github.com/babel/babel/issues/15150) `let` to `var` allows forward reference (use in definition)
1. [#15142](https://github.com/babel/babel/issues/15142) Babel crashes when an async function returns `await` in sparse array
1. [#15140](https://github.com/babel/babel/issues/15140) Getter should be shadowed by shorthand property
1. [#15128](https://github.com/babel/babel/issues/15128) Deleting `this` during static field initialization in strict mode results in `SyntaxError`
1. [#15127](https://github.com/babel/babel/issues/15127) Babel crashes when using `await` as an identifier in ForInOfHead
1. [#15105](https://github.com/babel/babel/issues/15105) Wrong error name
1. [#15101](https://github.com/babel/babel/issues/15101) (Babel transpilation fail) For await shadowing
1. [#15100](https://github.com/babel/babel/issues/15100) (Babel transpilation fail) Empty object destructuring in for-lexical declaration should be allowed
1. [#15099](https://github.com/babel/babel/issues/15099) (Babel transpilation fail) Duplicated name in class static block should be allowed
1. [#15098](https://github.com/babel/babel/issues/15098) `in` operator in computed field
1. [#15013](https://github.com/babel/babel/issues/15013) `in` operator with non-object in private static fields
1. [#15012](https://github.com/babel/babel/issues/15012) Generator with array pattern parameter
1. [#14983](https://github.com/babel/babel/issues/14983) Destructuring sparse array with rest
1. [#14982](https://github.com/babel/babel/issues/14982) Destructuring null with rest
1. [#14981](https://github.com/babel/babel/issues/14981) Destructuring sparse array with duplicated names
1. [#14978](https://github.com/babel/babel/issues/14978) A transpiled generator should not have enumerable properties
