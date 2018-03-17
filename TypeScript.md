- TypeScript is both a language and a set of tools to generate JavaScript.
- TypeScript compiler has a parameter that can switch between different versions of the ECMAScript standard.
- Definition files for bringing typing into popular JavaScript libraries.

Benefits:
- Compiling.
- Strong or static typing.
- Encapsulation.
- Private and public member variable decorators.

```typescript
class CountClass {
  private _count: number;
  constructor() {
    this._count = 0;
  }
  countUp() {
    this._count ++;
  }
  get count() {
    return this._count;
  }
}
var countInstance = new CountClass() ;
countInstance.countUp();
countInstance.countUp();
console.log(countInstance.count);   // 2
```
## Typing
```typescript
function doCalculation(
  a : number,
  b : number,
  c : number) {
  return ( a * b ) + c;
}
var result = doCalculation(3,2,1);

var arrayOfNumbers: number [] = [1,2,3];
arrayOfNumbers = [3,4,5,6,7,8,9];
```

### Inferred typing
TypeScript will infer the type of a variable based on its first usage, and then assume the same type for this variable in the rest of your code block.
``` typescript
var inferredString = "this is a string";
var inferredNumber = 1;
inferredString = inferredNumber;   // error TS2011: Build: Cannot convert 'string' to 'number'

var arrayOfNumbers = [1,2,3];
arrayOfNumbers = [3,4,5,6,7,8,9];
arrayOfNumbers = ["1", "2", "3"];  // error TS2322: Type 'string[]' is not assignable to type 'number[]'
```

### Duck typing
If it looks like a duck, and  quacks like a duck, then it probably is a duck.
- Inferred typing for more complex types.
```typescript
var complexType = { name: "myName", id: 1 };
complexType = { id: 2, name: "anotherName" };
complexType = { id: "string" };  // error TS2322: Type '{ id: string; }' is not assignable to type '{ name: string; id: number; }'
```

### Function return types
```typescript
function addNumbers(a: number, b: number) : string {
  return a + b;
}
var addResult = addNumbers(2,3); // error TS2322: Type 'number' is not assignable to type 'string'
```
```typescript
// fixed
function addNumbers(a: number, b: number) : string {
  return (a + b).toString();
}
```

### The `any` type
Specifying that an object has a type of any, in essence, relaxes the compiler's strict type checking.
```typescript
var item1 : any = { id: 1, name: "item 1" };
item1 = 2;   // okay
```

## Enums
```typescript
enum DoorState {
  Open, Closed
}

var doorStatus = DoorState.Open;
console.log(`doorStatus is: ${doorStatus}`);  // doorStatus is: 0

doorStatus = DoorState.Closed;
console.log(`doorStatus is: ${DoorState[doorStatus]}`); // doorStatus is: Closed
```

## References
- Nathan Rozentals: Mastering TypeScript