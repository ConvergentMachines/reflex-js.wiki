# Contract Functions Docs

**[Project](https://github.com/webqit/subscript) • [Motivation](https://github.com/webqit/subscript#motivation) • [Overview](https://github.com/webqit/subscript#an-overview) • [Polyfill](https://github.com/webqit/subscript#the-polyfill) • [Discusions](https://github.com/webqit/subscript/discussions) • [Issues](https://github.com/webqit/subscript/issues)**

## Description

Contract Functions are a proposed new type of JavaScript function that enable fine-grained Reactive Programming in the *imperative* form and *linear* flow of the language, where every logic expressed is maintained as a "contract" throughout the lifetime of the program!

### Formal Syntax

Contract Functions have a distinguishing syntax: a double star notation.

```js
function** calculate() {
  // Function body
}
```

<details><summary>Show more</summary>

```js
// As function expression
const calculate = function** () {
  // Function body
}
```

```js
// As object property
const object = {
  calculate: function** () {
    // Function body
  },
}
```

```js
// As object method
const object = {
  **calculate() {
    // Function body
  },
}
```

```js
// As class method
class Object {
  **calculate() {
    // Function body
  }
}
```

```js
// As function constructor
let contractFunction = ContractFunction( functionBody );
let contractFunction = ContractFunction( arg1, ... argN, functionBody );
```

</details>

> That may already be striking a similarity with the [Generator Functions syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*), but we'll come to that soon!

Function body is any regular piece of code that needs to be automatically maintained as a "contract" with its dependencies:

```js
let count = 10; // External dependency
function** calculate(factor) {
  // Reactive expressions
  let doubled = count * factor;
  console.log(doubled);
}
```

Return value is a two-part array that contains both the function's actual return value and a special `reflect` function for getting the contract to reflect updates:

```js
let [ returnValue, reflect ] = calculate(2);
console.log(returnValue); // undefined
```

<details><summary>Console</summary>

| doubled | returnValue |
| ------- | ----------- |
| `20`    | `undefined` |

</details>

<details><summary>Differences from earlier versions</summary>

In earlier iterations of the idea, the reflection mechanism was a `.thread()` static method on the function object itself!

```js
let returnValue1 = calculate(2);
calculate.thread(...references);
```

But Contract Functions are stateful and the reflection mechanism needs to be associated with the internal state created on each instance!

```js
let [ returnValue2, reflect2 ] = calculate(4);
reflect2(...references);
```

```javascript
let [ returnValue3, reflect3 ] = calculate(6);
reflect3(...references);
```

The functions `reflect2` and `reflect3` are tied to two different states of `calculate`!

</details>

The `reflect()` function takes just the string representation of the external dependencies that have changed and need to be reflected in the contract:

```js
count = 20;
reflect('count');
```

<details><summary>Console</summary>

| doubled |
| ------- |
| `40`    |

</details>

Path dependencies are expressed in array notation. And multiple dependencies can be reflected at once, if they changed at once:

```js
count++;
object.property = value;
reflect('count', [ 'object', 'property' ]);
```

Return value for the `reflect()` function itself is determined by where the reflection terminates within the function body:

```js
let count = 10; // External dependency
function** calculate(factor) {
  // Reactive expressions
  let doubled = count * factor;
  if (doubled > 40) {
    return Promise.resolve(doubled);
  }
  return doubled;
}
```

```js
let [ returnValue, reflect ] = calculate(4);
console.log(returnValue); // 40
```

<details><summary>Console</summary>

| returnValue |
| ------- |
| `40`    |

</details>

```js
count = 20;
returnValue = reflect('count');
console.log(returnValue);
```

<details><summary>Console</summary>

| returnValue      |
| ---------------- |
| `Promise { 80 }` |

</details>

### Change Propagation

Reactivity exists with Contract Functions where there are dependencies "up" the scope to respond to! And here's the mental model for that:

`┌─` a change *happens outside* function scope

`└─` is *propagated into* function, then *self-propagates down* `─┐`

Changes within the function body itself is *self-propagation* all the way, going "top-down" the scope, but re-running only those expressions that depend on the specific change, and rippling down the dependency graph!

Below is a good way to see that: a Contract Function having `score` as an external dependency, with lines having been drawn to show the dependency graph for that variable, or, in other words, the deterministic update path for that dependency:

```js
let score = 40;
```

```js
function** ui() {
  let divElement = document.createElement('div');
  // >>─────────┐
  let tense = score > 50 ? 'passed' : 'failed';
  //    └─>────────────────────────────────────┐
  let message = `Hi ${ p.firstName }, you ${ tense } this test!`;
  //    │
  let sp│anElement = document.createElement('span');
  //    └─>──────────────┐
  let fullMessage = [ message, ' ', 'Thank you!' ].join( '' );
  //    └─>─────────────────────────────┐
  let broadcast = { [ p.username ]: fullMessage };
  //    │
  let se│ctionElement = document.createElement('section');
  //    ├─>─────────────────────────────────────────┐
  let br│oadcastInstance = new BroadcastMessage( broadcast );
  //    └─>───────┐ └─>──────────┐
  console.log( broadcast, broadcastInstance );

  document.body.append(divElement, spanElement, sectionElement);
}
```

```js
let [ returnValue, reflect ] = ui();
```

It turns out, it's the same mental model you would have drawn as you set out to think about your code! And that's the whole algorithm around change propagation: **being just how anyone would *predict* it**!

Plus, there's a hunble brag: that "pixel-perfect" level of fine-grained reactivity that the same algorithm translates to - which you could never model manually; that precision that means *no more*, *no less* performance - which you could never achieve with manual optimization; yet, all without working for it!

### Heuristics

Contract Functions are designed to rather "understand" your code - using good compile-time (and a bit of runtime) heuristics - than impose constraints over how you write your code. This lets us enjoy the full range of language features without “loosing" reactivity!

For example, expressions that reference deep object properties are bound to updates that actually happen along those specific paths:

```js
let username = candidate.username;
let avatarUrl = candidate.profile.avatar;
```

So, above, the first expression responds only when the `candidate.username` property is updated or deleted, or when the root object `candidate` is changed. And the second expression responds only when the `candidate.profile.avatar` property or the parent path `candidate.profile` is updated or deleted, or when the root object `candidate` is changed.

And all of that holds even with a dynamic syntax:

```js
let username = candidate[1 ? 'username' : 'name'];
let avatarUrl = (1 ? candidate : {}).profile?.avatar;
```

Also, the two expressions continue to be treated individually - as two distinct contracts - even when combined in one declaration:

```js
let username = candidate.username, avatarUrl = candidate.profile.avatar;
```

Heuristics make it all work with all of ES6+ syntax niceties. Thus, they continue to be two distinct contracts (and reactivity remains fine-grained) even with a destructuring syntax:

```js
let { username, profile: { avatar: avatarUrl } } = candidate;
```

And even when so dynamically destructured:

```js
let profileProp = ''avatar';
let { username, profile: { [ profileProp ]: avatarUrl } } = candidate;
```

### Flow Control

Contract Functions treat conditional expressions and loops as contract. And these are able to reflect updates to their dependencies in granular details.

#### Conditionals

"If/else" statements are bound to references in their "test" expression - `testExpr` - and an update to those dependencies is reflected via a re-run of the whole block. Nested "if/else" statements reflect their own dependencies in isolation, but subject to when the state of the parent condition is truthy for the branch they are nested in:

```js
//┌────<─┬┬─>──────────────────────┐
if ( testExpr1 ) {              // |
  // consequentBlock1              |
} else if ( testExpr2 ) { // >───┐ |
  // consequentBlock2            | |
} else {                      // | |
  // alternateBlock              | |
} //└────────────────────────────┘ |
//└────────────────────────────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-evaluate parent block
reflect('testExpr1');
```

```js
// Re-evaluate child block
// But this is subject to when the state of parent's testExpr1 (via memoization) is "falsey"
reflect('testExpr2');
```

</details>

"Switch" statements are bound to references in their "switch/case" expressions - `operandExpr`, `caseExpr` - and an update to those dependencies is reflected via a re-run of the whole block:

```js
//┌──────<─┬┬─>────────────────────┐
switch( operandExpr ) {         // |
  case caseExpr1: // >─────────────┤
    // consequentBlock1            |
    break;                      // |
  case caseExpr2: // >─────────────┤
    // consequentBlock2            |
    break;                      // |
  default: // >────────────────────┤
    // defaultBlock                |
}                               // |
//└────────────────────────────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-evaluate whole block
reflect('operandExpr');
```

```js
// Re-evaluate whole block
reflect('caseExpr2');
```

</details>

Conditional expressions with logical and ternary operators also work as conditional contracts. These expressions are bound to references in their “test" expression - `testExpr` - and an update to those dependencies is reflected via a re-run of the whole statement:

```js
// Logical expression
let result = testExpr && consequentExpr || alternateExpr; // ┐
//└───────────<─┴┴─>─────────────────────────────────────────┘
```

```js
// Ternary expression
let result = testExpr ? consequentExpr : alternateExpr; // ──┐
//└───────────<─┴┴─>─────────────────────────────────────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-evaluate whole statement
reflect('testExpr');
```

```js
// Re-evaluate whole statement
// But this is subject to when the state of testExpr (via memoization) is "falsey"
reflect('alternateExpr');
```

</details>

##### Fine-Grained Reflections Within Conditionals

Being each a contract of their own, individual expressions within each branch of a conditional construct can reflect their own dependencies in isolation. This time, this is subject to when the "memoized" state of the conditional construct is “truthy" for the branch!

<details><summary>Example</summary>

In the nested "if" construct below...

```js
if (parentTestExpr) {
  if (testExpr) {
  } else {
    console.log(reference);
  }
}
```

...the `console.log()` expression will reflect an update to its `reference` when both `parentTestExpr` is truthy and `testExpr` is falsey.

</details>

#### Loops

When the parameters of a loop contain references, the loop is bound to those references. This lets us have loops as a contract.

A "for" loop is bound to references in its 3-statement definition - `initStatement`, `testStatement`, `incrementStatement` - and an update to those dependencies is reflected via a re-run of the loop:

```js
//┌─────<─┬┬──────────────┬┬──────────────┬┬─>──────────────┐
for (initStatement; testStatement; incrementStatement) { // |
  // Loop block                                             |
}                                                        // |
//└─────────────────────────────────────────────────────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-run whole loop
reflect('testStatement');
```

```js
// Re-run whole loop
reflect('initStatement');
```

</details>

"While" and "do ... while" loops are bound to references in their "test" expression - `testExpr` - and an update to those dependencies is reflected via a re-run of the loop:

```js
//┌─────<─┬┬─>──────────┐
while (testExpr) {   // |
  // Loop block         |
}                    // |
//└─────────────────────┘
```

```js
//┌─────────────────────┐
do {                 // |
  // Loop block         |
} while (testExpr);  // |
//└───────<─┴┴─>────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-run whole loop
reflect('testExpr');
```

</details>

"For ... of" and “for … in" loops are bound to references in their iteratee - `iteratee` - and an update to those dependencies is reflected via a re-run of the loop:

```js
//┌─────────────────<─┬┬─>───────┐
for (let value of iteratee) { // |
  // Loop body                   |
}                             // |
//└──────────────────────────────┘
```

```js
//┌───────────────<─┬┬─>─────────┐
for (let key in iteratee) {   // |
  // Loop body                   |
}                             // |
//└──────────────────────────────┘
```

<details><summary>Show Reflection</summary>

```js
// Re-run whole loop
reflect('iteratee');
```

</details>

##### Fine-Grained Reflections Within Loops

Being each a contract of their own, individual expressions in the body of a loop can reflect their own dependencies in isolation. Here, refelction happens statically in the "already-made" iterations of the loop - meaning, without the loop itself ever knowing.

<details><summary>Example</summary>

In the loop below...

```js
let sourceItems = [ 'one', 'two', 'three', 'four', 'five' ];
let targetItems = [];
let prefix = '';
```

```js
function** loop() {
  for ( let index = 0; index < sourceItems.length; index ++ ) {
    console.log( `Current iteration index is: ${ index }, and value is: '${ sourceItems[ index ] }'` );
    targetItems[ index ] = prefix + sourceItems[ index ];
  }
}
let [ , reflect ] = loop();
```

...an update to the reference `prefix` will be reflected by the second statement (specifically) in each "already-made" iteration of the loop - without restarting the loop.

```js
// >> Skips the loop;
// >> Gets each "already-made" iteration to re-rin
prefix = 'Updated-';
reflect('prefix');
```

Now, each entry in `targetItems` gets updated with prefixed values.

</details>

A “for … of, for … in" loop further has the unique characteristic where each iteration of the loop is bound to the corresponding key in `iteratee`. An update to the value of a key in `iteratee` will be reflected by the specific "already-made" iteration bound to that key - meaning, without the loop itself ever knowing.

<details><summary>Example</summary>

In the loop below...

```js
let sourceItems = [ { name: 'one' }, { name: 'two' }, { name: 'three' }, { name: 'four' }, { name: 'five' } ];
```

```js
function** loop() {
  for ( let entry of sourceItems ) {
    let index = sourceItems.indexOf( entry );
    console.log( `Current iteration index is: ${ index }, and name is: '${ entry.name }'.` );
    targetItems[ index ] = sourceItems[ index ].name;
  }
}
let [ , reflect ] = loop();
```

...an update to key `2` of `sourceItems` will be reflected by the "already-made" iteration at key `2` - without restarting the loop.

```js
// >> Skips the loop;
// >> Gets the "already-made" iteration at key 2 to re-rin
sourceItems[ 2 ] = { name: 'new three' };
reflect( [ 'sourceItems', 2 ] );
```

Now, index `2` of `targetItems` is updated, and the console reports:

```
Current iteration index is: 2, and name is: 'new three'.
```

</details>

If we mutate the `name` property of the above entry in-place, then it gets even more fine-grained: only the dependent `console.log()` expression in "already-made" iteration at key `2` will reflect the update.

<details><summary>Show Reflection</summary>

```js
// >> Skips the loop;
// >> Enters the "already-made" iteration at key 2
// >> Gets the console.log() expression to re-run
sourceItems[ 2 ].name = 'new three';
reflect( [ 'sourceItems', 2 ] );
```

Now, the console reports:

```
Current iteration index is: 2, and name is: 'new three'.
```

</details>

##### Handling Labeled Break And Continue Statements

Fine-grained reflections observe `break` and `continue` statements, even when these redirect control to a parent block using labels.

<details><summary>Example</summary>

```js
let  entries = { one: { name: 'one' }, two: { name: 'two' } };
```

```js
function** loop() {
  parentLoop: for ( let propertyName in entries ) {
    childLoop: for ( let subPropertyName in entries[ propertyName ] ) {
      If ( propertyName === 'two' ) {
        break parentLoop;
      }
      console.log( propertyName, subPropertyName );
    }
  }
}
let [ , reflect ] = loop();
```

So, above, on updating the `entries` object, the nested loops re-run as expected, and the child loop effectively breaks the parent loop at the appropriate point.

```js
reflect('entries');
```

If we mutated the object in-place to make just the child loop rerun...

```js
reflect( [ 'entries', 'two' ] );
```

...the `break` directive in the child loop would be pointing to a parent loop that isn't running, but this would be harmless. The child loop would simply exit as it would if the parent were to actually break at that point.

But if we did the above with a `continue` directive, the child loop would also exit as it would if the parent were to actually receive control back at that point, without control actually moving to a now non-running parent.

</details>

### Functions

Functions are static definitions and nothing about their definition has any "contract" significance!

```js
function sum( a, b ) {}
```

There is really only the "contract" significance at call-time; and call-time arguments are rightly treated as dependencies of the calling expression:

```js
let result = sum( score, 100 );
```

The expression above is bound to the reference `score` and will re-execute each time `score` needs to be reflected.

Contract Functions may contain nested Contract Functions as needed:

```js
function** calculate(score) {

  let factor = 2;
  function** eval( a, b ) {
      return (a + b) * factor;
  }

  let [ result, reflect ] = eval( score, 100 );
  if (someCondition) {
      factor = 4;
      result = reflect('factor');
  }

  return result;
}
let [ result, reflect ] = calculate(10);
```

#### Side Effects

When a function modifies anything outside of its scope, it is said to have side effects.

```js
let callCount = 0;
function sum( a, b ) {
  callCount ++;
  return a + b;
}
```

When it does not, it is said to be a pure function.

```js
function sum( a, b ) {
  return a + b;
}
```

Regardless, Contract Functions are fully able to pick up changes made via a side effect - where statically analyzable.

```js
function** calculate() {

  function sum( a, b ) {
      callCount ++; // Side effect
      return a + b;
  }

  let callCount = 0; // <───────────────┐
  //     |                              |
  let res|ult = sum( score, 100 ); // >─┘
  //     └─>─────────────────────────────────────────┐
  console.log( 'Number of times we\'ve summed:', callCount );

}
calculate();
```

Above, a side effect happens whenever `sum()` is called: `callCount` is updated. Although the `console.log()` expression isn't directly dependent on the `result = sum()` expression, it is directly dependent on the side effect - `callCount`.

So, on getting the `result = sum()` expression to re-execute, to reflect an update to `score`, the side effect happens, and thus, the `console.log()` expression re-executes, to reflect that.

## API

### `ContractFunction`

`ContractFunction` is a one-to-one implementation of the [JavaScript Function constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/Function).

```js
// Statically
let contractFunction = ContractFunction( functionBody );
let contractFunction = ContractFunction( arg1, functionBody );
let contractFunction = ContractFunction( arg1, ... argN, functionBody );

// With the new operator
let contractFunction = new ContractFunction( functionBody );
let contractFunction = new ContractFunction( arg1, functionBody );
let contractFunction = new ContractFunction( arg1, ... argN, functionBody );
```

#### Parameters

##### `arg1`, ... `argN`

Names to be used by the function as formal argument names. Each must be a string that corresponds to a valid JavaScript parameter (any of plain identifier, rest parameter, or destructured parameter, optionally with a default), or a list of such strings separated with commas.

##### `functionBody`

A string that represents the function body.

##### Return Value

A regular `Function` object; but where the `await` keyword was used within `functionBody`, an `async function` object. (See [async mode](#async-mode).)

```js
// Create a regular function - sum
let sum = ContractFunction( 'a', 'b', 'return a + b;' );

// Call the returned sum function and log the result
console.log( sum( 10, 2 ) ); // 12
```

#### The `this` Binding

Functions returned by `ContractFunction` are standard functions that can have their own [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) binding at call time.

```js
// Create a function - colorSwitch - that sets a DOM element's color
let colorSwitch = ContractFunction( 'color', 'this.style.color = color;' );

// Call colorSwitch, with document.body as it's this binding
let element = document.body;
colorSwitch.call( element, 'red' );
```

But, where the this binding is undefined at call time, the this binding of the ContractFunction itself is used. This lets us have a default this binding at creation time.

```js
// Create the same colorSwitch, this time, with a this binding that can be used at call time
let element = document.body;
let colorSwitch = ContractFunction.call( element, 'color', 'this.style.color = color;' );

// Call colorSwitch, without a this binding
colorSwitch( 'red' );
colorSwitch.call( undefined, 'red' );

// Call colorSwitch, with a different this binding
let h1Element = document.getElementById( 'h1' );
colorSwitch.call( h1Element, 'red' );
```

#### Async Mode

Contract Functions can be used as an [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) where the `await` keyword is permitted within the function body. It thus supports the `async` keyword:

```js
async function** calculate() {
  // await expression
}
```

For the `ContractFunction` constructor, this is automatic where the function body has a top-level `await` keyword:

```js
// Create an async function - sum
let sum = ContractFunction( 'a', 'b', 'return a + await b;' );

// Call the returned sum function and log the result
sum(10, 2).then(([ result, reflect ]) => {
    console.log( result ); // 12
});

// Alternatively...
let [ result, reflect ] = await sum(10, 2);
console.log( result ); // 12
```

But it can also be forced into an async function programmatically - using the `options.runtimeParams.async` parameter:

```js
let sum = ContractFunction( source, { runtimeParams: { async: true }, } );
```

### `ContractFunction.inspect()`

The `ContractFunction.inspect()` static method provides a way to access certain compiler analysis of a specific `ContractFunction` object, along with some additional meta information. These become useful for tooling around Contract Functions.

This method accepts the specific `ContractFunction` object along with a keyword of what to inspect, which typically is `properties`:


```js
// External dependency
globalThis.externalVar = 10;

// Initial run
let sum = ContractFunction( `a`, `b`, `return a + b + externalVar;` );
const properties = ContractFunction.inspect(sum, 'properties');
console.log(properties);
```

<details><summary>Console</summary>

| name   | length | sideEffects | dependencies    | toString   |
| ------ | ------ | ----------- | --------------- | ---------- |
| *null* | `2`    | `false`     | [ `externalVar` ] <function> |

</details>

If the given `ContractFunction` object is an [*async*](#async-mode) function, `.inspect()` will return a promise:

```js
const properties = await ContractFunction.inspect(sum, 'properties');
```
