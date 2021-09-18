# Operations
Operations built on top of GCD. 

They add extra features such as dependencies on other operations, the ability to cancel the running operation.

## Operation states (read-only)
- `isReady`: It's been instantiated and is ready to run
- `isExecuting`: when `start` method called, it'll move to the isExecuting state
- `isCancelled`: when calls the `cancel` method, it'll transition to the `isCancelled` state before moving onto the `inFinished` state
- `isFinished`: when it completed

## Run a Operation
- call `start()` method
- submit to OperationQueue, and this queue manager operations

## BlockOperation
BlockOperation is an Operation manages the concurrent execution of one or more closures on the default global queue.

BlockOperation là một Operation, nó quản lý việc thực thi concurrent của một hoặc nhiều blocks hay còn gọi là closures

You can pass a closure to its initializer
``` swift
let blockOperation = BlockOperation {
    print("2 + 3 = \(2 + 3)")
}
```
Add block to BlockOperation
``` swift
blockOperation.addExecutionBlock {
    print("Add a block code")
}
```

Note: Default tasks in a BlockOperation run concurrently. If you need them to run serial:
- Submit to a serial queue
- Set up dependencies
- Break to other BlockOperation and submit to OperationQueue.main

Use `completionBlock` to track when all tasks in operations have completed
``` swift
blockOperation.completionBlock = {
  print("Thank you for your patronage!")
}
```

### When use BlockOperation instead of subclass Operation?
Bạn muốn làm việc với high-level API (Apple khuyến khích lập trình viên sử dụng high-level API)

Bạn chỉ đơn giản là muốn thực hiện một hoặc vài công việc gì đó, nhưng bạn không muốn tạo thêm một Subclass Operation. 

Và cũng không cần thực hiện hành động gì khi cancel.

VD: Tổng 2 số, thực hiện vài tình toán...

VD: Sum from 1 to 10000000, calculation sum after update to UI (Sum from 1 to 10000000 maybe it make 5 or 6)
``` swift
var label: UILabel!
var indicator: UIActivityIndicatorView!

override func viewDidLoad() {
    super.viewDidLoad()
    self.view.backgroundColor = .white
    makeResultLabelUI()
    makeIndicatorUI()
    makeBlockOperationToCalculation()
}

func makeIndicatorUI() {
    indicator = UIActivityIndicatorView(frame: view.frame)
    view.addSubview(indicator)
}

func makeResultLabelUI() {
    label = UILabel(frame: view.frame)
    label.textAlignment = .center
    label.textColor = .black
    label.isHidden = true
    view.addSubview(label)
}

func makeBlockOperationToCalculation() {
    indicator.startAnimating()
    label.isHidden = true
    let queue = OperationQueue()
    var result = 0
    let calculationBlockOperation = BlockOperation {
        for i in 1...10_000_000 {
            result += i
        }
        OperationQueue.main.addOperation {
            self.indicator.stopAnimating()
            self.label.text = "\(result)"
            self.label.isHidden = false
        }
    }
    queue.addOperation(calculationBlockOperation)
}
```

## Subclassing operation
The BlockOperation class is great for simple tasks but if performing more complex work, or for reusable components, you'll want to subclass Operation youself. 

Example: sum of range
``` swift 
class SumRangeOperation: Operation {
    let range: Range<Int>
    var result: Int?
    
    init(range: Range<Int>) {
        self.range = range
    }
    
    override func main() {
        var result = 0
        for index in range.lowerBound...range.upperBound {
            result += index
        }
        self.result = result
    }
}

let sumRangeOperation = SumRangeOperation(range: 1..<10_000_000)
sumRangeOperation.completionBlock = {
    if let result = sumRangeOperation.result {
        print("Result: \(result)")
    }
}
sumRangeOperation.start()
```

### Some Operation method:
- `start()` method, default this method performs several checks to ensure that the operation can actually run. and call `main` method
    - If state already cancelled or finished, this method simple return without call `main()`
    - If the operation currently executing or not ready to execute, it'll throw NSInvalidArgumentException
- `main()` method we defined our task
- `cancel()` method we defined what we do when `cancel()` called

## Operation Queues
OperationQueue regulates execution and manager the scheduling of operations
#### Add work to OperationQueue in three sperate ways
- Pass an Operation `operationQueue.addOperation(op: Operation)`
- Pass a closure `operationQueue.addOperation(block: () -> Void)`
- Pass an array of Operations `operationQueue.addOperations([Operation], waitUntilFinished: Bool)`
### Waiting for completion
- `waitUntilAllOperationsAreFinished` method: Call it blocks the current thread, you must **never** call on the main UI thread
- `operationQueue.addOperations([Operation], waitUntilFinished: Bool)` waiting special list operations finished
### Quality of service
- set `qualityOfService`, default: .background, but it might overridden by QoS you set on individual operations.

``` swift
class FlagOperation: Operation {
    let flag: String
    
    init(flag: String) {
        self.flag = flag
    }
    
    override func main() {
        print("QoS \(flag) main() called()")
    }
}

let operationQueue = OperationQueue()
operationQueue.qualityOfService = .background
let block = FlagOperation(flag: "1")
block.qualityOfService = .background
let block2 = FlagOperation(flag: "2")
block2.qualityOfService = .utility
let block3 = FlagOperation(flag: "3")
block3.qualityOfService = .userInitiated
let block4 = FlagOperation(flag: "4")
block4.qualityOfService = .userInteractive
operationQueue.addOperations([block, block2, block3, block4], waitUntilFinished: false)
```
```
Output:
QoS 4 main() called()
QoS 3 main() called()
QoS 2 main() called()
QoS 1 main() called()
```
### Pause the queue
Setting the `isSuspended` = `true` to pause. 

Operation running will continue to run, but newly added operations waiting until `isSuppended` back to `false`

### Maximum number of operations
Sometimes you'll want to limit the number of operations which are running at a single time.

Set `maxConcurrentOperationCount`.

If you set `maxConcurrentOperationCount = 1`, then you've created a serial queue.

### Underlying DispatchQueue
You can set specify DispatchQueue as the `underlyingQueue`

Note:
- When you set `underlyingQueue`, quality of service of underlyingQueue will override quality of service of OperationQueue.
- Careful when use main queue as the underlying queue, you can use OperationQueue.main 

## Asynchronous Operations
If you are creating a asynchronous operation, you need to override the following methods and properties at a minimum:
- `start()`
    - **Must not call super.start()** at any time when overring start
    - Provide same behavior that the default `start()` method providers, wich include starting the task and generating the appropriate KOV notifications. Call `main()` to start the task, KOV `isExecuting` properties
    - Should also check to see if operation itself was cancelled before actual starting the task.
- `isAsynchronous` = true to operation can run asynchronous
- `isExecuting` you must change isExecuting properties and generate KOV notifications when the execution state of operation changes.
- `isFinished` when task finished, or after cancalled, you must set isFinished to true, and generate KOV for isFinished

``` swift
enum OperationState: String {
    case ready, executing, finished
    
    var keyPath: String {
        return "is\(rawValue.capitalized)"
    }
}

class AsyncOperation: Operation {
    
    private let stateQueue = DispatchQueue(label: "Async Operation State Queue", attributes: .concurrent)
    private var _state: OperationState = .ready
    
    var state: OperationState {
        get {
            stateQueue.sync {
                return _state
            }
        }
        set {
            let oldValue = state
            self.willChangeValue(forKey: state.keyPath)
            self.willChangeValue(forKey: newValue.keyPath)
            stateQueue.sync(flags: .barrier) {
                self._state = newValue
            }
            self.didChangeValue(forKey: state.keyPath)
            self.didChangeValue(forKey: oldValue.keyPath)
        }
    }
    
    override var isReady: Bool {
      return super.isReady && state == .ready
    }

    override var isExecuting: Bool {
      return state == .executing
    }

    override var isFinished: Bool {
      return state == .finished
    }

    override var isAsynchronous: Bool {
        return true
    }
    
    override func start() {
        guard !isCancelled else {
            state = .finished
            return
        }
        state = .executing
        main()
    }
}

class FileUploadOperation: AsyncOperation {
    private let fileURL: URL
    private let targetUploadURL: URL
    private var uploadTask: URLSessionTask?
    
    init(fileURL: URL, targetUploadURL: URL) {
        self.fileURL = fileURL
        self.targetUploadURL = targetUploadURL
    }
    
    override func main() {
        uploadTask = URLSession.shared.uploadTask(with: URLRequest(url: targetUploadURL), fromFile: fileURL) { (data, response, error) in
            // Handle the response
            // ...
            // Call finish
            self.state = .finished
        }
    }
    
    override func cancel() {
        uploadTask?.cancel()
        super.cancel()
    }
}
```

## Operation Dependencies
Make one operation dependent on another provides two specific benefits:
1. Ensures that the dependent operation does not begin before the prerequisite operation has completed.
2. Provides a clean way to pass data from the first operation to the second operation automatically.

- `addDependency(op: Operation)` add a dependency
- `removeDependency(op: Operation)` remove a dependency
- `dependencies` properties:Pass data between operations, in `main()` we can use `dependencies` to read data

## When to use GCD vs NSOperation
- Use GCD is very easy to use - if you want to do something in background, all you need to do is write the code and dispatch it on a background queue. 

- Use Operation when you want more control:
    - Control On Operation: we can cancel, pause, resume operations
    - Dependencies: Operations can run by specify order
    - State of Operation: Monitor state of operation (ready, executing, cancelled, finished)

Implement Operation more complex