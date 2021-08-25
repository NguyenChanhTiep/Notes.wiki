# TDD Cycle
1. Red: Write a failing test, before writing any app code.
2. Green: Write the bare minimum code to make the test pass.
3. Refactor: Clean up both app and test code.
4. Repeat: Do this cycle again until all features are implemented.

![Screen Shot 2021-08-23 at 9 35 15 PM](https://user-images.githubusercontent.com/34368022/130465972-14c626d7-81fc-4ca1-a67a-014fc1aff0c6.png)

### Test name:
`test{NameMethod}_{expectedOutComeOrResult}`

`test{SUT}_when{Action}_{expectedOutComeOrResult}`

* test: XCTest required all test methods begin with **test** to be run
* NameMethod: name of method being tested
* expectedOutComeOrResult: Expected out come or result

```swift
func test
```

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