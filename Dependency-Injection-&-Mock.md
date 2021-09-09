# Dependency Injection & Mock
- What is `test double`? Test double is an object which we use in place of a real object during a test.
- Variants of test double:
    - `Dummy`: are objects that are not being used in a test and only act as a placeholder. It usually does not contain any implementation.
    - `Fakes`: implementation that work similar to the real implementation (Contain business logic) but not access real object, or real data -> Ex: We have EmployeeManager: getEmployees() we read from UserDefault, from local JSON, when delegateEmployee(employee: Employee) called we remove this employee from list employees , after that if we call getEmployees will not contains employee has been removed
    - `Stubs`: is an object where its function will always return a set of predefined data. It is especially useful when we want to simulate certain condition that is extremely difficult to archive in real life, such as server errors or network connection errors.
    - `Mock`: Mock are used to verify behavior or a property is set. That keeps track of which method called and value of method (Ex: Certain method of mock called or how many time method called, or input same expected or not)

``` swift
class TelevisionWarehouse {

    private let emailServiceHelper: EmailServiceHelper
    private let databaseReader: DatabaseReader

    private let minStockCount = 3
    private var stocks: [Television]

    // Failable initializer
    // Inject dependencies: DatabaseReader, EmailServiceHelper
    // Initializer will fail when not able to read stocks information from database
    init?(_ databaseReader: DatabaseReader, emailServiceHelper: EmailServiceHelper) {

        self.emailServiceHelper = emailServiceHelper
        self.databaseReader = databaseReader

        // 1
        let result = databaseReader.getAllStock()

        switch result {
        case .success(let stocks):
            self.stocks = stocks
        case .failure(let error):
            print(error.localizedDescription)
            return nil
        }
    }
    
    var stockCount: Int {
        return stocks.count
    }

    // 2
    // Add televisions to warehouse
    func add(_ newStocks: [Television]) {
        stocks.append(contentsOf: newStocks)
    }
    
    // 3
    // Remove televisions from warehouse
    func remove(_ count: Int) {
        
        if count <= stockCount {
            stocks.removeLast(count)
        } else {
            stocks.removeAll()
        }

        // 4
        // When stock less than minimum threshold, send email to manager
        if stocks.count < minStockCount {
            emailServiceHelper.sendEmail(to: "manager@email.com")
        }
    }
}

struct Television {
    let brand: String
    let price: Double
}
```
Real implementation skeleton
``` swift
protocol DatabaseReader {
    func getAllStock() -> Result<[Television], Error>
}

class RealDatabaseReader: DatabaseReader {

    init() {
        // Make database connection
        // Perfrom nessesary configuration
        // ...
        // ...
    }

    func getAllStock() -> Result<[Television], Error> {

        // Construct database query
        // Perform database query
        // ...
        // ...
        
        if let error = error {
            // When error occurred
            return .failure(error)
        }

        // Successfully query database
        return .success(result)
    }
}
```
```swift
protocol EmailServiceHelper {
    func sendEmail(to address: String)
}

class RealEmailServiceHelper: EmailServiceHelper {
    func sendEmail(to address: String) {
        // Compose email content
        // Connect to email server
        // ...
        // ...
        // Send out email
    }
}
```

### Using Dummy in Unit Test
Let’s say we want to verify that an instance of TelevisionWarehouse can be successfully created if no error occurred, in this kind of situation the implementations for both DatabaseReader and EmailServiceHelper are **not important and can be neglected, not being used in a test**.
``` swift
// Dummy DatabaseReader
class DummyDatabaseReader: DatabaseReader {
    func getAllStock() -> Result<[Television], Error> {
        return .success([])
    }
}

// Dummy EmailServiceHelper
class DummyEmailServiceHelper: EmailServiceHelper {
    func sendEmail(to address: String) {}
}
```
Test
``` swift
func testWarehouseInitSuccess() {
    // Create dummies
    let dummyReader = DummyDatabaseReader()
    let dummyEmailService = DummyEmailServiceHelper()
    
    // Initialize TelevisionWarehouse
    let warehouse = TelevisionWarehouse(dummyReader, emailServiceHelper: dummyEmailService)
    
    // Verify warehouse init successful
    XCTAssertNotNil(warehouse)
}
```
### Using Fake in Unit Test
To be able to test out the TelevisionWarehouse class’s add / remove stocks functionality, we must have a functioning DatabaseReader instance to load some sample data for testing purposes.
However, in most cases, we do not want to hit our production database while running the test. In this kind of situation, instead of reading data from database, we will create a fake database reader that reads data from a JSON file.
``` swift
class FakeDatabaseReader: DatabaseReader {
    func getAllStock() -> Result<[Television], Error> {
        // Read JSON file
        let filePath = Bundle.main.path(forResource: "stock_sample", ofType: "json")
        let data = FileManager.default.contents(atPath: filePath!)
        
        // Parse JSON to object
        let decoder = JSONDecoder()
        let result = try! decoder.decode([Television].self, from: data!)
        return .success(result)
    }
}

// Conform Television to Decodable protocol for JSON parsing
extension Television: Decodable {
}
```
Unit Test
``` swift
func testWarehouseAddRemoveStock() {
    let fakeReader = FakeDatabaseReader()
    let dummyEmailService = DummyEmailServiceHelper()
    
    let warehouse = TelevisionWarehouse(fakeReader, emailServiceHelper: dummyEmailService)!
    
    // Add 2 televisions to warehouse
    warehouse.add([
        Television(brand: "Toshiba", price: 199),
        Television(brand: "Toshiba", price: 199)
    ])
    
    // Remove 4 televisions from warehouse
    warehouse.remove(4)
    
    // Verify stock count is correct
    XCTAssertEqual(warehouse.stockCount, 1)
    
    // Remove amount more than stock count
    warehouse.remove(100)
    
    // Verify that stock count is 0
    XCTAssertEqual(warehouse.stockCount, 0)
}
```

### Using Stub in Unit Test
In real life, it is quite difficult to force a database error so that we can test out the failable initializer. In this kind of situation, what we can do is to create a stub database reader that always returns an error when we call getAllStock().
``` swift
class StubDatabaseReader: DatabaseReader {
    enum StubDatabaseReaderError: Error {
        case someError
    }
    func getAllStock() -> Result<[Television], Error> {
        return .failure(StubDatabaseReaderError.someError)
    }
}
```
Unit Test
``` swift
func testWarehouseInitFail() {
    let stubReader = StubDatabaseReader()
    let dummyEmailService = DummyEmailServiceHelper()
    
    let warehouse = TelevisionWarehouse(stubReader, emailServiceHelper: dummyEmailService)
        
    // Verify warehouse object is nil
    XCTAssertNil(warehouse)
}
```
### Using Mock in Unit Test
One of the functionalities of the TelevisionWarehouse class is to send out notification email when stock count less than the minimum threshold. By using a mock email service helper, we can verify the following behaviours:
1. sendEmail(to:) is called.
2. Only 1 email is sent (sendEmail(to:) not being called multiple times).
3. The email’s recipient is the manager.
``` swift
class MockEmailServiceHelper: EmailServiceHelper {
    var sendEmailCalled = false
    var emailCounter = 0
    var emailAddress = ""

    func sendEmail(to address: String) {
        sendEmailCalled = true
        emailCounter += 1
        emailAddress = address
    }
}
```
Unit Test
``` swift
func testWarehouseSendEmail() {
    // FakeDatabaseReader will load 3 televisions
    let fakeReader = FakeDatabaseReader()
    let mockEmailService = MockEmailServiceHelper()
    
    let warehouse = TelevisionWarehouse(fakeReader, emailServiceHelper: mockEmailService)!
    
    // Remove warehouse's stocks to trigger notification email
    warehouse.remove(3)
    
    // Verify sendEmail(to:) called
    XCTAssertTrue(mockEmailService.sendEmailCalled)
    
    // Verify only 1 email being sent
    XCTAssertEqual(mockEmailService.emailCounter, 1)
    
    // Verify the email's recipient
    XCTAssertEqual(mockEmailService.emailAddress, "manager@email.com")
}
```


## How to mock:
1. Create a mock by subclassing of SUT object and overriding each of its methods.
2. Make a dependency by protocol, this SUT depend on this, we can create a mock object by implementing it. 

### Example:
### Create a mock by subclass
#### Example 1:
``` swift
class MockURLSession: URLSession {
  var queue: DispatchQueue? = nil
  
  func givenDispatchQueue() {
    queue = DispatchQueue(label: "com.tdd.MockSession")
  }
  override func dataTask(with url: URL, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> URLSessionDataTask {
    return MockURLSessionDataTask(completionHandler: completionHandler, url: url, queue: queue)
  }
}

class MockURLSessionDataTask: URLSessionDataTask {
  var completionHandler: ((Data?, URLResponse?, Error?) -> Void)
  var url: URL
  var callResume: Bool = false
  var calledCancel: Bool = false
  
  init(completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void, url: URL, queue: DispatchQueue?) {
    if let queue = queue {
      self.completionHandler = { data, response, error in
        queue.async {
          completionHandler(data, response, error)
        }
      }
    } else {
      self.completionHandler = completionHandler
    }
    self.url = url
    super.init()
  }
  
  override func resume() {
    callResume = true
  }
  
  override func cancel() {
    calledCancel = true
  }
}
```

With MockURLSessionDataTask we can verify:
- `url` is equal with expected
- `resume()` called or not? `cancel()` called or not?
- call `completionHandler` with Data or Error to verify behavior.

#### Example 2
Suppose we have a class `ListViewController` it will refreshData when `viewWillAppear`
``` swift
class ListViewController: UIViewController {
  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    onRefreshData()
  }
  
  func onRefreshData() {  }
}
```
How we can verify when willAppear `onRefreshData()` called
=> We make a mock

``` swift
class MockListViewController: ListViewController {
  var onRefreshDataCalled: Bool = false
  
  override func onRefreshData() {
    onRefreshDataCalled = true
    super.onRefreshData()
  }
}
```
Unit test
``` swift
func test_viewWillAppear_calls_refreshData() {
    let sut = MockListViewController()
    sut.viewWillAppear(true)
    XCTAssertTrue(sut.onRefreshDataCalled)
  }
```

### Create mock by protocol
#### Example 1: My app have send email feature.
``` swift
protocol EmailService {
    func sendEmail(to address: String)
}

class MockEmailService: EmailService {
    var sendEmailCalled = false
    var emailCounter = 0
    var emailAddress = ""

    func sendEmail(to address: String) {
        sendEmailCalled = true
        emailCounter += 1
        emailAddress = address
    }
}
```
We can verify:
- sendEmail(to:) is called.
- Only 1 email is sent (sendEmail(to:) not being called multiple times).
- The email’s recipient is the same with expected.

#### Example 2: We have a feature search locations by string.
``` swift
struct Location {
  var name: String
  var latitude: Double
  var longitude: Double
}

protocol LocationService {
    func search(addressString: String, completionHandler: @escaping ([Location], Error?) -> Void)
}
```
Real implement
```swift
import CoreLocation

class Geocoder: LocationService {
  
  private lazy var geocoder = CLGeocoder()
  
  func search(addressString: String, completionHandler: @escaping ([Location], Error?) -> Void) {
    geocoder.geocodeAddressString(addressString) { (placemarks, error) in
      guard !addressString.isEmpty else {
        completionHandler([], nil)
        return
      }
      var locations: [Location] = []
      if let error = error {
        completionHandler(locations, error)
      } else if let placemarks = placemarks {
        locations = placemarks.compactMap({ (placemark) -> Location? in
          guard let name = placemark.name else { return nil }
          guard let location = placemark.location else { return nil }
          return Location(name: name, latitude: location.coordinate.latitude, longitude: location.coordinate.longitude)
        })
      }
      completionHandler(locations, nil)
    }
  }
}
```

Mock 
``` swift
class MockLocationService: LocationService {
  var receivedAddress: String = ""
  var completion: (([Location], Error?) -> Void)?
  var searchCallCount = 0
  
  func search(addressString: String, completionHandler: @escaping ([Location], Error?) -> Void) {
    searchCallCount += 1
    receivedAddress = addressString
    completion = completionHandler
  }
}
```
We can verify:
- `search(addressString:completionHandler:)` is called.
- `search` method only call one time.
- Use `completion` to return locations or error to check hehavior