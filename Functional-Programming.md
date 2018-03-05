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

**Useful Things:** filter, map, reduce and fold (collecting).

**First-class functions** -  The language supports passing functions as arguments to other functions, returning them as the values from other functions, and assigning them to variables or storing them in data structures.
```python
def shout(text):
    return text.upper()
 
print shout('Hello')
 
yell = shout
 
print yell('Hello')
```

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

## Design Patterns in Functional Languages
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

## Actor Programming Model
- All objects are modeled as independent, computational entities that only respond to the messages received. 
- There is no shared state between actors.
- Messages are immutable.
- Messages are passed between actors asynchronously.
- Each actor has a queue attached where the incoming messages are enqueued.
- Messages are picked from the queue and processed by the actor, one at a time.
- An actor can respond to the received message by sending immutable messages to other actors, creating a new set of actors, updating their own state, or designating the computational logic to be used when the next message arrives (behavior change).
- Communication between the sender and receiver is decoupled and asynchronous, allowing them to execute in different threads.

### Actor
- Actor is an independent, concurrent computational entity that responds to messages.
- The smallest unit in the grand scheme of things.
- Can change their state and behavior based on the message passed.

When a mutation is required, a message is sent to the actor, which performs all such changes sequentially, thereby avoiding synchronization problems.
A similar model is to allow multiple actors to modify the same state, but only one at a time. A special “semaphore” message is exchanged that tells the receiver that it is safe to modify the state. When finished, the semaphore is sent to another actor.

An actor has no defined interface. An actor has no expectation about which messages other components can understand.

The connection wire between the sender sending a message and the receiver actor receiving the message is called the **mailbox**.
- Every actor is attached to exactly one mailbox.

Supervisor hierarchies of actors dedicated to lifecycle management of workers and sophisticated error recovery.

### Actor System
- Container that manages the actor behavior, lifecycle, hierarchy, and configuration among other things.

```java
public class AkkaActorExample {
  // server code
  static class MemoryActor extends UntypedActor {
    final Map<String, Date> seen = new HashMap<String, Date>();

    public void onReceive(Object messageObject) {
      String message = messageObject.toString(); // simplifying assumption
      if (message.equals("DUMP")) {
        getContext().replySafe(seen.toString());
      } else {
        Date date = new Date();
        seen.put(message.toString(), date);
        getContext().replySafe("'" + message + "' recorded at " + date);
      }
    }
  } 

  public static void main(String[] args) {
    ActorRef remActor = Actors.actorOf(MemoryActor.class).start();
    for (String arg: args) {
      // client code
      Object response = remActor.sendRequestReply(arg);
      System.out.println("Reply received: " + response);
    }
    Object response = remActor.sendRequestReply("DUMP");
    System.out.println("Dump of remembered strings: " + response);
    System.exit(0);
  }
}
```

## References 
- Neal Ford: Functional Thinking
- Dean Wampler: Functional Programming for Java Developers
- Munish K. Gupta: Akka Essentials
- R. Roestenburg, R. Bakker: Akka in Action
- https://deanwampler.github.io/polyglotprogramming/papers/ReactiveDesignLanguagesAndParadigms.pdf
- https://deanwampler.github.io/polyglotprogramming/papers/HowFPChangesDevPractices.pdf
- https://en.wikipedia.org/wiki/First-class_function