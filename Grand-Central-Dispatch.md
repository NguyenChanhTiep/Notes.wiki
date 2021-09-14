# Threads & Queues
### Threads
Thread là gì?

App is a process

A process have many threads.

Thread: Nó là cách mà một tiến trình con (sub-process), thực thi các nhiệm vụ trên các tài nguyên của hệ thống.

### Dispatch queues

When you create a queue, the OS will potentially create and assign one or more threads to the queue.
If existing threads are available, they can be reused. If not, then the OS will create them as necessary.

Khi chúng ta tạo một queue, hdh sẽ có khả năng sẽ tạo và gán một hoặc nhiều threads cho queue.

Nếu có một thread đang có sẵn thì nó sẽ được tái sử dụng, nếu không thì hdh sẽ tạo ra chúng nếu cần thiết.

=> Dispatch Queue: Sẽ tự động quản lý (Tạo hoặc tái sử dụng) các threads giúp chúng ta.

To perform with UI, you must perform in main thread. So you can use DispatchQueue.main
Another method, apple made it available is: DispatchQueue.global(qof: .default)

### Quality of Service (QoS)
With serial queues everything run serial, wherein each task must complete before next task is able to start. 

But when using with a concurrent dispatch queue, you'll need to tell iOS how important the tasks are that get sent to the queue. 
Higher-priority work has to be performed faster, likely taking more sytem resources to complete and requiring more energy than lower-priority work.

**Kind of QoS:**

Primary QoS classes:
- `.userInteractive`: This represents tasks that must complete immediately in order to provide a nice user experience. 
Những tính toán về UI, animations, hoặc bất cứ thứ phải hoàn thành ngay lập tức để mang lại trải nghiệm người tốt cho người dùng.
- `.userInitiated`: Task must complete immediately, but can be done asynchronous, should take a few seconds or less to complete
- .utility: Tasks that would typically include a process indicator such as long-runnning computations, I/O, networking or continous data feeds. Tasks can take a few seconds to few minutes in this queue.
- `.background`: It’s useful for work that takes significant time, such as minutes or hours. Example: synchronizing, and backups

Special QoS classes: (In most cases, you won’t be exposed to these classes, but there is still value in knowing they exist.)
- `.default`: fall between .userInitiated and .utility. It's not intended to be used by developer to classify work
- `.unspecify`: exists to support legacy APIs that may opt the thread out of a QoS.

# Create a DispatchQueue
* DispatchQueue.main: Is's a serial queue that's reponsible for your UI.
* DispatchQueue.global(qos: .default): Create a concurrent queue with quality of sevice
* DispatchQueue(label: String, qos: DispatchQoS, attributes: DispatchQueue.Attributes, autoreleaseFrequency: DispatchQueue.AutoreleaseFrequency, target: DispatchQueue?)
    * label: Unique value for identification purposes
    * qos: quality of service. Priority the work
    * attributes: `.concurrency` executes task on concurrent. If omit it, this queue is serial 
# Submit work to DispatchQueue
### Submit block code to DispatchQueue
``` swift
DispatchQueue.main.async {
    print("This is a example")
}
```
### DispatchWorkItem

DispatchWorkItem is a class that provides an actual object to hold the code you wish to submit to a queue.

For example:
``` swift
DispatchQueue.main.async {
    print("This is a example")
}
```
Would work exactly like this piece of code:
``` swift
let queue = DispatchQueue.main
let workItem = DispatchWorkItem {
    print("This is a example")
}
queue.async(execute: workItem)
```
**DispatchWorkItem can be cancel**
If you have a need to cancel the task beforce, or during, execution.
You call `cancel()`, actions will performed:
- If task has not yet started, it'll be removed. And `isCancelled` is true
- If the task is currently executing, **won't stop task executing**, and set `isCancelled` is true
**Poor man's dependencies**
Notice when DispatchWorkItem completed, in explicitly specify queue
``` swift
let queue = DispatchQueue(label: "queue")
let backgroundWorkItem = DispatchWorkItem {
    print("Download data")
}
let updateUIWorkItem = DispatchWorkItem {
    print("Update to UI")
}
backgroundWorkItem.notify(queue: DispatchQueue.main,
                          execute: updateUIWorkItem)
queue.async(execute: backgroundWorkItem)
backgroundWorkItem.cancel()
```