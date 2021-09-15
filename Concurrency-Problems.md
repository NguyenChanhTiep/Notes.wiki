# Concurrency Problems
## Race conditions
Multiple thread are trying to read and write to the same shared resource. If you aren't careful, you can run into race conditions

Example: We build a ATM machine
``` swift
var balance = 1200

struct ATM {
    let tag: String
    func withdraw(value: Int) {
        print("\(self.tag): checking if balance containing sufficent money")
        if balance > value {
            print("\(self.tag): Balance is sufficent, please wait while processing withdrawal")
            // sleeping for some random time, simulating a long process
            Thread.sleep(forTimeInterval: Double.random(in: 0...2))
            balance -= value
            print("\(self.tag): Done: \(value) has been withdrawed")
            print("\(self.tag): current balance is \(balance)")
        } else {
            print("\(self.tag): Can't withdraw: insufficent balance")
        }
    }
}
```
We put ATM at two place: FirstATM and SecondATM

The two ATMs withdrawn from the balance at the same exact time.

``` swift
let queue = DispatchQueue(label: "WithdrawalQueue", attributes: .concurrent)

queue.async {
    let firstATM = ATM(tag: "firstATM")
    firstATM.withdraw(value: 1000)
}

queue.async {
    let secondATM = ATM(tag: "secondATM")
    secondATM.withdraw(value: 800)
}
```

Output
```
firstATM: checking if balance containing sufficent money
secondATM: checking if balance containing sufficent money
firstATM: Balance is sufficent, please wait while processing withdrawal
secondATM: Balance is sufficent, please wait while processing withdrawal
firstATM: Done: 1000 has been withdrawed
firstATM: current balance is 200
secondATM: Done: 800 has been withdrawed
secondATM: current balance is -600
```

Problems: the customer was able to withdraw an amount of money more than his total balance!!😱 😱 😱  

=> Multiple threads are trying to read and write to the same shared resource. => `Race condition`

### Solution
#### Solution 1: Serial Queue
```swift
var balance = 1200
let serialQueue = DispatchQueue(label: "Serial Queue")

struct ATM {
    let tag: String
    func withdraw(value: Int) {
        serialQueue.async {
            print("\(self.tag): checking if balance containing sufficent money")
            if balance > value {
                print("\(self.tag): Balance is sufficent, please wait while processing withdrawal")
                // sleeping for some random time, simulating a long process
                Thread.sleep(forTimeInterval: Double.random(in: 0...2))
                balance -= value
                print("\(self.tag): Done: \(value) has been withdrawed")
                print("\(self.tag): current balance is \(balance)")
            } else {
                print("\(self.tag): Can't withdraw: insufficent balance")
            }
        }
    }
}
```
Output:
```
firstATM: checking if balance containing sufficent money
firstATM: Balance is sufficent, please wait while processing withdrawal
firstATM: Done: 1000 has been withdrawed
firstATM: current balance is 200
secondATM: checking if balance containing sufficent money
secondATM: Can't withdraw: insufficent balance
```
#### Solution 2: Concurrent Queue with Dispatch Barrier flag
When dispatching a code block to a concurrent queue, you can assign a flag to it indicating that it is a barrier task, meaning that when it is time to execute this task, it should be the only executing item on the specified queue.

```
var balance = 1200
let concurrentQueue = DispatchQueue(label: "Serial Queue", attributes: .concurrent)

struct ATM {
    let tag: String
    func withdraw(value: Int) {
        concurrentQueue.async(flags: .barrier) {
            print("\(self.tag): checking if balance containing sufficent money")
            if balance > value {
                print("\(self.tag): Balance is sufficent, please wait while processing withdrawal")
                // sleeping for some random time, simulating a long process
                Thread.sleep(forTimeInterval: Double.random(in: 0...2))
                balance -= value
                print("\(self.tag): Done: \(value) has been withdrawed")
                print("\(self.tag): current balance is \(balance)")
            } else {
                print("\(self.tag): Can't withdraw: insufficent balance")
            }
        }
    }
}
```
#### Solution 3: NSLock
It’s the traditional way of synchronising a part of code. A lock can be accessed by any thread, but once the lock is acquired by a thread, all other threads are stopped from entering that piece of program until the lock is released.
``` swift
var balance = 1200
let lock = NSLock()

struct ATM {
    let tag: String
    func withdraw(value: Int) {
        lock.lock()
        print("\(self.tag): checking if balance containing sufficent money")
        if balance > value {
            print("\(self.tag): Balance is sufficent, please wait while processing withdrawal")
            // sleeping for some random time, simulating a long process
            Thread.sleep(forTimeInterval: Double.random(in: 0...2))
            balance -= value
            print("\(self.tag): Done: \(value) has been withdrawed")
            print("\(self.tag): current balance is \(balance)")
        } else {
            print("\(self.tag): Can't withdraw: insufficent balance")
        }
        lock.unlock()
    }
}
```
When using locks, it’s important to be careful to avoid a deadlock situation if two threads both acquiring locks are waiting on each other.

#### Solution 4: Semaphore
let semaphore = DispatchSemaphore(value: 1)

## Deadlock
Deadlocks happens when two threads are waiting for each other to release a shared resource, ending up blocked for infinity.

### Deadlock with synchronous serial queue
``` swift
let serialQueue = DispatchQueue(label: "Serial queue")
serialQueue.sync {
    serialQueue.sync {
        print("Inner block called")
    }
    print("Outer block called")
}
```
This queue is a serial queue. when we call serialQueue.async in outer block this thread waiting inner block called,
Now thread waiting inner block called, but inner block need this thread to execute the inner block. => Deadlock

### Deadlock with NSLock
``` swift
let lockA = NSLock()
let lockB = NSLock()

override func viewDidLoad() {
    makeDeadlockFromNSLock()
}

func makeDeadlockFromNSLock() {
    let queue = DispatchQueue(label: "test.queue", attributes: .concurrent)
    
    queue.async {
        self.lockA.lock()
        self.functionA(thread: "A")
        self.lockB.lock()
        self.functionB(thread: "A")
        self.lockA.unlock()
        self.lockB.unlock()
    }
    
    queue.async {
        self.lockB.lock()
        self.functionB(thread: "B")
        self.lockA.lock()
        self.functionA(thread: "B")
        self.lockB.unlock()
        self.lockA.unlock()
    }
}

func functionA(thread: String) {
    print("Me in functionA called from thread \(thread)")
}

func functionB(thread: String) {
    print("Me in functionB called from thread \(thread)")
}
```
Expected output from above code :
```
Me in functionA called from thread A
Me in functionB called from thread A
Me in functionA called from thread B
Me in functionB called from thread B
```
Actual output (Maybe you must run many time to see it):
```
Me in functionA called from thread A
Me in functionB called from thread B
```

## Priority inversion
priority inversion occurs when a queue with a lower quality of service is given higher system priority than a queue with a higher quality of service, or QoS

``` swift
enum Color: String {
    case blue = "🔵"
    case white = "⚪️"
}

func output(color: Color, times: Int) {
    for _ in 1...times {
        print(color.rawValue)
    }
}

let starterQueue = DispatchQueue(label: "com.besher.starter", qos: .userInteractive)
let utilityQueue = DispatchQueue(label: "com.besher.utility", qos: .utility)
let backgroundQueue = DispatchQueue(label: "com.besher.background", qos: .background)
let count = 10

starterQueue.async {
    backgroundQueue.async {
        output(color: .white, times: count)
    }
    backgroundQueue.async {
        output(color: .white, times: count)
    }
    utilityQueue.async {
        output(color: .blue, times: count)
    }
    utilityQueue.async {
        output(color: .blue, times: count)
    }
}
```
Output:
```
🔵
🔵
🔵
🔵
🔵
🔵
🔵
🔵
⚪️
⚪️
⚪️
⚪️
⚪️
⚪️
⚪️
⚪️
```
It executes high-priority to low priority, perfect.

But edit async -> sync
```swift
starterQueue.async {
    backgroundQueue.sync {
        output(color: .white, times: count)
    }
    backgroundQueue.sync {
        output(color: .white, times: count)
    }
    utilityQueue.sync {
        output(color: .blue, times: count)
    }
    utilityQueue.sync {
        output(color: .blue, times: count)
    }
}
```
Output:
```
⚪️
⚪️
⚪️
⚪️
⚪️
.
.
.
🔵
🔵
🔵
🔵
```
Tasks with low-priority is given system priority than a queue with a higher quality qos

**Other case use DispatchSemaphore**

``` swift
let starterQueue = DispatchQueue(label: "com.besher.starter", qos: .userInteractive)
let utilityQueue = DispatchQueue(label: "com.besher.utility", qos: .utility)
let backgroundQueue = DispatchQueue(label: "com.besher.background", qos: .background)
let semaphore = DispatchSemaphore(value: 0)
let count = 4

starterQueue.async {
    backgroundQueue.async {
        output(color: .white, times: count)
        semaphore.signal()
    }
    semaphore.wait()
    backgroundQueue.async {
        output(color: .white, times: count)
        semaphore.signal()
    }
    semaphore.wait()
    utilityQueue.async {
        output(color: .blue, times: count)
        semaphore.signal()
    }
    semaphore.wait()
    utilityQueue.async {
        output(color: .blue, times: count)
        semaphore.signal()
    }
}
```