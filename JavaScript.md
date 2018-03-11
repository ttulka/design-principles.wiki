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