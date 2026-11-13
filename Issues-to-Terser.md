<!-- When you add, remove, or move an item on this page, also update its counts in Home.md. -->

GitHub repo: https://github.com/terser/terser

## Issues

### Open

### Confirmed

1. [#1299](https://github.com/terser/terser/issues/1299) Terser removes division by `0n`
1. [#1297](https://github.com/terser/terser/issues/1297) `TypeError` at `in` operator gets removed
1. [#1296](https://github.com/terser/terser/issues/1296) `await + 0` or `await ()` become `await 0` in strict mode
1. [#1294](https://github.com/terser/terser/issues/1294) Terser removes destructuring generator
1. [#1291](https://github.com/terser/terser/issues/1291) `ReferenceError` before lexical declaration gets removed
1. [#1287](https://github.com/terser/terser/issues/1287) Object destructuring and function definition in one switch statement
1. [#1286](https://github.com/terser/terser/issues/1286) `await` as an identifier in strict mode
1. [#1284](https://github.com/terser/terser/issues/1284) Terser removes reassignment to `const`
1. [#1283](https://github.com/terser/terser/issues/1283) `instanceof` non-constructor gets removed

### Fixed

1. [#1300](https://github.com/terser/terser/issues/1300) (crash) Using private static fields with `in` operator in itself
1. [#1298](https://github.com/terser/terser/issues/1298) IIFE that returns optional call results in syntax error
1. [#1295](https://github.com/terser/terser/issues/1295) Inconsistent function length when `void` is given as default parameter
1. [#1293](https://github.com/terser/terser/issues/1293) Terser fails when an empty destructuring at for head is present
1. [#1292](https://github.com/terser/terser/issues/1292) Terser fails when a class expression is present in if condition
1. [#1281](https://github.com/terser/terser/issues/1281) Terser compresses left-hand side in for-loop as a literal value
