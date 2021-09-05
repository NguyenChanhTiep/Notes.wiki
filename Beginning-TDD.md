### Test name:
`test{NameMethod}_{expectedOutComeOrResult}`

`test{SUT}_when{Action}_{expectedOutComeOrResult}`

* test: XCTest required all test methods begin with **test** to be run
* NameMethod: name of method being tested
* expectedOutComeOrResult: Expected outcome or result

### SUT? System under test
* SUT: System under test: It very common name used in TDD that represents whatever you're testing.

### Given, when, then
* Given a certain condition...
* When a certain action happens...
* Then an expected result occurs

```swift
func testMethodA_expected() {
    // given
    // when
    // then
}
```
### setUp(), tearDown()
In XCTest
* setUp() is called right before each test method is run.
* tearDown() is called right after each test method is finishes.

# TDD Test Expressions
### Test Expressions in XCTest
* Equality: XCTAssertEqual, XCTAssertNotEqual
* Truthiness: XCTAssertTrue, XCTAssertFalse
* Nullability: XCTAssertNil, XCTAssertNotNil
* Comparison: XCTAssertLessThan, XCTAssertGreaterThan, XCTAssertLessThanOrEqual, XCTAssertGreaterThanOrEqual
* Erroring: XCTAssertThrowsError, XCTAssertNoThrow
# TDD Test Expectitions
An expected outcome in an asynchronous test. 
XCTest expectations have two parts:
- expectation: An expectation is an object that you can later `fulfill`.
- wait: The `wait` method of XCTestCase tells the test execution to wait until the expectation is fulfilled or a specified amount of time passes.

- Expectation methods:
- `expectation(description: String)` initialized an expectation, must call `fulfill` manual when complete
- `expectation(forNotification: NSNotification.Name, object: Any?, handler: XCTNSNotificationExpectation.Handler?)` -> Default if have notification expectation automatic `fulfill`, but we can implement `handler` closure to handler manual
- `fulfill` notify when reached expected
- `expectedFulfillmentCount` fulfill must called with expected count.
- `isInverted`. if isInverted = true, fulfill count equal expectedFulfillmentCount => fail
- `assertForOverFulfill` -> If fulfill called after the expectation has already been fulfilled -> will raise (failure)

- wait(for expectations: [XCTestExpectation], timeout seconds: TimeInterval, enforceOrder enforceOrderOfFulfillment: Bool), 
    - `enforceOrder`: list expectations must complete by order
# Dependency Injection & Mock
- What is `test double`? Test double is an object which we use in place of a real object during a test.
- Variants of test double:
    - `Dummy`: are objects that are not being used in a test and only act as a placeholder. It usually does not contain any implementation.
    - `Fakes`: implementation that work similar to the real implementation (Contain business logic) but not access real object, or real data -> Ex: We have EmployeeManager: getEmployees() we read from UserDefault, from local JSON, when delegateEmployee(employee: Employee) called we remove this employee from list employees , after that if we call getEmployees will not contains employee has been removed
    - `Stubs`: is an object where its function will always return a set of predefined data. It is especially useful when we want to simulate certain condition that is extremely difficult to archive in real life, such as server errors or network connection errors.
    - `Mock`: Mock are used to verify behavior or a property is set. That keeps track of which method called and value of method (Ex: Certain method of mock called or how many time method called, or input same expected or not)