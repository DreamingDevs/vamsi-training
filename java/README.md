# 🚀 Core Java Mastery: 80-Day Engineering Roadmap

This repository is a structured curriculum designed to transform a Computer Science student into a production-ready Data Engineer. It covers everything from low-level JVM internals to high-level system design patterns.

### 📅 The Daily Protocol
To get the most out of this catalog, follow these rules:
1. **One Problem Per Day:** Focus on mastering the concept. Do not rush.
2. **Implement & Test:** Write a working solution in Java. Include a `main` method with at least 3 test cases (including edge cases like nulls or empty inputs).
3. **Document in Your Own Words:** In the header of your code, describe:
   - **Logic:** How the solution works.
   - **Why:** Why you chose this specific approach (e.g., why a `Stack` was better than a `List`).
   - **Complexity:** Identify the Time Complexity $O(n)$ and Space Complexity.
4. **Commit Daily:** Use this repository to build a public portfolio of your engineering growth.

---

## 📂 Phase 1: Advanced Data Structures & API Design

1. **LRU Cache Implementation**
   - **Goal:** Create a fixed-capacity Cache that discards the least recently used items first.
   - **Requirement:** Implement `get(K key)` and `put(K key, V value)`.
   - **Constraint:** Both operations must run in $O(1)$ average time. Use `LinkedHashMap` and override `removeEldestEntry`.

2. **Custom ArrayList**
   - **Goal:** Recreate a dynamic array without using any Java Collection classes.
   - **Requirement:** Use a raw `Object[]` array. Implement `add(T)`, `get(int index)`, and `remove(int index)`.
   - **Constraint:** When the array is full, create a new array double the size and copy elements (Amortized $O(1)$).

3. **Circular Queue**
   - **Goal:** Implement a Queue using a static-sized array to save memory.
   - **Requirement:** Handle the "wrap-around" logic where the `tail` pointer resets to index 0.
   - **Constraint:** Throw `OverflowException` if full and `UnderflowException` if empty.

4. **Trie (Prefix Tree)**
   - **Goal:** Efficiently store and search for strings based on prefixes.
   - **Requirement:** Implement `insert(String word)`, `search(String word)`, and `startsWith(String prefix)`.
   - **Constraint:** Each node must contain a Map or Array representing child characters.

5. **Balanced Brackets (Generic)**
   - **Goal:** Check if a string of mathematical brackets is logically valid.
   - **Requirement:** Ensure every opening bracket has a matching closing bracket in the correct order.
   - **Constraint:** Use a `Stack`. Return `false` for `([)]` and `true` for `()[{}]`.

6. **Immutable Class**
   - **Goal:** Design a class whose state cannot change after it is created.
   - **Requirement:** Include a `String`, a `Date`, and a `List<String>`.
   - **Constraint:** Perform a **Deep Copy** of the `Date` and `List` in both the constructor and getters.

7. **Singleton Pattern (Thread Safe)**
   - **Goal:** Restrict a class to exactly one instance throughout the application.
   - **Requirement:** Provide a global access point to the instance.
   - **Constraint:** Implement using the "Bill Pugh" static inner class method for thread safety without synchronization overhead.

8. **Factory Method Pattern**
   - **Goal:** Delegate object creation to subclasses or a specialized method.
   - **Requirement:** Create an interface `Parser` with a `parse()` method.
   - **Constraint:** Use a static `ParserFactory` to return a `JSONParser` or `CSVParser` based on file extension.

9. **Builder Pattern**
   - **Goal:** Simplify the creation of objects with many optional parameters.
   - **Requirement:** Create a `NetworkConfig` class with 10+ fields.
   - **Constraint:** Implement a static inner `Builder` class to allow fluent construction.

10. **Strategy Pattern**
    - **Goal:** Allow an algorithm's behavior to be selected at runtime.
    - **Requirement:** Implement a `DiscountCalculator` with different percentage strategies.
    - **Constraint:** The client code should only interact with the `DiscountStrategy` interface.

11. **Observer Pattern**
    - **Goal:** Create a one-to-many dependency between objects for state updates.
    - **Requirement:** A `WeatherStation` must notify multiple `DisplayUnits` when temperature changes.
    - **Constraint:** Observers must be able to subscribe/unsubscribe dynamically.

12. **Decorator Pattern**
    - **Requirement:** Attach additional responsibilities to an object dynamically.
    - **Requirement:** Create a `Coffee` object and add `Milk` or `Sugar` without modifying the original class.
    - **Constraint:** Use composition and inheritance to allow wrapping multiple decorators.

13. **Adapter Pattern**
    - **Goal:** Bridge two incompatible interfaces to work together.
    - **Requirement:** Convert `JSON` data from a client into a `String` expected by a legacy `Printer`.
    - **Constraint:** The client should not know the conversion logic exists.

14. **Comparator vs. Comparable**
    - **Goal:** Define multiple ways to sort a collection of objects.
    - **Requirement:** Use `Comparable` for default sorting (e.g., Price) and `Comparator` for custom sorting (e.g., Name).
    - **Constraint:** Do not modify the original class to implement the custom sorting logic.

15. **Streams: GroupingBy**
    - **Goal:** Partition data into categories using the Streams API.
    - **Requirement:** Take a `List<Employee>` and group them by `Department`.
    - **Constraint:** Calculate the average salary per department in a single pipeline.

16. **Streams: FlatMap**
    - **Goal:** Transform a stream of collections into a single stream of elements.
    - **Requirement:** Convert a `List<Order>` (where each order has multiple items) into a flat `List<String>` of items.
    - **Constraint:** Remove duplicate item names in the final list.

17. **Optional Chaining**
    - **Goal:** Eliminate `NullPointerException` through a declarative style.
    - **Requirement:** Extract a nested value (e.g., `User.Address.City.ZipCode`).
    - **Constraint:** Use `Optional.flatMap()` and `orElse()`. Zero `if (x != null)` checks allowed.

18. **Custom Annotations**
    - **Goal:** Use metadata to control application logic at runtime.
    - **Requirement:** Create an `@Authorized(role="ADMIN")` annotation for methods.
    - **Constraint:** Use Reflection to intercept method calls and throw `SecurityException` if roles mismatch.

19. **Generic Wildcards (PECS)**
    - **Goal:** Understand the limits of Generic subtyping.
    - **Requirement:** Implement a method `moveElements(List<? extends T> src, List<? super T> dest)`.
    - **Constraint:** Prove that you can only read from `src` and only write to `dest`.

20. **Functional Interfaces**
    - **Goal:** Treat logic as data using Java's built-in functional types.
    - **Requirement:** Implement a `DataProcessor` using `Predicate`, `Function`, and `Consumer`.
    - **Constraint:** Process a list of data by filtering, transforming, and printing using Lambdas.

---

## 🧠 Phase 2: JVM Internals & Memory Management

21. **Stack vs. Heap Trace**
    - **Goal:** Identify where data lives during execution.
    - **Requirement:** Write a method with primitives and objects.
    - **Constraint:** Trace the memory lifecycle and identify which items are cleaned by GC vs. which are popped from the stack.

22. **Pass-by-Value Proof**
    - **Goal:** Demonstrate that Java never passes by reference.
    - **Requirement:** Attempt to swap two objects inside a method.
    - **Constraint:** Prove the references in the calling method remain unchanged.

23. **String Pool Internals**
    - **Goal:** Understand the String Constant Pool (SCP) optimization.
    - **Requirement:** Create strings via literals and `new`.
    - **Constraint:** Use `intern()` to manually move strings to the pool and check equality with `==`.

24. **Memory Leak Simulation**
    - **Goal:** Learn how memory leaks occur in a GC environment.
    - **Requirement:** Store objects in a `static Map` and never remove them.
    - **Constraint:** Monitor memory growth using a profiler or task manager.

25. **Garbage Collection (GC) Flags**
    - **Goal:** Tune and observe the GC process.
    - **Requirement:** Generate large amounts of short-lived objects.
    - **Constraint:** Run with `-XX:+PrintGCDetails` and interpret the "Minor" vs "Full" logs.

26. **VisualVM Profiling**
    - **Goal:** Use professional tools to diagnose memory issues.
    - **Requirement:** Attach `VisualVM` to a running Java application.
    - **Constraint:** Perform a "Heap Dump" and identify the "top consumers" (objects taking the most space).

27. **ClassLoader Hierarchy**
    - **Goal:** Understand the class loading delegation model.
    - **Requirement:** Print the ClassLoaders of `String.class` and a custom `App.class`.
    - **Constraint:** Explain why `String.class` returns `null` (Bootstrap ClassLoader).

28. **Object Header Analysis (JOL)**
    - **Goal:** Understand the physical memory layout of an object.
    - **Requirement:** Use the **JOL library** to print the "Mark Word" of an object.
    - **Constraint:** Identify the memory overhead of an empty object vs an object with fields.

29. **Reflection: Bypassing Encapsulation**
    - **Goal:** Use Reflection to access hidden state.
    - **Requirement:** Modify a `private` field of a class from outside its scope.
    - **Constraint:** Use `setAccessible(true)` and explain the security implications.

30. **Dynamic Proxy**
    - **Goal:** Intercept method calls at runtime for cross-cutting concerns.
    - **Requirement:** Create an `InvocationHandler` to log method execution times.
    - **Constraint:** Use `Proxy.newProxyInstance()` to wrap an interface.

31. **Serialization Versioning**
    - **Goal:** Maintain object compatibility across different class versions.
    - **Requirement:** Serialize an object, add a field to the class, then deserialize.
    - **Constraint:** Manually define `serialVersionUID` to prevent `InvalidClassException`.

32. **Externalizable Interface**
    - **Goal:** Manually optimize the serialization process.
    - **Requirement:** Implement `Externalizable` instead of `Serializable`.
    - **Constraint:** Manually define `writeExternal` and `readExternal` to exclude specific fields.

33. **Primitive vs. Wrapper Performance**
    - **Goal:** Quantify the cost of Autoboxing.
    - **Requirement:** Perform 10 million additions using `long` vs `Long`.
    - **Constraint:** Measure and explain why the wrapper class is significantly slower.

34. **Soft vs. Weak References**
    - **Goal:** Create memory-sensitive caches.
    - **Requirement:** Use `WeakHashMap` to store metadata about objects.
    - **Constraint:** Prove that the GC reclaims entries when the key is no longer reachable.

35. **Try-With-Resources (Custom)**
    - **Goal:** Ensure resource cleanup in all scenarios.
    - **Requirement:** Create a class implementing `AutoCloseable`.
    - **Constraint:** Prove the `close()` method is called even if the `try` block throws an error.

36. **Exception Suppression**
    - **Goal:** Capture secondary exceptions that occur during cleanup.
    - **Requirement:** Throw errors in both the `try` block and `close()` method.
    - **Constraint:** Use `getSuppressed()` to access the error that occurred during closing.

37. **StackOverflowError Depth**
    - **Goal:** Understand the limits of the JVM stack.
    - **Requirement:** Write a recursive function and track the depth.
    - **Constraint:** Change the stack size using `-Xss` and observe how it affects the recursion limit.

38. **PhantomReferences**
    - **Goal:** Perform post-collection cleanup tasks.
    - **Requirement:** Use `PhantomReference` and a `ReferenceQueue`.
    - **Constraint:** Demonstrate code that triggers a cleanup task only *after* the GC has removed the object.

39. **Method Handles**
    - **Goal:** Use modern, high-performance reflection alternatives.
    - **Requirement:** Find and invoke a method using `MethodHandles.Lookup`.
    - **Constraint:** Explain why this is more type-safe than traditional `java.lang.reflect.Method`.

40. **JNI Research**
    - **Goal:** Understand how Java interacts with native OS libraries.
    - **Requirement:** Research the `native` keyword and the shared library linking process.
    - **Constraint:** Write a short doc on how to pass a Java String to a C++ function.

---

## 🧵 Phase 3: Concurrency & Parallelism

41. **Runnable vs. Callable**
    - **Goal:** Distinguish between tasks that return results and those that don't.
    - **Requirement:** Implement both to calculate the sum of an array.
    - **Constraint:** Use `Future.get()` to retrieve the `Callable` result.

42. **ExecutorService: Fixed Pool**
    - **Goal:** Manage a collection of threads efficiently.
    - **Requirement:** Run 50 tasks using a pool of 5 threads.
    - **Constraint:** Use `shutdown()` and `awaitTermination()` to ensure all tasks finish.

43. **CompletableFuture: Callbacks**
    - **Goal:** Chain asynchronous tasks without blocking.
    - **Requirement:** Fetch a user ID, then fetch their orders based on that ID.
    - **Constraint:** Use `thenApply()` or `thenCompose()`. Do not use `.get()`.

44. **Deadlock Detection**
    - **Goal:** Learn to identify and debug thread locking issues.
    - **Requirement:** Create a scenario where two threads wait for each other's locks.
    - **Constraint:** Use the `jstack` tool to confirm the deadlock location.

45. **ReentrantLock: TryLock**
    - **Goal:** Prevent threads from waiting indefinitely for a lock.
    - **Requirement:** Two threads competing for a single resource.
    - **Constraint:** If a thread cannot get the lock in 500ms, it must abandon the attempt.

46. **ReadWriteLock**
    - **Goal:** Improve performance for read-heavy shared data.
    - **Requirement:** Implement a thread-safe `Configuration` class.
    - **Constraint:** Allow multiple simultaneous readers, but only one writer.

47. **Condition Variables**
    - **Goal:** Implement fine-grained thread signaling.
    - **Requirement:** Build a `Producer-Consumer` buffer of size 2.
    - **Constraint:** Use `Condition.await()` and `signal()` to handle empty/full states.

48. **CountDownLatch**
    - **Goal:** Synchronize threads starting at a single point.
    - **Requirement:** A service must wait for 3 database connections to be ready.
    - **Constraint:** Each connection is a thread; the service waits until the latch reaches zero.

49. **CyclicBarrier**
    - **Goal:** Coordinate threads in a multi-stage process.
    - **Requirement:** 4 threads calculate parts of a matrix.
    - **Constraint:** All threads must reach a barrier before any can proceed to the next row.

50. **Semaphores**
    - **Goal:** Control access to a limited pool of resources.
    - **Requirement:** Simulate a printer room with 2 printers and 10 students.
    - **Constraint:** Use `Semaphore(2)` to manage access.

51. **AtomicInteger**
    - **Goal:** Perform lock-free thread-safe updates.
    - **Requirement:** Increment a counter from 100 concurrent threads.
    - **Constraint:** Prove that `AtomicInteger` avoids the race conditions seen with `int`.

52. **ConcurrentHashMap**
    - **Goal:** Master thread-safe collections.
    - **Requirement:** Update word counts in a map from multiple threads.
    - **Constraint:** Use `computeIfAbsent` or `merge` to ensure atomic updates.

53. **CopyOnWriteArrayList**
    - **Goal:** Safely iterate over a list being modified by other threads.
    - **Requirement:** Thread A reads the list; Thread B adds an item.
    - **Constraint:** Show that no `ConcurrentModificationException` occurs.

54. **Fork/Join Framework**
    - **Goal:** Utilize all CPU cores for divide-and-conquer tasks.
    - **Requirement:** Implement a parallel `MergeSort`.
    - **Constraint:** Use `RecursiveAction` or `RecursiveTask`.

55. **Parallel Streams**
    - **Goal:** Leverage multi-core processing with high-level abstractions.
    - **Requirement:** Process 1 million integers (filter and square them).
    - **Constraint:** Compare the performance against a sequential stream.

56. **ThreadLocal**
    - **Goal:** Isolate data to a specific thread.
    - **Requirement:** Store a `UserID` in `ThreadLocal` during a request simulation.
    - **Constraint:** Prove that the ID is inaccessible to other threads.

57. **Volatile Keyword**
    - **Goal:** Ensure variable visibility across threads.
    - **Requirement:** Thread 1 reads a flag; Thread 2 toggles it.
    - **Constraint:** Show that without `volatile`, Thread 1 may never see the update.

58. **Phaser**
    - **Goal:** Implement complex multi-phase synchronization.
    - **Requirement:** A task with 3 phases (Init, Work, Cleanup).
    - **Constraint:** Ensure all threads complete a phase before any start the next.

59. **Exchanger**
    - **Goal:** Swap data between two threads at a sync point.
    - **Requirement:** A "Producer" fills a buffer; a "Consumer" empties it.
    - **Constraint:** They must use an `Exchanger` to swap the full/empty buffers.

60. **Virtual Threads (Java 21)**
    - **Goal:** Scale to millions of concurrent tasks.
    - **Requirement:** Launch 1,000,000 tasks that block (sleep).
    - **Constraint:** Use `newVirtualThreadPerTaskExecutor` and monitor CPU/RAM.

---

## 🛠 Phase 4: Modern Java & Clean Engineering

61. **Records (Java 14)**
    - **Goal:** Define immutable data carriers with minimal code.
    - **Requirement:** Create a `Coordinate` record with `x` and `y`.
    - **Constraint:** Prove that the compiler generates `equals()`, `hashCode()`, and `toString()`.

62. **Sealed Classes (Java 17)**
    - **Goal:** Control the inheritance hierarchy.
    - **Requirement:** Define a `sealed class Operation` allowed for `Add` and `Sub`.
    - **Constraint:** Try to create an unauthorized subclass and observe the compiler error.

63. **Switch Expressions**
    - **Goal:** Use switch as an expression rather than a statement.
    - **Requirement:** Map a `Month` enum to a `Season` string.
    - **Constraint:** Use the `->` syntax and the `yield` keyword.

64. **Text Blocks**
    - **Goal:** Maintain readability for multi-line strings.
    - **Requirement:** Embed a large `SQL` query or `JSON` string in code.
    - **Constraint:** Use `"""` and explain how the incidental whitespace is handled.

65. **Pattern Matching for instanceof**
    - **Goal:** Reduce boilerplate in type-checking and casting.
    - **Requirement:** Check if an `Object` is a `String`.
    - **Constraint:** Extract the value into a variable in the same line: `if (obj instanceof String s)`.

66. **Scoped Values (Java 21)**
    - **Goal:** Provide a safer alternative to `ThreadLocal`.
    - **Requirement:** Share a "TransactionID" across a call stack.
    - **Constraint:** Ensure the value is immutable and has a defined scope.

67. **Structured Concurrency**
    - **Goal:** Manage groups of sub-tasks as a single unit of work.
    - **Requirement:** Fetch "Prices" from three different APIs simultaneously.
    - **Constraint:** If one fails, cancel the others using `StructuredTaskScope`.

68. **Var Keyword**
    - **Goal:** Use Local Variable Type Inference effectively.
    - **Requirement:** Use `var` for complex generic types.
    - **Constraint:** Explain two scenarios where `var` makes the code harder to read.

69. **HTTP Client (Async)**
    - **Goal:** Use the modern Java networking API.
    - **Requirement:** Perform an async GET request to `https://jsonplaceholder.typicode.com/posts`.
    - **Constraint:** Handle the response using a `CompletableFuture`.

70. **Modular Java (JPMS)**
    - **Goal:** Enforce strong encapsulation at the module level.
    - **Requirement:** Create two modules (`service` and `app`).
    - **Constraint:** Only `export` the necessary packages and `require` them in the app.

71. **Unit Testing (JUnit 5)**
    - **Goal:** Ensure code correctness through automated tests.
    - **Requirement:** Write tests for the `LRU Cache` (Problem 1).
    - **Constraint:** Use `@Test`, `@BeforeEach`, and `assertThrows`.

72. **Mockito: Stubbing**
    - **Goal:** Test components by mocking their dependencies.
    - **Requirement:** Mock a `Database` interface to test a `UserService`.
    - **Constraint:** Use `when(...).thenReturn(...)` to simulate DB data.

73. **Assertions**
    - **Goal:** Use Design-by-Contract to catch internal bugs.
    - **Requirement:** Add `assert` checks to a `Stack` class.
    - **Constraint:** Demonstrate how to enable/disable them using the `-ea` flag.

74. **Lombok Productivity**
    - **Goal:** Use annotation processing to reduce boilerplate.
    - **Requirement:** Apply `@Data` and `@Builder` to an `Employee` class.
    - **Constraint:** Inspect the compiled `.class` file to see the generated code.

75. **Maven/Gradle Lifecycle**
    - **Goal:** Understand the phases of a software build.
    - **Requirement:** Run `mvn clean package` on a project.
    - **Constraint:** Explain what happens during the `test` vs `install` phases.

76. **Logging (SLF4J)**
    - **Goal:** Implement industry-standard logging.
    - **Requirement:** Add `logback` to a project.
    - **Constraint:** Use different levels (`DEBUG`, `INFO`, `ERROR`) and log to a file.

77. **Static Analysis (SonarLint)**
    - **Goal:** Automatically detect code smells and vulnerabilities.
    - **Requirement:** Run a static analysis tool on your solution for Phase 1.
    - **Constraint:** Fix at least three "Major" issues identified by the tool.

78. **JMH Benchmarking**
    - **Goal:** Conduct scientifically valid performance benchmarks.
    - **Requirement:** Benchmark `StringBuilder` vs `String` concatenation.
    - **Constraint:** Report results in operations per second.

79. **Dockerizing a JAR**
    - **Goal:** Package a Java app for any environment.
    - **Requirement:** Create a `Dockerfile` for a simple console app.
    - **Constraint:** Use a multi-stage build to keep the final image small.

80. **Shell Script Runner**
    - **Goal:** Automate the build-test-run cycle.
    - **Requirement:** Write a `.sh` script that compiles code and runs all JUnit tests.
    - **Constraint:** The script must exit with an error code if any test fails.
