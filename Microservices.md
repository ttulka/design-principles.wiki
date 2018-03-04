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

## References 
- Sam Newman: Building Microservices