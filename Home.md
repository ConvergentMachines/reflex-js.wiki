# Inside a Stateful Program (How It Works!)

> This is documentation for Stateful JS v3.x. (Looking for [v2.x](https://github.com/webqit/reflex-functions/wiki/v2.x)?)

## Reactivity

Imperative programs are a set of instructions that "act" on data - with some declaring or modifying said data (e.g. "let", "set" and "delete" operations) and some simply relying on said data (e.g. "if" constructs and other control structures) Those datapoints are the singular basis for reactivity in Stateful programs! 

Here, the individual instructions stay "sensitive" to their data dependencies with a view to "re-acting" on any given change! Reactivity is simply implicit with every data dependency!

For example:

With each instruction below, an update to a data dependency will trigger a "self re-evaluation", and for the instructions that modify state, said state ends up modified:

```js
// "var1" and "var2" being the data dependencies in this case
// and "var3" being the end state
let var3 = var1 + var2;
```

```js
// "var1" and "var2" being the data dependencies in this case
console.log(var1, var2);
```

```js
// "var1" and "var2" being the data dependencies in this case
// and "var3" getting updated
var3 = new Component(var1, var2);
```

```js
// "var1" and "var2" being the data dependencies in this case
var1.prop = 2;
delete var2.prop;
```

```js
// "var1" and "var2" being the data dependencies in this case
// and "var3" getting updated
var3 = { prop1: var1, [var2]: 0 };
```

### ...with Control Structures

For control structures - conditionals and loops, we get equivalent behaviour with data dependencies at the *top-level* area of the construct, while leaving those "nested" within the *body* area to function at the level of their respective expression or statement. Here, changes to these *top-level* dependencies will trigger a block-level update.

For example:

With each construct below, an update to a data dependency will cause the respective construct to automatically re-evaluate, thus getting the relevant branch of the construct re-run:

```js
// "testExpr" being the data dependency in this case
if (testExpr) {
  // Consequent branch
} else {
  // Alternate branch
}
```

```js
// "testExpr", "case1" and "case2" being the data dependencies in this case
switch(testExpr) {
  case case1:
    // Branch 1
    break;
  case case2:
    // Branch 2
    break;
}
```

<details><summary>More examples</summary>

```js
// "var1" and "var2" being the data dependencies in this case
if (var1 && var2) {
  // Consequent branch
} else {
  // Alternate branch
}
```

```js
// "var1" and "var2" being the data dependencies in this case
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

And in the case of loops, for each instruction below, an update to a data dependency will cause the respective construct to automatically re-evaluate, thus getting the loop re-run:

```js
// "testExpr" being the data dependency in this case
while(testExpr) {
  // Body
}
```

```js
// "testExpr" being the data dependency in this case
do {
  // Body
} while(testExpr);
```

```js
// "testExpr" being the data dependency in this case
for ( /*initExpr*/; testExpr; /*updateExpr*/) {
  // Body
}
```

```js
// "iteratee" being the data dependency in this case
for (let val of iteratee) {
  // Body
}
```

```js
// "iteratee" being the data dependency in this case
for (let key in iteratee) {
  // Body
}
```

<details><summary>More examples</summary>

```js
// "var1" and "var2" being the data dependencies in this case
for (let count = var1; count < var2; count++) {
  // Body
}
```

```js
// "var1" and "var2" being the data dependencies in this case
for (const val of [var1, var2]) {
  // Body
}
```

```js
// "var1" being the data dependency in this case
for (const key in var1) {
  // Body
}
```

</details>

### ...with Nested Control Structures

Here, nested control structures simply follow the same behaviour as every other expression or statement nested within a block: being their own independent unit of reactivity!

For example:

Being itself a statement nested within a block, the child "if" construct below will function independently - but this time, for as long as that containing branch in the overall hierarchy remains active:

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

<details><summary>See equivalent layout</summary>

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

## Sensitivity

Generally, reactivity is based on changes happening on data dependencies, with each given dependency seen as *one* unit of change, regardless of data type or structure! For example, given the following data structure:

```js
let document = { head: {}, body: {} };
```

the reference to `document` below would be seen in terms of *value*, not *structure*, and so, we stay sensitive to the `document` variable itself, not its properties:

```js
console.log(document);
```

while for the reference to `document.body` below, we know to stay sensitive to both the `document` variable itself and the referenced `body` property, but not properties of `body`:

```js
console.log(document.body);
```

But, sometimes, an expression or language construct will need to interact with a given value at the *structural* level, and it thus becomes necessary to be *structure-sensitive*. 

### ...with Destructuring Assignments

Whereas destructuring assignments may appear as though having their right-hand side as value-level dependency, the runtime correctly understands these expressions as syntax sugars for multiple path mappings to local variables, and thus interacts with given value at the granularity of said paths.

Thus, in the declaration below, a change to the path `object.prop2`, for example, will be reflected only by the `prop2` subset of the declarations, and no re-evaluations happen at the statement level:

```js
let { prop1, prop2, prop3: prop3Alias } = object;
```

Thus, generally, destructuring assignments are granularly equivalent to standalone assignments:

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let prop3Alias = object.prop3;
```

### ...with Rest Assignments

Whereas "rest" assignments may appear as regular variable assignments, the runtime correctly understands them as syntax sugars for a *map* of given portion of an object and manages the relationship at the structural level.

*Rest* elements are thus implemented, not as one-time copies of given portion of object, but as live maps of said portion of object, such that below, an update to `object.prop3` is still automatically reflected by the target variable `prop3Alias`:

```js
let { prop1, ...rest } = object;
let prop2 = rest.prop2;
let prop3Alias = rest.prop3;
```

In fact, should `object` eventually get new properties, `rest` would also have same, and we would as well have reactivity in tact with something like:

```js
let prop4 = rest.prop4;
```

So, generally, *rest* elements are as reactively transparent as when working directly with the original object:

```js
let prop1 = object.prop1;
let prop2 = object.prop2;
let prop3Alias = object.prop3;
```

### ...with Iterators

Whereas `for ... of` and `for ... in` loops may appear as though having their *iteratee* as value-level dependency, they are also sensitive to *in-place* mutations (additions and removals) on said *iteratee* and will *statically* reflect those! This lets us have "live" lists and all sorts of possibilities around that!

Below, subsequent additions to `items` are reflected (as a new "round") without restarting the loop:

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

<details><summary>And any deletions from `items` will also automatically be reflected</summary>

Here, the corresponding "round" in the loop is "deactivate", freeing up any relationships that may have been made on that round. Meanwhile any expression in the deactivated round that may be referencing the now undefined variable item (in this case, the `console.log()` expression) would have been triggered with `undefined` before the round dies. This gives us an opportunity to remove associated DOM elements, for example.

<details><summary>Examples</summary>

Here are rudimentary live lists examples wherein every additions and deletions are automatically reflected in the UI.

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

</details>

## Flow Control

Stateful programs support everything JavaScript gives us for plotting program flow; i.e. the various control structures we have: conditionals and loops - with which, respectively, we get the flow of execution to either branch conditionally or loop continuously until a certain condition is met! And with reactivity in the picture, as seen above, we are able to do more: **get the program to _automatically_ take a different execution path as state changes invalidate the conditions for the initial execution path**!

For example, in the "if" construct below, we ordinarily would need to re-invoke `program()` in whole, in order to have a different execution path for when the condition (`condition.value`) is flipped:

```js
const condition = { value: true };
function program() {
  buildTheWorld();
  if (condition.value) {
    console.log('Execution path: "consequent" branch.');
  } else {
    console.log('Execution path: "alternate" branch.');
  }
}
program();
```

```js
setTimeout(() => condition.value = false);
```

But that's potentially tons of manual work and overheads dramatically cut with a little dose of reactivity! And that's Stateful programs automatically managing their own flow for us!

Yet, the story of "state-sensitive" control flow wouldn't be complete without the other flow control mechanisms coming in: *the `return`, `continue`, and `break` statements*!

### ...with the *Return* Statement

The `return` statement is an instruction to terminate execution within a running function and get *control* passed, optionally along with *data*, back to its caller. But while this spells the end of the story for regular functions, this is only another "instruction" for Stateful functions - on which we could also have reactivity! It's logical: *state* may still, for some valid reasons, change within a function post-return; and in that case...

1. State changes may invalidate the initial *return value*:

    ```js
    function program() {
      let returnValue = 0;
      setInterval(() => returnValue++);
      return returnValue;
    }
    ```
    
    ```js
    let returnValue = program();
    ```
  
    and accounting for such changes (i.e. designing for "streaming returns") would ordinarily require a callback-based communication model:
    
    <details><summary>Code</summary>
     
    ```js
    function program(callback) {
      let returnValue = 0;
      setInterval(() => {
        returnValue++;
        callback(returnValue);
      });
    }
    ```
  
    ```js
    program((returnValue) => {
      // Handle
    });
    ```
  
    </details>

2. For "early returns", state changes may invalidate the conditions for the given execution path:
  
    ```js
    const condition = { value: true };
    function program() {
      if (condition.value) {
        return 'Execution path with "early return".';
      }
      ...more code downstream
      return 'Execution path with "normal return".';
    }
    program();
    ```
  
    ```js
    setTimeout(() => condition.value = false);
    ```
    
    and as with control structures generally, we ordinarily would need to re-invoke `program()` in whole, in order to have a different execution path!

Stateful programs would simply **_statically_ reflect those changes** in each case!

1. For "return values", the `return` instruction in Stateful programs is sensitive to changes on its given value and gets any subsequent update reflected on the program's output:
  
    ```js
    function** program() {
      let returnValue = 0;
      setInterval(() => returnValue++);
      return returnValue;
    }
    ```
    
    ```js
    let state = program();
    // Log initial return value
    console.log(state.value);
    // Log subsequent return value
    Observer.observe(state, 'value', e => {
      console.log(e.value);
    });
    ```
  
    and we could go without the `Observer.observe()` part when working with `state.value` (being a "live" property) from within a Stateful program itself:
  
    <details><summary>Code</summary>
  
    ```js
    (function** () {
      let state = program();
      // Log return value always
      console.log(state.value);
    })();
    ```
  
    </details>

2. For "early returns", the idea remains [the normal control flow behaviour](#flow-control) in Stateful programs: **_automatically_ taking a different execution path as state changes invalidate the conditions for the initial execution path**!

    Thus, to whatever extent that the situation calls for "early returns", e.g. [in flattening "if/else" constructs](https://gomakethings.com/the-early-return-pattern-in-javascript/), game on! you get the same behaviour as when you use multiple nested "if/else" constructs!
  
    Here, when the conditions for an "early return" changes, *control* will return to where it left off and proceed as normal with the code downstream of said location:

    ```js
    if (!condition1) {
      return 'Condition 1 not met';
    }
    ...more code downstream
    if (!condition2) {
      return 'Condition 2 not met';
    }
    ...more code downstream
    if (condition3) {
      if (!condition3_1) {
        return 'Condition 3 met, but not 3.1';
      }
      // Now, conditions 1, 2, 3, 3.1 have all been met.
      // We can even now do streaming values
      let returnValue = 0;
      setInterval(() => returnValue++);
      return returnValue;
    }
    // Condition 3 wasn't even met
    doSomething();
    ```

    and the program's overall output - `state.value` - will continue to reflect the corresponding return value at any given point!

### ...with the *Continue* Statement

The `continue` statement is an instruction to bail out of the active "round" of a loop and advance to its next round, or where a *label* is used, to the next round of the parent loop identified by the label:

```js
parent: for (const val of iteratee) {
  child: for (const key in val) {
    if (condition1) {
      continue; // or: continue child
    }
    ...more code downstream
    if (condition2) {
      continue parent;
    }
    ...more code downstream
  }
}
```

This is, in many ways, like "early returns", but scoped to the individual rounds of a loop! So, can we have equivalent behaviour here between "continue" statements and "early returns"? Yes!

Here, when the initial conditions for a given *continue* statement changes, *control* will return to where it left off and proceed as normal with the code downstream of said location!

If the *continue* statement had initially moved control out of child loop entirely to parent loop, thus, abandoning all subsequent rounds of child loop, said resumption will proceed until actual completion of said child loop, thus spanning everything that was initially abandoned!

### ...with the *Break* Statement

The `break` statement is an instruction to terminate the immediate running loop, or where a *label* is used, the parent loop identified by the label:

```js
parent: for (const val of iteratee) {
  child: for (const key in val) {
    if (condition1) {
      break; // or: break child
    }
    ...more code downstream
    if (condition2) {
      break parent;
    }
    ...more code downstream
  }
}
```

This is, in many ways, like "early returns", but scoped to loops! So, again, can we have equivalent behaviour here between "break" statements and "early returns"? Yes!

Here, when the initial conditions for *breaking* a loop changes, *control* will return to where it left off and proceed as normal with the code downstream of said breakpoint, and, afterwards, to the remaining rounds of the loop!

## Update Model

*TODO*

## Experimental Features

*TODO*
