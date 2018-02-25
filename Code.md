*1. Make it work, 2. Make it right, 3. Make it fast, 4. Make it cheap.* (Kent Beck)

- Before a solution can be found, the source of the problem has to be identified.
- Always understand one level below your normal abstraction layer.
- Evolve your program toward the problem, not the other way around.
- **You Ain’t ’Gonna Need It** (YAGNI) - any behavior we add defensively is potentially wasted effort.

## Clean Code
- To write clean code, you must first write dirty code and then clean it (*LeBlanc’s law*: later equals never).
- Most managers want the truth, even when they don’t act like it. Most managers want good code, even when they are obsessing about the schedule. So too it is unprofessional for programmers to bend to the will of managers who don’t understand the risks of making messes.
- You will not make the deadline by making the mess. Indeed, the mess will slow you down instantly, and will force you to miss the deadline. The only way to make the deadline—the only way to go fast—is to keep the code as clean as possible at all times.
- Code, without tests, is not clean.
- Don't use the same code (a method) if it doesn't belong to the same use case (it's better to violate DRY here).

### Naming
- The name of a variable, function, or class, should tell you why it exists, what it does, and how it is used.
- Say what you mean. Mean what you say.
- Single-letter names can ONLY be used as local variables inside short methods. The length of a name should correspond to the size of its scope.
- It is a bad idea to prefix every class.
- When constructors are overloaded, use static factory methods with names that describe the arguments.

### Functions
- Functions should do one thing. Do it well and do it only.
- Functions should be small.
- Statements within the function must be all at the same level of abstraction.
- **Stepdown Rule** - descending one level of abstraction at a time as the list of functions reads itself down.
- Three arguments (triadic) should be avoided where possible. More than three (polyadic) requires very special justification—and then shouldn’t be used anyway.
- Flag arguments are ugly (it does one thing if the flag is true and another if the flag is false).
- When a function seems to need more than two or three arguments, it is likely that some of those arguments ought to be wrapped into a class of their own.
- A method should take as a parameter exactly the same format (datatype) as it uses.
- **Command Query Separation** - functions should either do something or answer something, but not both.
- Returning error codes from command functions is a subtle violation of command query separation - it is better to extract the bodies of the `try` and `catch` blocks out into functions of their own. Functions should do one thing. Error handing is one thing.
- Keeping functions small, then the occasional multiple `return`, `break`, or `continue` statement does no harm and can sometimes even be more expressive than the *single-entry, single-exit rule*.

### Objects, Classes and Data Structures
- Procedural code makes it hard to add new data structures because all the functions must change. OO code makes it hard to add new functions because all the classes must change.
- **Single Responsibility Principle (SRP)** - class or module should have one, and only one, reason to change.
- **Open-Closed Principle (OCP)** - class should be open for extension but closed for modification.
- Incorporate new features by extending the system, not by making modifications to existing code.

#### The Law of Demeter
A module should not know about the innards of the objects it manipulates.

*A method f of a class C should only call the methods of these:*
- *C*
- *An object created by f*
- *An object passed as an argument to f*
- *An object held in an instance variable of*

The method should not invoke methods on objects that are returned by any of the allowed functions. In other words, talk to friends, not to strangers.

- Data structures with no behavior, then they naturally expose their internal structure, and so *Demeter* does not apply (eg. `String outputDir = ctxt.options.scratchDir.absolutePath;`).

#### Boundaries and Cooperation
- *Events* (sender doesn't expect anything particular to happen) vs *Commands* (sender expects something particular to happen) - naming semantic is different here and it's important to be consistent in the system.
- **Tell, Don't Ask** - as the caller, you should not be making decisions based on the state of the called object that result in you then changing the state of the object. The logic you are implementing is probably the called object’s responsibility, not yours. For you to make decisions outside the object violates its encapsulation.

### Error Handling
- Use `RuntimeException` only. 
- Checked exceptions violate the *Open/Closed Principle* (encapsulation is broken because all functions in the path of a throw must know about details of that low-level exception).
- Create domain-specific exceptions to give a hint to a user of the service.
- Wrap third-party APIs.

### Concurrency
- Design of a concurrent algorithm can be remarkably different from the design of a single-threaded system. The decoupling of *what* from *when* usually has a huge effect on the structure of the system.
- Keep your concurrency-related code separate from other code.

### Comments
- Don’t comment bad code - rewrite it.
- It is just plain silly to have a rule that says that every function must have a javadoc, or every variable must have a comment.

## Functional Programming
*OO makes code understandable by encapsulating mutable state. FP makes code understandable by minimizing mutable state.* (Michael Feathers)

**Pure function** is one that has no side effects: it references no other mutable class fields, doesn’t set any values other than the return value, and relies only on the parameters for input.

Imperative programming often forces you to complect your tasks so that you can fit them all within a single loop, for efficiency. Functional programming via higher-order functions such as map() and filter() allows you to elevate your level of abstraction, seeing problems with better clarity.

- FP constructs make it easier to reuse code at a more atomic level.
- FP prefers a few key data structures (such as `list`, `set`, and `map`) with highly optimized operations on those data structures.
- FP describes programs as expressions and transformations, modeling mathematical formulas, and tries to avoid mutable state.
- FP tends to deal with *values*, preferring to react to return values that indicate an error rather than interrupt program flow (throwing an exception is a side effect that causes unusual /exceptional/ program flow).
```java
public static Either<Exception, Integer> parseInteger(String s) {
  if (s.matches("[0-9]+"))
    return Either.right(Integer.parseInt(s));
  else 
    return Either.left(new Exception("Invalid number format."));
}
```
```java
public static Either<Exception, Integer> divide(int x, int y) {
  try {
    return Either.right(x / y);
  } catch (Exception e) {
    return Either.left(e); }
}
```

Web programming is a terrific fit for functional programming: one can view the entire Web as a series of transformations from request to response.

*It is better to have 100 functions operate on one data structure than 10 functions on 10 data structures.* (Alan Perlis)
- Prefer a few data structures and many operations.

A common source of confusion in Java is the presence of `null`: is it a legitimate return value or does it represent the absence of a value? In many functional languages (Scala included), that ambiguity is avoided by the `Option` class, which contains either None, indicating no return, or Some, containing the returned values.
```java
public static Option<Double> divide(double x, double y) {
  if (y == 0)
    return Option.none();
  return Option.some(x / y);
}
```

One of the advantages of switching from an imperative to a functional style lies in the runtime’s ability to make efficiency decisions for you.

Instead of thinking of a list as indexed slots, think of it as a combination of the first element in the list (the *head*) plus the remainder of the list (the *tail*).
- Recursion allows you to cede state management to the runtime.
```groovy
def filterR(list, pred) {
  if (list.size() == 0) return list
  if (pred(list.head()))
    [] + list.head() + filterR(list.tail(), pred)
  else
    filterR(list.tail(), pred)
}
```

- Focus on results over steps.
- Filter/fold rather than iterate.

**Useful Things:** filter, map, reduce and fold (collecting), 

**Closures** allow us to model behavior by encapsulating both code and context into a single construct.
- Capture the context, not the state.

**Currying** describes the conversion of a multiargument function into a chain of single-argument functions. It describes the transformation process, not the invocation of the converted function. The caller can decide how many arguments to apply, thereby creating a derived function with that smaller number of arguments.
- Example: the fully curried version of the `process(x, y, z)` function is `process(x)(y)(z)`
```groovy
def product = { x, y -> x * y }
def quadrate = product.curry(4)
println "4x5: ${quadrate.call(5)}"
```

**Partial application** describes the conversion of a multiargument function into one that accepts fewer arguments. It partially applies some arguments to a function, returning a function with a signature that consists of the remaining arguments.
- Example: using partial application for a single argument on `process(x, y, z)` yields a function that accept two arguments: `process(y, z)`
```groovy
def adder = { x, y -> x + y}
def incrementer = adder.curry(1)
println "increment 7: ${incrementer(7)}" // 8
```

**Memoization** is a feature built into a programming language that enables automatic caching of recurring function-return values.

**Lazy evaluation** - deferral of expression evaluation for as long as possible.

### Design Patterns in Functional Languages
**Template Method**
```groovy
def process() {
  checkCredit?.call()
  checkInventory?.call()
  ship?.call()
}
```
**Strategy**
```java
MyInterface impl = new MyInterface() {
  public void process() { ... }
};
```
**Factory and Currying**
- Use currying to construct specific functions from general ones.
```groovy
def adder = { x, y -> x + y}
def incrementer = adder.curry(1)
```

## References 
- Robert C. Martin: Clean Code
- Neal Ford: Functional Thinking
- https://pragprog.com/articles/tell-dont-ask
- Jez Humble: Continuous Delivery