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
