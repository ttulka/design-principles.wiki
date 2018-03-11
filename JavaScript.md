## Basics
- **Automatic semicolon insertion (ASI)** will take effect in the presence of a newline.

### Variables, constants and scopes
- Any variable that you declare is by default defined in global scope.
- As a global variable is visible in all other scopes, a global variable can be modified by any scope.
- No block-level scope; instead, **function-level scope**.
```javascript
var a = 1;
(function() {
  var a = 2;
  console.log( a ); // 2
})();
console.log( a ); // 1
```
- `let` keyword to introduce traditional **block scope** (ES6).
```javascript
var myv = 1;
let myl = "a";
const myc = true;
{
    var myv = 2;
    let myl = "b";
    const myc = false;

    console.log(myv + " " + myl + " " + myc);

    myv = 3;
    myl = "c";
    // myc = true;  /* cannot redefine a constant */

    console.log(myv + " " + myl + " " + myc);
}
console.log(myv + " " + myl + " " + myc);
```
prints:
```
2 b false
3 c false
3 a true
```
#### Special values `null` and `undefined`
Absence of meaningful values is indicated by two special values — `null`, when the non-value is deliberate, and `undefined`, when the value is not assigned to the variable yet.
```
> var xl;  // undefined
> xl;      // undefined
> xl;      // undefined
> null==undefined;  // true
```

### The Strict Mode (ES5)
- Variables must be explicitly declared
- The with statement is not allowed.
- Octal literals are not allowed (eg. `010 === 8 true`)
```
'use strict';
```

### Numbers
```
> var aNumber = 555;  // 32-bit integer
> var aFloat = 555.0; // 64-bit floating point
```
#### Special constants and methods
- `Number.MIN_VALUE` and `Number.MAX_VALUE`
- `Number.parseInt' and `Number.parseFloat'
- `Number.NaN` and `Number.isNaN`
```
> isNaN(NaN);  // true
> NaN==NaN;    // false
> isNaN("elephant"); // true
> NaN+5; // NaN
```
#### Special math constants and functions
- `Math.E`, `Math.PI`, `Math.LOG10E`, `Math.LOG2E`
- `Math.abs`, `Math.pow`, `Math.sqrt`, `Math.min`, `Math.max`, `Math.trunc`, `Math.round`, `Math.ceil`, `Math.floor`
- `Math.random` <0;1)
```
> Math.random(); // 0.24329434322856125
> Math.floor(Math.random() * Math.floor(5));  // 0,1,2,3,4
```

### Strings
- Sequence of Unicode characters (each 16 bit)
- Quotes `'` and double quotes `"` are equivalent.
- Apostrophes (Grave accent) allows multiline-strings.

### Booleans
The following rules govern what becomes false and what turns out to be true:
- `false`, `0` (and `"0"`), the empty string (`""`), `NaN`, `null`, and `undefined `are represented as `false`
- everything else is `true`
```
> var oFalse = new Boolean(false);
> var pFalse = false;
> oFalse;   // [Boolean: false]
> pFalse;   // false

> oFalse == pFalse;   // true
> oFalse === pFalse;  // false

> if (pFalse) "It's true!"  // undefined
> if (oFalse) "It's true (but don't believe it)!"  // It's true (but don't believe it)!
> if (oFalse.valueOf()) "It false!" // undefined

> typeof oFalse;             // object
> oFalse instanceof Boolean; // true
> typeof pFalse;             // boolean
> pFalse instanceof Boolean; // false
```

### Dates
JavaScript store dates as the number of milliseconds since January 1, 1970, 00:00:00.
```
> new Date(); /* today */     // 2018-03-11T14:05:50.094Z
> new Date(2000, 1, 25);      // 2000-02-24T23:00:00.000Z
> new Date(2000, 1, 25, 10, 20, 30, 444); // 2000-02-25T09:20:30.444Z

> Date.now();  // 1520777339877
> Date.now();  // 1520777340140
```
#### Special date methods
- `get/setFullYear`, `get/setMonth`, `get/setDate`, `get/setHours`, `get/setMinutes`, `get/setSeconds` (and sets)
- `get/setTime`

### Functions, Closures, and Modules
- Functions can be assigned to variables
```javascript
var say = console.log;
say("I can also say things");
```
- Self-invoking function expressions
```javascript
// prints `hello!` immediately.
(function() {
  console.log("hello!");
})();
```
- The `this` parameter refers to an object that's implicitly associated with the function invocation, termed as a *function context*.

#### Constructor functions
```javascript
var Person = function (name) {
  this.name = name;
};
Person.prototype.greet = function () {
  return "Hello " + this.name + "!";
};
var albert = new Person('Albert Einstein');
console.log(albert.greet());
```
#### Anonymous functions
```javascript
var santa = {
  say: function() {
    console.log("ho ho ho");
  }
}
santa.say();
```
```javascript
function eventHandler(event){
  event();
}
eventHandler(function(){
  console.log("Event fired");
});
```

## References
- Ved Antani: Mastering JavaScript