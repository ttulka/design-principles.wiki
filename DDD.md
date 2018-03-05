*Design is how it works.* (Steve Jobs)

The real value of DDD: **collaboration, communication, and context**.

## Core Domain
**Problem domain** refers to the subject area for which you are building software.
- Software projects fail when you don’t understand the business domain you are working within well enough.
- A lack of focus on a shared language and knowledge of the problem domain results in a codebase that works but does not reveal the intent of the business.
- Complexities of the problem domain are often mixed with the accidental complexities of the technical solution -> *Big Ball of Mud*.
- Simple problems require simple solutions. Trivial domains or subdomains that do not hold a strategic advantage for businesses will not benefit from all the principles of DDD.
- Entire experience can be frustrating for the business that saw a great return on investment (ROI) in terms of features and speed of delivery at the beginning but over time, even with additional investment in resources.
- To avoid accidental technical complexity the model is kept isolated from infrastructure code.

DDD stresses the importance of **collaboration between the development teams and business experts** to produce useful models to solve problems.
- Knowledge crunching is an ongoing process.
- Problems are solved not only in code but through collaboration, communication, and exploration with domain experts. 
- Developers should not be judged on how quickly they can churn out code; they must be judged on how they solve problems.
- It’s important to ensure that communication between teams always occurs for knowledge and skill‐sharing benefits.

You are the enabler. Don’t blindly follow the user’s requirements. Business users may not be able to write effective features or effectively express goals. You must share and understand the underlying vision and be aware of what the business is trying to achieve so you can offer real business value.

### Ubiquitous Language (UL)
Expression language of the **shared understanding**.
- UL must be made explicit and be used when describing the domain model and problem domain. 
- UL should be used in the code implementation of the model, with the same terms and concepts used as class names, properties, and method names.
- Invest in your problem by giving yourself time to think.

The team members must communicate with each other using the UL. The development team must use it in code, and the domain experts must use it when talking to the team.
- Talk only in business terms; don’t get technical.

### Anticorruption layer
Wraps the communication with legacy or third‐party code to **protect the integrity** of a bounded context.

### Model-Driven Design
A domain model is not a model of real life; it is a system of **abstractions on reality**, an interpretation that only includes aspects of the problem domain that are prevalent to solving specific **business use cases**.
- Any changes from a business perspective need to be reflected in the code model.
- The code *is* the model; the code *is* the truth.

### Bounded Context
Models are defined based on team structure, ambiguity in language, business process alignment, or physical deployment.
- Bounded contexts don’t have to be consistent with each other.
- Names can have different meanings in different contexts.
- Ideally there would be a one‐to‐one mapping between models and subdomains, but this is not always the case.
- Subdomain could contain more than a single model and a model could span more than a single subdomain.

Bounded contexts combine at run time to carry out full use cases, so teams need a big‐picture understanding of how their bounded context(s) fit into the wider system.
- Retain some communication between teams.

## Building Blocks

### Entity
An entity represents a concept in your domain that is defined by its **identity** rather than its attributes.
- Identity remains fixed throughout its lifecycle, its attributes may change.
- *Example:* a product.

Entities should be **behavior oriented**.
- Expose expressive methods that communicate domain behaviors instead of exposing state (“Tell Don’t Ask”).
- Be wary of exposing getters and extremely sensitive to exposing setters (making them public).

### Value Object
Value objects represent the elements or concepts of your domain that are known only by their characteristics - their **attributes determine their identity**.
- Always associated with another object.
- Can never alter their state.
- If instances can be completely replaced, it points to the use of a value object rather than an entity.
- *Example:* money.

#### Characteristics
- identity-less
- attribute-based equality
- behavior-rich
- immutable
- cohesive
- combinable
- self-validating
- testable

### Aggregate
Aggregate pattern to ensure consistency and to define **transactional concurrency boundaries** for object graphs.

- Any changes to objects in the aggregate need to come through the root.
- The root encapsulates the data of the aggregate and only exposes behaviors to change it.

**Invariant** is a business rule then must always be consistent.

- A properly designed aggregate is one that can be modified in any way required by the business with its invariants completely consistent within a single transaction.
- A properly designed bounded context modifies only one aggregate instance per transaction.
- User interface should concentrate each request to execute a single command on just one aggregate instance.
- Aggregates are chiefly about consistency boundaries and not driven by a desire to design object graphs.
- Large cluster aggregate will never perform or scale well.

### Repository
The repository is the mechanism that you should use to **retrieve and persist aggregates**.
- Because an aggregate is treated as an atomic unit, you should **not** be able to persist changes to an aggregate without persisting the entire aggregate.

### Factory
If the **creation of an entity or a value object** is sufficiently complex, you should delegate the construction to a factory.

**Static factory method** - for wrapping the complexities of object construction behind a simpler, more expressive interface.

### Domain Service
Domain services encapsulate **domain logic** and concepts that are not naturally modeled as value objects or entities.
- No identity or state.
- Orchestrate business logic using entities and value objects.

#### Domain services vs. Application services
Domain services represent concepts that exist within the problem domain, their interface lives in the domain model.
- In opposite, **application services** do not represent domain concepts, and they don’t contain business rules.
- *Application services* live in the service layer and deal will pulling together infrastructural concerns, like 
transactions, to carry out full business use cases.
```java 
// application service
public class InsurancePremium {
  private PolicyRepository policyRepository;

  // domain service
  private PremiumCalculator calculator;

  public InsurancePremium(PolicyRepository policyRepository, PremiumCalculator calculator) { 
    this.calculator = calculator;
    this.policyRepository = policyRepository; }
  
  public Quote getQuote(int policyId) {
    Policy policy = policyRepository.get(policyId);
    return calculator.calculateQuote(policy); /* pass entity into domain service */  }
}
```

### Domain Events
Domain events signify something that **has happened** in the problem domain that the business cares about.

You can use events to record **changes to a model** or as a form of **communication across aggregates**.

**Internal events** are internal to a domain model–they are not shared between bounded contexts.
- Because internal events are limited in scope to a single bounded context, it is okay to put domain objects on them.

**External events** tend to be flat in structure, exposing just a few properties.
- External events need to be versioned to avoid breaking changes.

![Domain Events](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/DomainEvents-ExternalVsInternal.png)

## Domain Specific Language (DSL)
A DSL is a programming language that is specific to the domain.

You can model anything and everything with a general-purpose programming language. With a DSL, you can model only one specific domain, but in a more expressive way.

The problem domain and the solution domain need to share a common vocabulary for ease of communication. With this vocabulary, you can trace an artifact of the problem domain to its appropriate representation in the solution domain.

## References 
- Eric Evans: Domain-Driven Design
- Scott Millett, Nick Tune: Patterns, Principles, and Practices of Domain-Driven Design
- Vaughn Vernon: Effective Aggregate Design
- Debasish Ghosh: DSLs in Action
- https://lostechies.com/jimmybogard/2014/05/13/a-better-domain-events-pattern
- https://blog.jayway.com/2013/03/08/aggregates-event-sourcing-distilled
- https://blog.jayway.com/2013/06/20/dont-publish-domain-events-return-them
- http://debasishg.blogspot.de/2014/04/functional-patterns-in-domain-modeling.html