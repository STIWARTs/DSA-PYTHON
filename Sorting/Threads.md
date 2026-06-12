# Threads in Python

## What is a Thread?

A **thread** is the smallest unit of execution within a process.

Think of a process as a running program and threads as workers inside that program. Multiple threads can run concurrently and share the same memory space.

### Example

Imagine a web browser:

- One thread loads a webpage.
- One thread plays a video.
- One thread responds to user clicks.

All these threads belong to the same browser process.

---

## Process vs Thread

| Process | Thread |
|----------|----------|
| Independent program execution | Part of a process |
| Has its own memory | Shares memory with other threads |
| More expensive to create | Less expensive to create |
| Communication is slower | Communication is faster |

---

## Why Use Threads?

Threads are useful when a program needs to perform multiple tasks at the same time.

Examples:

- Downloading files while updating the UI
- Running a server that handles multiple clients
- Sleep Sort
- Background tasks

---

## Creating a Thread in Python

```python
import threading

def task():
    print("Thread is running")

t = threading.Thread(target=task)

t.start()   # Start thread
t.join()    # Wait for thread to finish
```

Output:

```text
Thread is running
```

---

## Example: Multiple Threads

```python
import threading

def worker(num):
    print(f"Worker {num}")

for i in range(5):
    t = threading.Thread(target=worker, args=(i,))
    t.start()
```

Possible Output:

```text
Worker 0
Worker 1
Worker 2
Worker 3
Worker 4
```

Order is not guaranteed.

---

## Thread Lifecycle

```text
Created
   ↓
Ready
   ↓
Running
   ↓
Blocked/Waiting
   ↓
Terminated
```

---

## Thread Methods

| Method | Purpose |
|----------|----------|
| start() | Starts the thread |
| join() | Waits for thread to finish |
| is_alive() | Checks if thread is running |
| current_thread() | Returns current thread |

Example:

```python
import threading

def task():
    print("Running")

t = threading.Thread(target=task)

t.start()

print(t.is_alive())

t.join()

print(t.is_alive())
```

---

## Threading Example with Sleep

```python
import threading
import time

def task(name):
    print(f"{name} started")
    time.sleep(2)
    print(f"{name} finished")

t1 = threading.Thread(target=task, args=("A",))
t2 = threading.Thread(target=task, args=("B",))

t1.start()
t2.start()

t1.join()
t2.join()
```

Output:

```text
A started
B started
A finished
B finished
```

Both threads sleep simultaneously.

---

## Sleep Sort Using Threads

```python
import threading
import time

arr = [3, 1, 4, 2]

def sleep_sort(num):
    time.sleep(num)
    print(num)

for num in arr:
    threading.Thread(
        target=sleep_sort,
        args=(num,)
    ).start()
```

Output:

```text
1
2
3
4
```

Each thread sleeps for its value and prints when it wakes up.

---

## Advantages of Threads

- Faster execution for I/O-bound tasks
- Better resource utilization
- Improved responsiveness
- Easy communication through shared memory

---

## Disadvantages of Threads

- Race conditions
- Synchronization issues
- Debugging can be difficult
- Python's GIL limits true parallel execution for CPU-bound tasks

---

## Key Point

A **thread** is a lightweight execution unit inside a process. Multiple threads share the same memory and can perform tasks concurrently, making programs more responsive and efficient for I/O operations.