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
