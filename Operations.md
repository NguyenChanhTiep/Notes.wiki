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