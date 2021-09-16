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
