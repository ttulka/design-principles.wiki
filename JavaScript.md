## Basics

### Variables, constants and scopes
```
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
- `false`, `0`, the empty string (`""`), `NaN`, `null`, and `undefined `are represented as `false`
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
```

## References
- Ved Antani: Mastering JavaScript