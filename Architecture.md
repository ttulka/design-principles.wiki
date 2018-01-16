*The only way to go fast, is to go well.* (Robert Martin)

- Design APIs so, that they can stay untouched forever.
- For legacy systems without unit tests first write acceptance tests and then start refactoring with unit tests.

## Clean Architecture
- UI as a plugin.
- A service must get what it needs; example: by image processing must get the image as file or inputstream, not only an id to get the file via a service in a higher layer -> violate clean architecture layers.
- A workaround as a decoupled component, to be removed easily in one step.
- Application mustn't be aware of the logging implementation, should talk only to an abstraction (like `commons-logging`).

### Single Responsibility Principle (SRP)
- A class should have only a single responsibility.
- Only one reason for a change.

- **Common Closure Principle (CCP)**: A component should not have multiple reasons to change.

### Open-Closed Principle (OCP)
- A software artifact should be open for extension but closed for modification.
- If component A should be protected from changes in component B, then component B should depend on component A.

### Liskov Substitution Principle (LSP)
- Objects in a program should be replaceable with instances of their sub-types without altering the correctness of that program.

### Interface Segregation Principle (ISP)
- No client should be forced to depend on methods it does not use.

- **Common Reuse Principe (CRP)**: Don't force users of a component to depend on things they don't need.

### Dependency Inversion Principle (DIP)
- Code (component) should depend only on interfaces or abstract classes.
- The most flexible systems are those in which source code dependencies refer only to abstractions, not to concretions.
- Don't refer to, derive from volatile concrete classes.
- Don't override concrete functions.
- Never mention the name of anything concrete and volatile.

### Reuse/Release Equivalence Principle (REP)
- Classes and modules that are grouped together into a component should be releasable together.

### Stable Abstractions Principle (SAP)
- Stable component should also be abstract so that its stability does not prevent it from being extended.
- Unstable component should be concrete since it its instability allows the concrete code within it to be easily changed.

## Microservices
*Conway's Law*: Organizations which design systems are constrained to produce designs which are copies of the **communication** structures of there organizations.

## Deployment
- Separate deployment from the domain (as Maven modules: `ear`, `war` etc).
- Installer is a kind of deployment, must be stupid.
- Cloud is a kind of deployment, must be decoupled.
- Only the app self should know how it could be installed/updated/removed.
- In build descriptor (`pom.xml`) mustn't be anything build-not-specific (no IDE configs etc.).