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