# The Staeful JS Docs: Inside a Stateful Program

> This is documentation for Stateful JS v3.x. (Looking for [v2.x](https://github.com/webqit/reflex-functions/wiki/v2.x)?)

## Reactivity

References to some existing value (or data, or "state") held in a variable or object property are what links the different parts of a programs together! Changes happening on those references are the singular basis for reactivity across a Stateful program! Generally, with every reference made to something, reactivity is intrinsic!

Here, unlike in a regular program where references are looked up one-off, references stay *sensitive* to changes on the values they point to and trigger a *reflow* of any new value in the immediate logic!

For example:

With each reference made below, an update will trigger a data reflow in the respective statement, getting their own "end state" updated:

<details><summary>Code</summary>

```js
// "var1" and "var2" in this case
let var3 = var1 + var2;
```

```js
// "var1" and "var2" in this case
console.log(var1, var2);
```

```js
// "var1" and "var2" in this case
var3 = new Component(var1, var2);
```

```js
// "var1" and "var2" in this case
var1.prop = 2;
delete var2.prop;
```

```js
// "var1" and "var2" in this case
var3 = { prop1: var1, [var2]: 0 };
```

</details>

For control structures - conditionals and loops, we get equivalent behaviour with references made at the *top-level* area of the construct, while leaving those in the *body* area to function at the level of their respective statement or construct. Here, changes at these *top-level* areas will trigger a block-level update.

For example:

With each reference made below, an update will cause the respective construct to automatically re-evaluate, getting the relevant branch of the construct re-run:

<details><summary>Code</summary>

```js
// "testExpr" in this case
if (testExpr) {
  // Consequent branch
} else {
  // Alternate branch
}
```

```js
// "testExpr", "case1" and "case2" in this case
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

<details><summary>Code</summary>

```js
// "var1" and "var2" in this case
if (var1 && var2) {
  // Consequent branch
} else {
  // Alternate branch
}
```

```js
// "var1" and "var2" in this case
switch(var1) {
  case 100:
    // Branch 1
    break;
  case var2:
    // Branch 2
    break;
}
```

</details>

And here, for each reference made below, an update will cause the respective construct to automatically re-evaluate, getting the loop re-run:

<details><summary>Code</summary>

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
// "testExpr" in this case
for ( /*initExpr*/; testExpr; /*updateExpr*/) {
  // Body
}
```

```js
// "iteratee" in this case
for (let val of iteratee) {
  // Body
}
```

```js
// "iteratee" in this case
for (let key in iteratee) {
  // Body
}
```

</details>

<details><summary>Code</summary>

```js
// "var1" and "var2" in this case
for (let count = var1; count < var2; count++) {
  // Body
}
```

```js
// "var1" and "var2" in this case
for (const val of [var1, var2]) {
  // Body
}
```

```js
// "var1" in this case
for (const key in var1) {
  // Body
}
```

</details>

Now, given the fact that reactivity in the *body* area of a block-level construct happens at the level of the individual statement or construct, the common scenario of a nested "if" construct would actually represent independent units of reactivity!

For example:

Being itself a statement within a block, the child construct below will function independently - although, for as long as that containing branch in the overall hierarchy remains active:

<details><summary>Code</summary>

```js
// Parent construct
if (testExpr1) {
  // Consequent branch
} else {
  // Alternate branch
  // Child construct
  if (testExpr2) {
    // Consequent branch
  } else {
    // Alternate branch
  }
}
```

*An alternative layout would be:*


```js
// Parent construct
if (testExpr1) {
  // Consequent branch
} else if (testExpr2) {
  // Consequent branch
} else {
  // Alternate branch
}
```

</details>

## Granularity

Generally, Stateful programs will reflect changes at the level of the individual expressions or statements. But sometimes, it also becomes necessary to get more granular with certain concepts or language constructs.

### ...with Destructuring Assignments

Whereas destructuring assignments may appear as one expression, the runtime correctly understands them as syntax sugars for multiple assignments and treats them as such.

Now, below, case 1 is granularly equivalent to case 2:

```js
let { prop1, prop2, prop3: prop3Alias } = object;
```

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let prop3Alias = object.prop3;
```

Above, each declaration in case 1 is still able to function independently and reflect their own corresponding property in `object` independently.

#### ...with Rest Operators

Whereas "rest" elements may appear as one variable, the runtime correctly understands them as syntax sugars for working with a portion of an object and treats them as such.

Now, below, case 1 is granularly equivalent to case 2:

```js
let { prop1, ...rest } = object;
let prop2 = rest.prop2;
let prop3Alias = rest.prop3;
```

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let prop3Alias = object.prop3;
```

Above, to retain reactivity in case 1, the `rest` variable is implemented, not as a one-time copy of the implied portion of `object`, but as a live mirror of that portion of `object`, such that an update to `object.prop3` is still automatically flow through to the `prop3Alias` declaration.

In fact, should `object` eventually have `prop4`, `rest` would also have `prop4`, and we could do:

```js
let prop4 = rest.prop4;
```

This remains the idea with *rest* parameters in Stateful Functions:

```js
function** bar(a, b, ...rest) {
  // Body
}
```

#### ...with Iterators

Whereas loops will generally rerun on updates to their top-level parameters, the `for ... of` and `for ... in` loops have an extra level of sensitivity with their *iteratee*: in-place mutations (additions and removals) are reactive and *statically* reflected! This lets us have "live" lists and all sorts of things!

Now, below, subsequent additions to `items` are reflected without restarting the loop:

```js
let items = ['one', 'two', 'three'];
for (let item of items) {
  console.log(item);
}
```

```js
items.push('four');
items.push('five', 'six');
```

And any deletions from `items` will automatically be reflected:

Here, the corresponding "round" in the loop is "deactivate", freeing up any relationships that may have been made on that round. Meanwhile any expression in the deactivated round that may be referencing the now undefined variable item (in this case, the `console.log()` expression) would have been triggered with `undefined` before the round dies. This gives us an opportunity to remove associated DOM elements, for example.

<details><summary>Examples</summary>

Here are rudimentary live lists examples wherein any additions or deletions are automatically reflected in the UI.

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

And for `for ... in` loops, we detect deletions by testing `key in object`!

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

*Or alternatively:*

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
