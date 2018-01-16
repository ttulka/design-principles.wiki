- Design APIs so, that they can stay untouched forever.
- For legacy systems without unit tests first write acceptance tests and then start refactoring with unit tests.

## Microservices
*Conways's Law*: Organizations which design systems are constrained to produce designs which are copies of the **communication** structures of there organizations.

## Clean Code
- Use `RuntimeException` only. 
- Create domain-specific exceptions to give a hint to a user of the service.
- A method should take as a parameter exactly the same format (datatype) as it uses.
- Don't use the same code (a method) if it doesn't belong to the same use case (it's better to violate DRY here).
- *Events* (sender doesn't expect anything particular to happen) vs *Commands* (sender expects something particular to happen) - naming semantic is different here and it's important to be consistent in the system.

## Deployment
- Separate deployment from the domain (as Maven modules: `ear`, `war` etc).
- Installer is a kind of deployment, must be stupid.
- Cloud is a kind of deployment, must be decoupled.
- Only the app self should know how it could be installed/updated/removed.
- In build descriptor (`pom.xml`) mustn't be anything build-not-specific (no IDE configs etc.).

## Clean Architecture
- UI as a plugin.
- A service must get what it needs; example: by image processing must get the image as file or inputstream, not only an id to get the file via a service in a higher layer -> violate clean architecture layers.
- A workaround as a decoupled component, to be removed easily in one step.
- Application mustn't be aware of the logging implementation, should talk only to an abstraction (like `commons-logging`).

