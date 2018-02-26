*The only way to go fast, is to go well.* (Robert Martin)

- Design APIs so, that they can stay untouched forever.
- Prefer to introduce a new endpoint over changing (and breaking) an existing one.
- Be conservative in what you do, be liberal in what you accept from others. (Postel's Law)
- Use consumer-driven contracts.
- For legacy systems without unit tests first write acceptance tests and then start refactoring with unit tests.
- *Strangler pattern:* capture and intercept calls to the old system and decide to route either to the legacy or new code.
- *Partial boundary* is to do all the work necessart to create independently compilable and deployable components, and then simply keep them together in the same component.
- Passing database rows and tables around the system as object couples the use-cases, business rules and even the UI to the relational structure of the data.
- Performance is an architectural concern.
- There is no such thing as an object relational mapper (ORM). Reason is simple: Object are not data structures. At least, they are not data structures from their users' point of view. The users of an object cannot see the data, sunce it is all private. Those users see only the public methods of that object. So, from the user's point of view, an object is simply a set of operations.
- The devil is the implementation details, and it's really easy to fall at the last hurdle if you don't give that some thought, too.

**Component** is a reasonably large-scale code structure within an application, with a well-defined API, that could potentially be swapped out for another implementation.

**Module** is a unit of deployment.

**Service** is an organization of ownership; can be built, deployed and run independently; autonomous, owns all its data, owns it communication contact.

**Layer** is an organization of code; interface -> logic -> resources.

**Tier** is a runtime organization (e.g. gateway tier, backend tier, storage tier).

## Clean Architecture
![Clean Architecture](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/CleanArchitecture.png)

- A service must get what it needs; example: by image processing must get the image as file or inputstream, not only an id to get the file via a service in a higher layer -> violate clean architecture layers.
- A workaround as a decoupled component, to be removed easily in one step.
- Application must not be aware of the logging implementation, should talk only to an abstraction (like `commons-logging`).
- Software architects are the best programmers, and they continue to take programming tasks.
- Source code dependencies must point only inward, toward higher-level policies. The name of something declared in an outer circle must not be mentioned by the code in an inner circle.
- Definition of the data structure is on the calling side if the boundary. Data passed across a boundary is always in the form most convenient for the inner circle.
- Entity is pure business and *nothing* else.
- Use-cases depend on Entities; Entities do not depend on Use-cases.
- Use-case describes *application-specific* business rules as opposed to the Critical Business Rules within the Entities.
- Use-case does not describe the UI other than to informally specify the data coming in from and coming out through an interface.
- Input/Output is irrelevant. Consider UI as a plugin.
- Web is a delivery mechanism - an I/O device - and the architecture should treat it as such. The fact that the application is delivered over the web is a detail and should not dominate the system structure.
- Application screams about the use-cases of the application.
- Architectures are not (or should not be) about frameworks.
- In the *Main component* the dependencies should be injected by a dependency injection framework. Then, Main should distribute those dependencies normally, without using the framework.
- You can use a framework - just don't couple to it.

![Clean Architecture: Web App](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/clean_architecture_web.jpg)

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

![Cohesion principles: tension diagram](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/CohesionPrinciplesTensionDiagram.jpg)

## Hexagonal Architecture (Ports and Adapters)
- Every piece of functionality the application offers is available through an API.
- The application can be deployed in *headless* mode, so only the API is available, and other programs can make use of its functionality.
- The application communicates over *ports* to external agencies.
- For each external device there is an *adapter* that converts the API definition to the signals needed by that device and vice versa (GUI is an example of an adapter). 
- There will typically be multiple adapters for any one port, for various technologies that may plug into that port.

## Microservices
*Conway's Law*: Organizations which design systems are constrained to produce designs which are copies of the **communication** structures of there organizations.
- Model around business concepts.
- Consider starting monolithic first and break things out when they are stable.
- Adopt a culture of automation.
- Hide internal implementation details.
- Decentralize all the things.
- A microservice for an aggregate (DDD) is a perfect match.
- Small teams working on small codebasis tend to be more productive (two-pizza teams).
- A microservice can be **deployed independently** of the rest of the system.
- Think of microservices as a specific approach for SOA.
- Shared code can create very coupling.
- Shared libraries are okay for common tasks that are not specific to the business domain.
- Don't violate DRY within a microservice, but be relaxed about violating DRY across all services.
- Microservices have all the associated complexities of distributed systems.
- Keep the middleware (as a message queue) dumb, and keep the smarts in the endpoints.
- Shared database is a bad idea: allows external parties to view and bind to internal implementation details, and ties consumers to a specific technology choice - we lose both strong cohesion and loose coupling.
- Event-based collaboration is highly decoupled.
- Asynchronous programming style is more decoupled and scalable, but increases in complexity.
- Try to avoid overusing the API Gateway (anti)pattern. Don't put too much logic in it.
- Implementation of the pattern *backends for frontends* should stay in the services themselves.
- Prefer choreography over orchestration.
- Prefer self-contained deployable microservices as artifacts.

## Deployment
- Separate deployment from the domain (as Maven modules: `ear`, `war` etc).
- Installer is a kind of deployment, must be stupid.
- Cloud is a kind of deployment, must be decoupled.
- Only the app self should know how it could be installed/updated/removed.
- In build descriptor (`pom.xml`) mustn't be anything build-not-specific (no IDE configs etc.).
- Think of a service in Java as a set of abstract classes in one or more JAR files. Think of each new feature or feature extension as another JAR file that contains classes that extend the abstract classes in the first JAR files.
- Think of the tests as the outermost circle in the architecture. Nothing within the system depends on the tests, and the tests always depend inward on the components of the system.

### EJB and tightly coupling to the application "container"
- Because of this coupling to the heavyweight container, isolated unit testing is difficult. It is necessary to mock out the container, which is hard, or waste a lot of time deploying EJBs and tests to a real server. 
- Reuse outside of the EJB architecture is effectively impossible, due to the tight coupling.
- Even object-oriented programming is undermined. One bean cannot inherit from another bean.

## Big Ball of Mud
*Big Ball of Mud* is haphazardly structured, sprawling, sloppy, duct-tape and bailing wire, spaghetti code jungle.

**Complexity:** One reason for a muddled architecture is that software often reflects the inherent complexity of the application domain.
**Change:** may cut directly across the grain of fundamental architectural decisions made in the light of the certainty that these new contingencies could never arise.
**Scale**: Managing a large project is a qualitatively different problem from managing a small one

### Antipatterns (and their solutions)

**Throwaway code (Quick Hack)** - You need an immediate fix for a small problem, or a quick prototype or proof of concept,
- Produce, by any means available, simple, expedient, disposable code that adequately addresses just the problem at-hand.

**Keep it working** - Maintenance needs have accumulated, but an overhaul is unwise, since you might break the system.
- Do what it takes to maintain the software and keep it going. 

**Shearing layers** - Different artifacts change at different rates.
- Factor your system so that artifacts that change at similar rates are together.

**Sweeping it under the rug** - Overgrown, tangled, haphazard spaghetti code is hard to comprehend, repair, or extend, and tends to grow even worse if it is not somehow brought under control.
- If you can’t easily make a mess go away, at least cordon it off. 

## References 
- Robert C. Martin: Clean Architecture
- Robert C. Martin: Clean Code
- http://alistair.cockburn.us/Hexagonal+architecture
- Sam Newman: Building Microservices
- http://www.laputan.org/mud