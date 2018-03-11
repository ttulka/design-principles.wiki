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
### Numbers
```
var aNumber = 555;  // 32-bit integer
var aFloat = 555.0; // 64-bit floating point
```
#### Special constants and methods
- `Number.MIN_VALUE` and `Number.MAX_VALUE`
- `Number.parseInt' and `Number.parseFloat'
- `Number.NaN` and `Number.isNaN`
```
isNaN(NaN);  // true
NaN==NaN;    // false
isNaN("elephant"); // true
NaN+5; // NaN
```
### Special math constants and functions
- `Math.E`, `Math.PI`, `Math.LOG10E`, `Math.LOG2E`
- `Math.abs`, `Math.pow`, `Math.sqrt`, `Math.min`, `Math.max`, `Math.trunc`, `Math.round`, `Math.ceil`, `Math.floor`
- `Math.random` <0;1)
```
Math.random(); // 0.24329434322856125
Math.floor(Math.random() * Math.floor(5));  // 0,1,2,3,4
```

## References
- Ved Antani: Mastering JavaScript