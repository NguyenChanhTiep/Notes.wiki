# What is serial (Tuần tự)
Các công việc được thực thi một cách tuần tự, công việc này hoàn thành thì công việc khác mới được thực thi, và cứ thế.

# What is concurrency? (Đồng thời)
Concurrency means executing multiple tasks at the same time but not necessarily simultaneously

Xử lý concurrency (đồng thời) nghĩa là có khả năng giải quyết nhiều công việc một lúc (một khoảng thời gian), và những công việc đó không nhất thiết phải xảy ra tại cùng một thời điểm.

VD: Có một thử thách yêu cầu bạn vừa ăn một chiếc bánh to vừa hát cả một bài hát.
Thì trong một thời điểm bạn chỉ có thể làm một công việc là ăn hoặc hát, sau đó chuyển qua công việc kia, cho đến khi hoàn thành.

# What is parallelism? (Song song)
Parallelism means executing multiple tasks at the simultaneously

Xử lý nhiều công việc tại cũng một thời điểm.

VD: Lần này mình đi cũng một người bạn, và mình có thể chơi team.
Mình có thể sẽ ăn và để bạn mình hát (vì cô ấy hát hay hơn và mình ăn nhanh hơn). 
Vì vậy, lần này, hai tác vụ thực sự được thực hiện cùng một thời điểm và nó được gọi là song song.

# Synchronous & Asynchronous (Đồng bộ và bất đồng bộ)
### Synchronous (Đồng bộ)
When running a task synchronous, app will wait and block current thread until execution finishes

Khi chạy synchronous một công việc thì thread gọi sync sẽ đợi cho đến khi công việc này hoàn thành, thì mới thực thi dòng code tiếp theo.

### Asynchronous (Bất đồng bộ)
When running a task asynchronous, it'll start, but return execution to app immediately (Not wait task finished)

Khi chạy asynchronous một công việc, thread gọi async sẽ không đợi đến khi công việc này hoàn thành, và nó sẽ tiếp tục thực thi dòng code tiếp theo.

# Asynchronous doesn’t mean concurrent
- We can actual able to submit asynchronous task to either serial queues or a concurrent queue.
- Being synchronous or asynchronous simply identifies whether or not the queue on which you’re running the task must wait for the task to complete before it can spawn the next task.

- Ta có thể submit chạy một async task trong một serial queue và ngược lại, việc sử dụng sync/async không liên quan tới công việc được chạy serial hay concurrent
- Synchronous/Asynchronous nó chỉ xác định là có đợi công việc hoàn thì hay không để tiếp tục dòng code tiếp theo.