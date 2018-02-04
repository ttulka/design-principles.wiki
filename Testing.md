*Program testing can be used to show the presence of bugs, but never to show their absence!* (Edsger Dijkstra)

## Types of Tests

### Unit Testing
A unit test exercises the smallest piece of testable software in the application to determine whether it behaves as expected.

![Unit Testing](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/testing_unit.gif)
- Unit testing alone doesn't provide guarantees about the behaviour of the system.

### Integration Testing
An integration test verifies the communication paths and interactions between components to detect interface defects.

![Integration Testing](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/testing_integration.gif)

- **Gateway integration tests** (protocol level errors)
- **Persistence integration tests** (assurance between the schema and the code)

### Component Testing
A component test limits the scope of the exercised software to a portion of the system under test, manipulating the system through internal code interfaces and using test doubles to isolate the code under test from other components.

![Component Testing](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/testing_component.gif)

### Contract Testing
An integration contract test is a test at the boundary of an external service verifying that it meets the contract expected by a consuming service.

![Contract Testing](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/testing_contract.gif)

- The sum of all consumer contract tests defines the overall service contract

### End-to-End Testing (GUI Tests)
An end-to-end test verifies that a system meets external requirements and achieves its goals, testing the entire system, from end to end.

![End-to-End Testing](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/testing_end2end.gif)

- Writing and maintaining end-to-end tests can be very difficult.
- Write as few end-to-end tests as possible.
- Rely on infrastructure-as-code for repeatability.
- Make tests data-independent.

## JUnit 5
- `@Test` methods don't have to `public` anymore.
- `assertThrows` checks an exception is thrown from a call.
- `assertTimeout` checks the timeout was not reached by a call.
- `@Tag` annotation to compose a custom annotations.
- `@DisplayName` to name a test.
- `@DisableIf` disables the test under a condition.
- `TestInfo` parameter to get information about the test within the test itself.
- `@RepeatedTest` for repeating the test.
- `@ParametrizedTest` for dynamical parametrization of the test.
- Extensions support - Mocktio, Spring, Cucumber, Selenium, Docker, Android - @ExtendWith(SpringExtension.class)
- Extension for Spring framework `@SpringJUnitConfig` allows to use Spring autowiring etc in the unit test.

## Testing microservices
- Run the tested version of a microservice against the production infrastructure (don't duplicate/simulate all the dependencies for the test).

## Test anti-patterns

- **Second class citizens**: Test code containing a lot of duplicated code, making it hard to maintain.
- **The free ride (also known as Piggyback)**: Instead of writing a new method to verify another feature/requirement, a new assertion is added to an existing test.
- **Happy path**: It only verifies expected results without testing for boundaries and exceptions.
- **The local hero**: A test dependent to some specific local environment. This antipattern can be summarized in the phrase It works in my machine.
- **The hidden dependency**: A test that requires some existing data populated somewhere before the test runs.
- **Chain gang**: Tests that must be run in a certain order, for example, changing the SUT to a state expected by the next one.
- **The mockery**: A unit test that contains too much test doubles that the SUT is not even tested at all, instead of returning data from test doubles.
- **The silent catcher**: A test that passes even if an unintended exception actually occurs.
- **The inspector**: A test that violates encapsulation that any refactor in the SUT requires reflecting those changes in the test.
- **Excessive setup**: A test that requires a huge setup in order to start the exercise stage.
- **Anal probe**: A test which has to use unhealthy ways to perform its task, such as reading private fields using reflection.
- **The test with no name**: Test methods name with no clear indicator about what it is being tested (for example, identifier in a bug tracking tool).
- **The slowpoke**: A unit test which lasts over few seconds.
- **The flickering test**: A test which contains race conditions within the proper test, making it to fail from time to time.
- **Wait and see**: A test that needs to wait a specific amount of time (for example, Thread.sleep()) before it can verify some expected behavior.
- **Inappropriately shared fixture**: Tests that use a test fixture without even need the setup/teardown.
- **The giant**: A test class that contains a huge number of tests methods (God Object).
- **Wet floor**: A test that creates persisted data but it is not clean up at when finished.
- **The cuckoo**: A unit test which establishes some kind of fixture before the actual test, but then the test discards somehow the fixture.
- **The secret catcher**: A test that is not making any assertion, relying on an exception to be thrown and reporting by the testing framework as a failure.
- **The environmental vandal**: A test which requires the use of given environment variables (for instance, a free port number to allows simultaneous executions).
- **Doppelganger**: Copying parts of the code under test into a new class to make visible for the test.
- **The mother hen**: A fixture which does more than the test needs.
- **The test it all**: Tests that should not break the Single Responsibility Principle.
- **Line hitter**: A test without any kind of real verification of the SUT.
- **The conjoined twins**: Tests that are called unit tests but are really integration tests since there is no isolation between the SUT and the DOC(s).
- **The liar**: A test that does not test what was supposed to test.

## References

- https://martinfowler.com/articles/microservice-testing
- https://martinfowler.com/articles/mocksArentStubs.html
- Kent Beck: Test Driven Development: By Example