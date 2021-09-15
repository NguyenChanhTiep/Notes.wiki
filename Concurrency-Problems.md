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
## Priority inversion