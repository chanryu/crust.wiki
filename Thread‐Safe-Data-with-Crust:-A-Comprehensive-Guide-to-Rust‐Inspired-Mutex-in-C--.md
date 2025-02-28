## Introduction

The Crust Mutex Library provides thread-safe containers through a simple and intuitive interface, modeled after Rust's `std::sync::Mutex`. It brings Rust's safety-first approach to concurrent programming into C++, allowing you to protect data with various mutex types while maintaining a clean, modern C++ API. Like Rust's implementation, this library focuses on preventing data races by design, ensuring that accessing protected data always requires acquiring a lock first. This tutorial will walk you through the features and usage patterns of the library.

## Table of Contents

1. [Basic Concepts](#basic-concepts)
2. [Getting Started](#getting-started)
3. [Basic Mutex Operations](#basic-mutex-operations)
4. [Working with Shared Mutexes](#working-with-shared-mutexes)
5. [Managing Multiple Mutexes](#managing-multiple-mutexes)
6. [Specialized Mutex Types](#specialized-mutex-types)
7. [Best Practices](#best-practices)
8. [Advanced Usage](#advanced-usage)
9. [Performance Considerations](#performance-considerations)
10. [Thread Safety Guarantees](#thread-safety-guarantees)

## Basic Concepts

The Crust Mutex Library is designed around the following key concepts:

- **Protected Data**: Your data is encapsulated and protected from concurrent access.
- **RAII Lock Guards**: Resource Acquisition Is Initialization (RAII) ensures locks are always released.
- **Flexible Mutex Types**: Compatible with standard mutex types like `std::mutex`, `std::shared_mutex`, etc.
- **Modern C++ Interface**: Leverages C++20 concepts, SFINAE, and other modern C++ features.

The core class is `crust::Mutex<T, M>`, which wraps data of type `T` protected by a mutex of type `M`.

## Getting Started

### Basic Usage

```cpp
#include "crust.hpp"
#include <iostream>
#include <string>

int main() {
    // Create a mutex-protected string
    crust::Mutex<std::string> protected_string("Hello, World!");
    
    // Access the string safely
    {
        auto guard = protected_string.lock();
        std::cout << *guard << std::endl;  // Prints "Hello, World!"
        
        // Modify the string safely
        *guard += " Updated!";
    } // Lock is automatically released here
    
    // Access again to see the changes
    {
        auto guard = protected_string.lock();
        std::cout << *guard << std::endl;  // Prints "Hello, World! Updated!"
    }
    
    return 0;
}
```

## Basic Mutex Operations

### Creating Mutex-Protected Data

You can create mutex-protected data in several ways:

```cpp
// Default construction
crust::Mutex<int> default_int;  // Value-initializes the int to 0

// Direct initialization
crust::Mutex<int> forty_two(42);

// Using a temporary
crust::Mutex<std::vector<int>> vec(std::vector<int>{1, 2, 3, 4, 5});

// In-place construction
crust::Mutex<std::pair<int, std::string>> pair(1, "one");
```

### Accessing Protected Data

To access the protected data, you need to acquire a lock using the `lock()` method:

```cpp
crust::Mutex<int> counter(0);

// Method 1: Using lock guard
{
    auto guard = counter.lock();
    *guard += 1;  // Increment the counter
    
    // Use -> operator for member access
    std::cout << "Count: " << *guard << std::endl;
}

// Method 2: Using callback approach
counter.lock([](int& value) {
    value += 1;
    std::cout << "Count: " << value << std::endl;
    return value;  // Optional return value
});
```

The callback approach is often more concise and can return a value derived from the protected data.

## Working with Shared Mutexes

The library supports shared mutexes through the `SharedMutex` type alias and `lock_shared()` method:

```cpp
crust::SharedMutex<std::string> shared_data("Read-only data");

// Multiple threads can read simultaneously
{
    auto reader = shared_data.lock_shared();
    std::cout << "Reading: " << *reader << std::endl;
    
    // Cannot modify with a shared lock:
    // *reader = "Modified";  // ERROR: reader is const
}

// Only one thread can write at a time
{
    auto writer = shared_data.lock();
    *writer = "Modified data";  // OK: exclusive lock allows modification
}
```

You can also use the callback pattern with shared locks:

```cpp
shared_data.lock_shared([](const std::string& data) {
    return data.size();  // Return the string length
});
```

## Managing Multiple Mutexes

When you need to lock multiple mutexes simultaneously, use the `scoped_lock` or `with_scoped_lock` helpers to avoid deadlocks:

```cpp
crust::Mutex<int> balance1(1000);
crust::Mutex<int> balance2(500);

// Transfer money between accounts
void transfer(int amount) {
    // Lock both mutexes at once to prevent deadlocks
    auto guard = crust::scoped_lock(balance1, balance2);
    
    if (guard.get<0>() >= amount) {
        guard.get<0>() -= amount;
        guard.get<1>() += amount;
        std::cout << "Transfer successful" << std::endl;
    } else {
        std::cout << "Insufficient funds" << std::endl;
    }
}
```

The callback version is even cleaner:

```cpp
void transfer(int amount) {
    crust::with_scoped_lock(
        [amount](int& from, int& to) {
            if (from >= amount) {
                from -= amount;
                to += amount;
                return true;  // Success
            }
            return false;  // Failure
        },
        balance1, balance2
    );
}
```

## Specialized Mutex Types

The library provides convenient aliases for common mutex types:

```cpp
// Regular mutex (default)
crust::Mutex<int> regular_mutex(0);

// Recursive mutex (can be locked multiple times by the same thread)
crust::RecursiveMutex<int> recursive_mutex(0);

// Shared mutex (reader-writer lock)
crust::SharedMutex<int> shared_mutex(0);
```

You can also use your own mutex types as long as they meet the `Lockable` or `SharedLockable` concept requirements.

## Best Practices

1. **Keep Lock Durations Short**: Minimize the time you hold locks to reduce contention.

```cpp
// Bad: Holding lock during potentially slow operation
mutex.lock([](auto& data) {
    data.value = slow_computation();  // Lock held during this entire call
});

// Good: Only lock when necessary
auto result = slow_computation();
mutex.lock([result](auto& data) {
    data.value = result;  // Lock held only for the assignment
});
```

2. **Avoid Nested Locks**: Use `scoped_lock` instead of acquiring locks one by one.

```cpp
// Bad: Potential deadlock
{
    auto guard1 = mutex1.lock();
    auto guard2 = mutex2.lock();  // Deadlock if another thread locks in opposite order
}

// Good: Atomic acquisition
{
    auto guard = crust::scoped_lock(mutex1, mutex2);
}
```

3. **Prefer the Callback Pattern**: It's more concise and less error-prone.

```cpp
// Good: Callback pattern
mutex.lock([](auto& data) {
    data.process();
});

// Less ideal: Manual lock management
{
    auto guard = mutex.lock();
    guard->process();
}
```

## Advanced Usage

### Custom Mutex Types

You can use your own mutex types as long as they satisfy the `Lockable` or `SharedLockable` concepts:

```cpp
class MyCustomMutex {
public:
    void lock() { /* implementation */ }
    void unlock() { /* implementation */ }
    
    // Optional for SharedLockable support
    void lock_shared() { /* implementation */ }
    void unlock_shared() { /* implementation */ }
};

// Use your custom mutex
crust::Mutex<int, MyCustomMutex> custom_protected_int(42);
```

### Combining with Other Synchronization Primitives

The Mutex library can be combined with other synchronization primitives:

```cpp
#include <condition_variable>

crust::Mutex<std::queue<int>> task_queue;
std::condition_variable cv;
std::mutex cv_mutex;

// Producer
void add_task(int task) {
    task_queue.lock([&](auto& queue) {
        queue.push(task);
    });
    
    // Notify one waiting consumer
    cv.notify_one();
}

// Consumer
void process_tasks() {
    while (true) {
        std::unique_lock<std::mutex> lock(cv_mutex);
        cv.wait(lock, [&] {
            return task_queue.lock([](auto& queue) {
                return !queue.empty();
            });
        });
        
        // Get and process task
        int task = task_queue.lock([](auto& queue) {
            int t = queue.front();
            queue.pop();
            return t;
        });
        
        // Process the task...
    }
}
```

## Performance Considerations

The Crust Mutex Library is designed to be lightweight, but there are still some performance considerations:

1. **Lock Contention**: Frequent locking of the same mutex from multiple threads can cause contention.
2. **Lock Granularity**: Consider using multiple fine-grained mutexes instead of a single coarse-grained one.
3. **Lock Elision**: For read-only operations, prefer shared locks over exclusive locks when using `SharedMutex`.

Example of improving granularity:

```cpp
// Coarse-grained (single mutex for entire data structure)
crust::Mutex<std::map<int, std::string>> coarse_map;

// Fine-grained (mutex per entry)
std::map<int, crust::Mutex<std::string>> fine_map;
```

## Thread Safety Guarantees

The Crust Mutex Library provides the following thread safety guarantees:

1. **Access Safety**: Accessing protected data through lock guards is thread-safe.
2. **Mutex Operations**: Lock operations are atomic and provide the same guarantees as the underlying mutex.
3. **RAII**: Lock guards ensure proper release of locks, even in the presence of exceptions.

Example with exception safety:

```cpp
crust::Mutex<int> counter(0);

try {
    auto guard = counter.lock();
    *guard += 1;
    throw std::runtime_error("Something went wrong");
    // The lock is automatically released even if an exception is thrown
} catch (const std::exception& e) {
    std::cerr << "Caught exception: " << e.what() << std::endl;
}

// Lock can still be acquired after the exception
counter.lock([](int& value) {
    std::cout << "Counter: " << value << std::endl;
});
```

## Conclusion

The Crust Mutex Library provides a clean, modern interface for thread-safe access to shared data. By using RAII principles and a callback-based API, it helps you write thread-safe code that is both correct and readable.

By following the best practices outlined in this tutorial, you can avoid common concurrency pitfalls like deadlocks, data races, and performance bottlenecks.