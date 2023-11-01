# Stateful JS Docs

<!-- BADGES/ -->

<span class="badge-npmversion"><a href="https://npmjs.org/package/@webqit/stateful-js" title="View this project on NPM"><img src="https://img.shields.io/npm/v/@webqit/stateful-js.svg" alt="NPM version" /></a></span> <span class="badge-npmdownloads"><a href="https://npmjs.org/package/@webqit/stateful-js" title="View this project on NPM"><img src="https://img.shields.io/npm/dm/@webqit/stateful-js.svg" alt="NPM downloads" /></a></span>

<!-- /BADGES --> 

> This is documentation for Stateful JS v3.x. (Looking for [v2.x](https://github.com/webqit/reflex-functions/wiki/v2.x)?)

**[Project](https://github.com/webqit/stateful-js) • [Idea](https://github.com/webqit/stateful-js#idea) • [Overview](https://github.com/webqit/stateful-jss#overview) • [Polyfill](https://github.com/webqit/stateful-js#polyfill) • [Discusions](https://github.com/webqit/stateful-js/discussions) • [Issues](https://github.com/webqit/stateful-js/issues)**

## About

Stateful JS is a runtime extension to JavaScript that enables us do [Imperative Reactive Programming](https://en.wikipedia.org/wiki/Reactive_programming#Imperative) (IRP) in the very language! This project pursues a futuristic, more efficient way to build reactive applocations *today*!

See [project README](https://github.com/webqit/stateful-js) for an introduction!

## Life in a Stateful Program

In everything about Stateful programs, there really is one memorable idea to build on: **Stateful programs will statically reflect changes to their dependences in micro details**; in as best a machine could! This means that there really isn't a special skill to master around here! (All of the usual intricacies have just moved to the runtime!) And as for life in the runtime, that's all an *optional* part of the story!

But if you may... this may be very empowering to explore!

### Sensitivity

That Stateful programs can statically reflect changes is all based on the individual expression or language construct **staying sensitive to their own dependencies and reflecting any changes to those**! (Each one, in a sense, contributing their part to keep overall program state up to date!)

#### ...with Arbitrary Expressions and Statements

With any expression or statement, but with the exception of `const` declarations, any variables or object properties referenced from any part of the expression or statement are a *dependency* to the expression or statement, and these stay sensitive to those dependencies.

Now, all four examples below carry this one idea - of having a reference to variables `var1` and `var2` and automatically evaluating again to reflect any changes to those:

```js
// A local declaration
let var3 = var1 + var2;
```

```js
// A call expression
console.log(var1, var2);
```

```js
// An object instantiation
var3 = new Component(var1, var2);
```

```js
// The base path in a mutation
var1.prop = 2;
delete var2.prop;
```

```js
// Etc.
var3 = { prop1: var1, [var2]: 0 };
```

#### ...with Control Structures

With control structures: conditionals and loops, reflection is anchored on the "control" part of the construct (which controls how the body of the construct is executed).

<details><summary>For conditionals, that's the part where you have the "test" expression.</summary>

```js
// "testExpr" in this case
if (testExpr) {
  // Body
}
```

```js
// All of "testExpr", "case1", "case2" in this case
switch(testExpr) {
  case case1:
    // Branch 1
    break;
  case case2:
    // Branch 2
    break;
}
```

</details>

<details><summary>For loops, that's the part where you have the parameters of the loop.</summary>

```js
// "testExpr" in this case
while(testExpr) {
  // Body
}
```

```js
// "testExpr" in this case
do {
  // Body
} while(testExpr);
```

```js
// All of "initExpr", "testExpr", "updateExpr" in this case
for (initExpr; testExpr; updateExpr) {
  // Body
}
```

```js
// "iteratee" in this case
for (x of iteratee) {
  // Body
}
```

```js
// "iteratee" in this case
for (x in iteratee) {
  // Body
}
```

</details>


Here, any variables or object properties referenced from these "control" part of the constructs are a *dependency* to the construct, and these stay sensitive to those dependencies.

Now, all four examples below carry this one idea - of having a reference to variables `var1` and `var2` (or, in the last case, just `var1`) and automatically evaluating again to reflect any changes to those:

```js
if (var1 && var2) {
  // Consequent branch
} else {
  // Alternate branch
}
```

```js
switch(var1) {
  case 100:
    // Branch 1
    break;
  case var2:
    // Branch 2
    break;
}
```

```js
for (const val of [var1, var2]) {
  // Body
}
```

```js
for (const key in var1) {
  // Body
}
```

On each of the said reevaluations above, the body of the given construct is executed as a whole.

But as for other changes that may need to be reflected in the body area afterwards, those will happen *statically* at the level of the individual expressions. (Control structures just only respond to changes happening to the "control" parameters themselves!)

Following the same principle, control structures nested within other control structures (as with a nested `if` construct) will work independently to reflect their own changes at whatever level they are in the heirarchy.

```js
if (var1) {
  // Consequent branch
} else {
  // Alternate branch
  if (var2) {
    // Consequent branch
  }
}
```

<details><summary>See equivalent layout</summary>

```js
if (var1) {
  // Consequent branch
} else if (var2) {
  // Consequent branch
}
```

</details>

### Granularity

Generally, Stateful programs will reflect changes at the level of their individual expressions or statements. But sometimes, certain concepts or language constructs will need to be treated in even more granular details.

#### ...with Destructuring Assignments

Whereas destructuring assignments may appear as one expression, the runtime correctly understands them as syntax sugar for multiple expressions and treats them as such.

Here, granularity stays the same as the first in the case below:

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let alias = object.prop3;
```

```js
let { prop1, prop2, prop3: alias } = object;
```

This means that each declaration will independently reflect changes to their own property in `object`.

#### ...with Rest Elements

Whereas "rest" elements may appear as one variable, the runtime correctly understands them as syntax sugar for multiple references and treats them as such.

Here, granularity stays the same as the first in the code below:

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let alias = object.prop3;
```

```js
let { prop1, ...rest } = object;
let prop2 = rest.prop2;
let alias = rest.prop3;
```

Above, the `rest` variable isn't just a one-time copy of the implied portion of `object`, but a live mirror of that portion of `object`, such that an update to `object.prop3` is still automatically reflected at the `alias` declaration.

In fact, where `object` will later have `prop4`, `rest` will also have `prop4`, and you could do:

```js
let prop4 = rest.prop4;
```

This remains the idea with *rest* parameters in Stateful Functions:

```js
function** bar(a, b, ...rest) {
  // Body
}
```

#### ...with Iterations

Whereas loops are generally sensitive to their "control" parameters, the `for ... of` and `for ... in` loops further have the ability to observe the given *iteratee* for any additions or removals:

```js
let items = ['one', 'two', 'three'];
for (let item of items) {
  console.log(item);
}
```

Here, any additions to `items` will automatically produce a corresponding "round" in the loop:

```js
items.push('four');
items.push('five', 'six');
```

and any deletions from `items` will automatically "deactivate" the corresponding "round" in the loop, freeing up any relationships that may have been made on that round.

But any expression in the deactivated round that may have referenced the item (in this case, the `console.log()` expression) would have received `undefined` as an update before the round dies.

This lets us have "live" lists and all sorts of possibilities around that!

<details><summary>Examples</summary>

Here are rudimentry live lists examples wherein any additions or deletions are automatically reflected in the UI.

For `for ... of` loops, we detect deletions by testing `item === undefined`!

```js
let items = ['one', 'two', 'three'];
for (let item of items) {
  let liElement = document.createElement('li');
  if (item === undefined) {
    liElement.remove();
    continue;
  }
  liElement.innerHTML = item;
  ulElement.append(liElement);
}
```

```js
// Mutate items
items.push('four', 'five');
items.pop();
```

<details><summary>In practice...</summary>

...since the Observer API isn't yet native, the above mutations would need to happen via the Observer API:

```js
Observer.proxy(items).push('four', 'five');
Observer.proxy(items).pop();
```

</details>

Now, for `for ... in` loops, we detect deletions by testing `key in object`!

```js
let object = {one: 'one', two: 'two', three: 'three'};
for (let key in object) {
  let liElement = document.createElement('li');
  if (!(key in object)) {
    liElement.remove();
    continue;
  }
  liElement.innerHTML = key;
  ulElement.append(liElement);
}
```

```js
object.four = 'four';
object.five = 'five';
delete object.five;
```

<details><summary>In practice...</summary>

...since the Observer API isn't yet native, the above mutations would need to happen via the Observer API:

```js
Observer.set(object, 'four', 'four');
Observer.set(object, 'five', 'five');
Observer.deleteProperty(object, 'five');
```

...and alternatively:

```js
const $object = Observer.proxy(object);
$object.four = 'four';
$object.five = 'five';
delete $object.five;
```

</details>

</details>

### Flow Control

*TODO*

### Update Model

*TODO*

## Experimental Features

*TODO*

## Relationship with Other Concepts

*TODO*