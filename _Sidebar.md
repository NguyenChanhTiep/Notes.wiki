# Test-Driven Development

# I. [What is Test-Driven Development](What-is-TDD-(Test-Driven-Development)%3F)
 - What is TDD? (Phát triển hướng kiểm thử)
# II. [TDD cycle](TDD-Cycle)
- Red
- Green
- Refactor
- Repeat
# III. [Begin TDD](Beginning-TDD)
 Begin TDD
 - Test name:
 - SUT? System under test
 - Given, when, then
 - setUp(), tearDown()

 TDD Test Expressions

 TDD Test Expectitions

# III. [Dependency Injection & Mock](Dependency-Injection-&-Mock)
- What is test double?
- Variants of test double:
    - Dummy
    - Fake
    - Stubs
    - Mock

***
# Concurrency

# I. [Begin Concurreny](Begin-Concurreny)
 - What is serial (Tuần tự)
 - What is concurrency? (Đồng thời)
 - What is parallelism? (Song song)
 - Synchronous & Asynchronous (Đồng bộ và bất đồng bộ)
 - Asynchronous doesn’t mean concurrent
## II. [Threads & Queues In Grand Central Dispatch](Threads-&-Queues-In-Grand-Central-Dispatch)
 - Threads & Queues
 - Create a DispatchQueue
 - Submit work to DispatchQueue
## III. [DispatchGroup & DispatchSemaphores](DispatchGroup-&-DispatchSemaphores)
## IV. [Concurrency Problems](Concurrency-Problems)
 - Race conditions
 - Deadlock
 - Priority inversion
## V. [Operations](Operations)
 - Operation states (read-only)
 - Run a Operation
 - BlockOperation
 - Subclassing operation
 - Operation Queues
 - Asynchronous Operations
 - Operation Dependencies
 - When to use GCD vs NSOperation