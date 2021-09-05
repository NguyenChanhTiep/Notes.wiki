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