- Design APIs so, that they can stay untouched forever.
- For legacy systems without unit tests first write acceptance tests and then start refactoring with unit tests.

## Clean Architecture
- UI as a plugin.
- A service must get what it needs; example: by image processing must get the image as file or inputstream, not only an id to get the file via a service in a higher layer -> violate clean architecture layers.
- A workaround as a decoupled component, to be removed easily in one step.
- Application mustn't be aware of the logging implementation, should talk only to an abstraction (like `commons-logging`).

## Microservices
*Conways's Law*: Organizations which design systems are constrained to produce designs which are copies of the **communication** structures of there organizations.

## Deployment
- Separate deployment from the domain (as Maven modules: `ear`, `war` etc).
- Installer is a kind of deployment, must be stupid.
- Cloud is a kind of deployment, must be decoupled.
- Only the app self should know how it could be installed/updated/removed.
- In build descriptor (`pom.xml`) mustn't be anything build-not-specific (no IDE configs etc.).