# DispatchGroup & DispatchSemaphores
## DispatchGroup
When you want to track the completion of a group of tasks. Apple provides DispatchGroup

**notify(queue:)** method, use to be notified as soon as every job submitted has finished

Example: 
``` swift
let group = DispatchGroup()

someQueue.async(group: group) { ... your work ... } 
someQueue.async(group: group) { ... more work .... }
someOtherQueue.async(group: group) { ... other work ... } 

group.notify(queue: DispatchQueue.main) { [weak self] in
  self?.textLabel.text = "All jobs have completed"
}
```

### Signal when job completed
A dispatch queue natively know how to work with dispatch group, and it takes care of signaling to the system that a job has completed for you.

In this case, completed means that the code block has run its course. When run complete closure it'll signal completed 

What does that matter? If you call an asynchronous method inside of your closure, then the closure will complete before the internal asynchronous method has completed

We use:
- `enter()` to signal task not done 
- `leave()` to signal task completed.

```swift
someQueue.async(group: group) {
    // count is 1
    group.enter()
    // count is 2
    someAsyncMethod {
        defer {
            // current count is 1
            group.leave()
            // count is 0
        }
        // Perform work
        print("Preform something")
    }
    // Clousure completed (Clousure scope exits) count - 1, count is 1
}
```

## Semaphore
Limit number concurrent access to the resource are allowed
```swift
let semaphore = DispatchSemaphore(value: 1)
```
`value`: number concurrent access can run 

Method:
- `wait()`: synchronous function, thread call `wait` will pause execution until the resource is available. If nothing has claimed ownership yet, you immediately get access.
- `signal()`: signal task is completed

Example: We download 13 song, but we only allow 3 song at a time. 
``` swift
let queue = DispatchQueue(label: "com.gcd.myQueue", attributes: .concurrent)
let semaphore = DispatchSemaphore(value: 3)
for i in 0 ... 15 {
   queue.async {
      let songNumber = i + 1
      semaphore.wait()
      print("Downloading song", songNumber)
      sleep(2) // Download take ~2 sec each
      print("Downloaded song", songNumber)
      semaphore.signal()
   }
}
```
Thread safe: code that can be safely called from multiple threads without causing any issues. By setting Semaphore only allowed 1. -> Limit access to a single thread.
Example: Many thread access a share resouces.
``` swift
```
