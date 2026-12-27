# JavaScript Notes + AI Tasks

33 topics with short explanations, examples and an AI task for each =>

**How to do an AI task:** try it yourself first, verify what AI says by running code, and never paste passwords or keys into an AI tool.

## Contents
- [1. Introduction & History](#1-introduction--history)
- [2. Characteristics of JavaScript](#2-characteristics-of-javascript)
- [3. Java vs JavaScript](#3-java-vs-javascript)
- [4. Writing & Executing JS](#4-writing--executing-js)
- [5. Tokens](#5-tokens)
- [6. Variables: var, let, const](#6-variables-var-let-const)
- [7. Scopes](#7-scopes)
- [8. Hoisting & TDZ](#8-hoisting--tdz)
- [9. Data Types](#9-data-types)
- [10. Operators & Comparisons](#10-operators--comparisons)
- [11. Conditional Statements](#11-conditional-statements)
- [12. Loops](#12-loops)
- [13. Functions](#13-functions)
- [14. IIFE](#14-iife)
- [15. Higher Order Functions & Callbacks](#15-higher-order-functions--callbacks)
- [16. Closures](#16-closures)
- [17. Execution Context & Call Stack](#17-execution-context--call-stack)
- [18. Strings & String Methods](#18-strings--string-methods)
- [19. Arrays](#19-arrays)
- [20. Objects](#20-objects)
- [21. call(), apply(), bind()](#21-call-apply-bind)
- [22. Math Object](#22-math-object)
- [23. Date Object](#23-date-object)
- [24. BOM (Browser Object Model)](#24-bom-browser-object-model)
- [25. DOM: Selectors & Manipulation](#25-dom-selectors--manipulation)
- [26. Events](#26-events)
- [27. Event Propagation & Delegation](#27-event-propagation--delegation)
- [28. Promises](#28-promises)
- [29. async / await](#29-async--await)
- [30. fetch()](#30-fetch)
- [31. Event Loop: Microtask vs Macrotask](#31-event-loop-microtask-vs-macrotask)
- [32. Destructuring, Spread & Rest](#32-destructuring-spread--rest)
- [33. Shallow Copy vs Deep Copy](#33-shallow-copy-vs-deep-copy)

---

## 1. Introduction & History
JavaScript is a high-level language that makes web pages interactive. It runs in browsers and, with Node.js, outside them.

- **1995:** Brendan Eich created it at Netscape in about 10 days. Names: Mocha → LiveScript → JavaScript.
- **1997:** Standardised as **ECMAScript**.
- **2015:** **ES6** added `let`, `const`, arrow functions, classes and promises. New versions now arrive yearly.

> **AI task:** Ask AI for a JavaScript timeline. Verify three dates from a trusted source and note any mistake.

## 2. Characteristics of JavaScript
- **Single-threaded:** one call stack, one operation at a time.
- **Dynamically typed:** the type is decided at runtime.
- **Weakly typed:** types are converted automatically (**coercion**).
- **Interpreted / JIT-compiled:** the engine compiles while running.
- **Synchronous by default:** async work uses browser APIs and the event loop.
- **Prototype-based:** supports object-oriented code, with `class` syntax since ES6.

```js
"122" + 2; // "1222"
"122" - 2; // 120
```
> **AI task:** Ask AI to explain each characteristic with a real-life example. Write one code snippet yourself to prove any three.

## 3. Java vs JavaScript
They are unrelated languages.

| Java | JavaScript |
|---|---|
| Statically typed | Dynamically typed |
| Runs on the JVM | Runs in a browser or Node.js |
| Compiled to bytecode | JIT-compiled by the engine |
| Built-in multithreading | Single main thread |

> **AI task:** Ask AI to write the same small program in both. List three differences you can see in the code.

## 4. Writing & Executing JS
```html
<script>console.log("Internal");</script>
<script src="app.js" defer></script>
```
Run it in the browser console or with `node app.js`.

- `defer`: downloads in the background and runs in order after HTML is parsed.
- `async`: runs as soon as it downloads; order is not guaranteed.
- A plain script in `<head>` blocks page parsing.

> **AI task:** Ask AI for an example where a script fails because the DOM is not ready. Run it, then fix it.

## 5. Tokens
Tokens are the smallest meaningful units of code: **keywords, identifiers, literals, operators and punctuators**.

Identifiers cannot start with a digit, contain spaces or be reserved words. `$` and `_` are allowed. JavaScript is case-sensitive.

> **AI task:** Write five lines of code, label each token, then ask AI to check your labels.

## 6. Variables: var, let, const

| | var | let | const |
|---|---|---|---|
| Scope | Function / global | Block | Block |
| Redeclare | Yes | No | No |
| Reassign | Yes | Yes | No |
| Must initialise | No | No | Yes |

`const` locks the name, not the contents.
```js
const arr = [1, 2];
arr.push(3);   // allowed
// arr = [];   // TypeError
```
> **AI task:** Ask AI for five lines that may or may not throw. Predict each before running.

## 7. Scopes
- **Global:** accessible everywhere.
- **Script:** top-level `let` and `const`.
- **Function:** visible only inside the function.
- **Block:** `let` and `const` inside `{ }`.

```js
{ var a = 1; let b = 2; }
console.log(a); // 1
console.log(b); // ReferenceError
```
> **AI task:** Ask AI for three nested-scope puzzles. Draw the scopes and predict the output.

## 8. Hoisting & TDZ
Declarations are registered before code runs. `var` starts as `undefined`. `let` and `const` stay unusable until their line: this gap is the **Temporal Dead Zone**.

```js
console.log(a); // undefined
var a = 10;
console.log(b); // ReferenceError
let b = 20;
```
Function declarations are hoisted fully.

> **AI task:** Ask AI to trace hoisting in your own code in two phases: creation and execution. Check it by running.

## 9. Data Types
**Primitives:** number, string, boolean, undefined, null, bigint, symbol. **Reference:** object (including arrays and functions).

- `undefined`: not assigned yet. `null`: deliberately empty.
- `typeof null` is `"object"` (a long-standing bug).
- `NaN !== NaN`; check with `Number.isNaN()`.
- `10 + null` is `10`; `10 + undefined` is `NaN`.

> **AI task:** Ask AI for ten `typeof` questions. Answer first, then verify in the console.

## 10. Operators & Comparisons
- `==` converts types before comparing; `===` does not. Prefer `===`.
- `**` is power; `condition ? a : b` is the ternary operator.

```js
5 == "5";   // true
5 === "5";  // false
2 ** 3;     // 8
```
> **AI task:** Ask AI for surprising coercion examples. Explain why each result happens.

## 11. Conditional Statements
Use `if / else if / else` for ranges and `switch` for fixed values. Without `break`, a `switch` falls through.

```js
if (marks >= 90) grade = "A";
else if (marks >= 75) grade = "B";
else grade = "C";
```
> **AI task:** Build a grade calculator, then ask AI for boundary inputs that could break it.

## 12. Loops
- `for`: number of repeats is known.
- `while`: repeats while a condition is true.
- `do...while`: runs at least once.

```js
for (let i = 1; i <= 5; i++) console.log(i);
```
> **AI task:** Solve a star pattern yourself. Ask AI for another solution and compare.

## 13. Functions
A reusable block of code. **Parameters** are in the definition; **arguments** are passed in the call. Without `return`, the result is `undefined`.

```js
function add(a, b = 10) { return a + b; }  // declaration
const sub = function (a, b) { return a - b; }; // expression
const mul = (a, b) => a * b;               // arrow
add(5); // 15
```
> **AI task:** Ask AI to review one of your functions for naming and repetition. Accept or reject each point with a reason.

## 14. IIFE
A function that runs immediately, keeping its variables out of global scope.
```js
(function () { console.log("Runs now"); })();
```
> **AI task:** Ask AI where IIFEs are still useful when modules exist. Test one example.

## 15. Higher Order Functions & Callbacks
A **higher order function** takes or returns a function. A **callback** is the function passed in.
```js
function greet(name, done) { console.log("Hi " + name); done(); }
greet("Sam", () => console.log("Done"));
```
> **AI task:** Write your own `myForEach` or `myMap`. Ask AI to test it with edge cases.

## 16. Closures
An inner function keeps access to outer variables even after the outer function returns.
```js
function counter() {
  let count = 0;
  return () => ++count;
}
const next = counter();
next(); // 1
next(); // 2
```
> **AI task:** Explain closures to AI in your own words and ask it to find gaps. Then build a private bank balance.

## 17. Execution Context & Call Stack
JavaScript creates a **global context** first and a new **function context** for each call. Each has a creation phase (memory) and an execution phase. The **call stack** is last in, first out.
```js
function a() { b(); }
function b() { console.log("b"); }
a(); // global → a → b
```
> **AI task:** Draw the stack for three nested calls. Ask AI to trace it and compare.

## 18. Strings & String Methods
Strings are immutable: methods return new values.

Common methods: `indexOf`, `lastIndexOf`, `includes`, `startsWith`, `endsWith`, `charAt`, `slice`, `split`, `repeat`, `toUpperCase`, `trim`.
```js
"I am indian".split(" ").reverse().join(" "); // "indian am I"
```
> **AI task:** Write a palindrome checker. Ask AI for inputs that break it (spaces, capitals, punctuation).

## 19. Arrays
Ordered, resizable collections starting at index 0.

- **Change the array:** `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`.
- **Return something new:** `slice`, `concat`, `join`, `flat`.
- **Callbacks:** `forEach` (no result), `map` (transform), `filter` (select), `find` (first match), `some`, `every`, `reduce` (one value).

```js
const n = [100, 10, 3];
n.sort((a, b) => a - b);        // [3, 10, 100]
n.map(x => x * 2);              // [6, 20, 200]
n.reduce((sum, x) => sum + x, 0); // 113
```
Without a compare function, `sort` compares as strings.

> **AI task:** Solve a marks manager with loops. Ask AI to rewrite it with array methods and explain every line.

## 20. Objects
Collections of key-value pairs. Create them with a literal, `new Object()`, a constructor function or a `class`.
```js
const user = { name: "Rahul", age: 25 };
user.city = "Indore";
delete user.age;
Object.keys(user);    // ["name", "city"]
```
- `Object.seal`: no add or delete; updates allowed.
- `Object.freeze`: no changes (top level only).
- `this` depends on how a function is called. In `obj.fn()`, it is `obj`. A plain call gives `window`, or `undefined` in strict mode. Arrow functions take `this` from the surrounding code.

> **AI task:** Ask AI for five `this` output questions. Predict, run and explain.

## 21. call(), apply(), bind()
They set `this` explicitly.
```js
function intro(city) { console.log(this.name + " from " + city); }
const p = { name: "Anita" };
intro.call(p, "Delhi");           // runs now
intro.apply(p, ["Delhi"]);        // runs now, args as array
const later = intro.bind(p, "Delhi");
later();                          // runs when called
```
> **AI task:** Ask AI for a method-borrowing exercise and solve it without seeing the answer.

## 22. Math Object
`abs`, `round`, `floor`, `ceil`, `sqrt`, `pow`, `min`, `max`, `random` (0 up to, not including, 1).
```js
Math.max(...[1, 9, 4]);                  // 9
Math.floor(Math.random() * 9000) + 1000; // 4-digit number
```
`Math.random()` is not secure enough for real OTPs; use `crypto.getRandomValues()`.

> **AI task:** Build a dice roller. Ask AI to check whether your range can go out of bounds.

## 23. Date Object
Dates are stored as milliseconds since 1 January 1970. Months start at 0; `getDay()` returns 0 for Sunday.
```js
const d = new Date(2026, 10, 21); // 21 November 2026
d.getFullYear(); d.getMonth(); d.getDate();
d.setDate(1);
Date.now();
```
> **AI task:** Build an age calculator. Ask AI for dates that may give wrong results.

## 24. BOM (Browser Object Model)
The BOM controls the browser around the page through `window`: `location`, `history`, `screen`, `innerWidth`.

- Dialogs: `alert`, `prompt` (returns a string or `null`), `confirm` (true or false).
- Timers: `setTimeout` runs once; `setInterval` repeats. Stop with `clearTimeout` / `clearInterval`.

```js
const id = setInterval(() => console.log("tick"), 1000);
clearInterval(id);
```
> **AI task:** Build a countdown timer. Ask AI what happens if Start is clicked twice, then fix it.

## 25. DOM: Selectors & Manipulation
The DOM is the page as a tree of objects.

- Select: `getElementById`, `querySelector`, `querySelectorAll` (NodeList), `getElementsByClassName` (live HTMLCollection).
- Read: `textContent` (all text), `innerText` (visible text), `innerHTML` (markup).
- Change: `createElement`, `append`, `setAttribute`, `classList`, `style`, `remove`.

```js
const li = document.createElement("li");
li.textContent = "Task";
document.querySelector("ul").append(li);
```
Never put user input into `innerHTML`; it can run injected code.

> **AI task:** Ask AI for a small HTML page and then render a list into it yourself. Ask AI to review your code.

## 26. Events
Actions from the user or browser. Use `addEventListener`, which allows several listeners.

Common events: `click`, `dblclick`, `keydown`, `keyup`, `input`, `change`, `submit`, `load`, `resize`.
```js
form.addEventListener("submit", e => {
  e.preventDefault(); // no page reload
  console.log(e.target);
});
```
> **AI task:** Build a signup form. Ask AI to try invalid inputs and add validation for each.

## 27. Event Propagation & Delegation
An event goes through **capturing** (down), **target**, then **bubbling** (up). Listeners use bubbling by default. `e.stopPropagation()` stops further travel.

**Delegation:** one listener on the parent handles all children, including new ones.
```js
ul.addEventListener("click", e => {
  const item = e.target.closest("li");
  if (item) item.classList.toggle("done");
});
```
> **AI task:** Ask AI to quiz you on the log order for nested elements. Verify in the browser.

## 28. Promises
An object for a future result: **pending → fulfilled or rejected**.
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("Done"), 500);
});
p.then(console.log).catch(console.error);
```
- `all`: all must succeed. `allSettled`: every result. `race`: first to settle. `any`: first success.

> **AI task:** Simulate three food orders. Ask AI to predict each method's result, then verify.

## 29. async / await
Added in **ES2017**. An `async` function returns a promise; `await` pauses that function without blocking the page.
```js
async function load() {
  try {
    const res = await fetch("https://dummyjson.com/users");
    console.log(await res.json());
  } catch (err) {
    console.error(err);
  }
}
```
> **AI task:** Convert a `.then()` chain yourself. Ask AI to compare error handling in both.

## 30. fetch()
A browser API (not part of ES6) for network requests. It returns a promise. It does **not** reject on 404 or 500, so check `res.ok`.
```js
const res = await fetch(url, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Sam" })
});
if (!res.ok) throw new Error(res.status);
```
> **AI task:** Show users from a public API. Ask AI to list failure cases and handle three.

## 31. Event Loop: Microtask vs Macrotask
Order: synchronous code, then **all microtasks** (promises), then **one macrotask** (timers), and repeat.
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4); // 1 4 3 2
```
> **AI task:** Ask AI for ten output-order questions. Record your score and revise the wrong ones.

## 32. Destructuring, Spread & Rest
```js
const [a, , c] = [1, 2, 3];                  // array: by position
const { name, addr: { city } } = user;       // object: by key
const merged = { ...obj1, ...obj2 };         // spread: expand
const [first, ...others] = [10, 20, 30];     // rest: collect
```
> **AI task:** Give AI old-style code, refactor it yourself first, then compare with its version.

## 33. Shallow Copy vs Deep Copy
A **shallow copy** shares nested objects. A **deep copy** copies every level.
```js
const a = { city: { name: "Indore" } };
const shallow = { ...a };          // shallow.city === a.city
const deep = structuredClone(a);   // fully separate
```
`structuredClone` cannot copy functions. `JSON.parse(JSON.stringify(x))` drops functions and `undefined`, and turns dates into strings.

> **AI task:** Ask AI for a case where spread causes a bug. Reproduce it, then fix it.
