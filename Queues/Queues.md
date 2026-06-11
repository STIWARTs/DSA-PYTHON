# Queue Data Structure

## Definition

A **Queue** is a linear data structure that follows the **FIFO principle**:

> **FIFO = First In, First Out**

The element inserted first is removed first.

---

## Real Life Example

- People standing in a ticket line
- Printer job scheduling
- CPU task scheduling
- Customer service systems

---

## Queue Structure 

```text
(HEAD)                            (TAIL)
 ↓                                  ↓
Front                             Rear
 ↓                                 ↓
[10] ← [20] ← [30] ← [40] ← [50]
```

- `Insertion happens at the **Rear**`
- `Deletion happens at the **Front**`

---

## FIFO Working

### Enqueue 10  - insertion at rear


```text
Front Rear
 ↓     ↓
[10]
```

---

### Enqueue 20

```text
Front     Rear
 ↓         ↓
[10] [20]
```

---

### Enqueue 30

```text
Front          Rear
 ↓              ↓
[10] [20] [30]
```

---

### Dequeue - Deletion from front



```text
Removed: 10

Front     Rear
 ↓         ↓
[20] [30]
```

---

## Basic Operations

| Operation | Description |
|-----------|------------|
| `enqueue()` | `Insert element at rear` |
| `dequeue()` | `Remove element from front` |
| front() | View first element |
| rear() | View last element |
| is_empty() | Check if queue is empty |
| size() | Number of elements |

---

## Queue Using Python List

```python
queue = []

# Enqueue
queue.append(10)
queue.append(20)
queue.append(30)

print(queue)

# Dequeue
queue.pop(0)

print(queue)
```

Output:

```text
[10, 20, 30]
[20, 30]
```

---

## Queue Using Collections

```python
from collections import deque

queue = deque()

queue.append(10)
queue.append(20)
queue.append(30)

print(queue)

queue.popleft()

print(queue)
```

Output:

```text
deque([10, 20, 30])
deque([20, 30])
```

---

## Queue Using Class

```python
class Queue:
    def __init__(self):
        self.queue = []

    def enqueue(self, data):
        self.queue.append(data)

    def dequeue(self):
        if not self.is_empty():
            return self.queue.pop(0)

    def front(self):
        return self.queue[0]

    def rear(self):
        return self.queue[-1]

    def is_empty(self):
        return len(self.queue) == 0

    def size(self):
        return len(self.queue)

    def display(self):
        print(self.queue)
```

---

## Example

```python
q = Queue()

q.enqueue(10)
q.enqueue(20)
q.enqueue(30)

q.display()

print("Front:", q.front())
print("Rear :", q.rear())

q.dequeue()

q.display()
```

Output:

```text
[10, 20, 30]
Front: 10
Rear : 30
[20, 30]
```

---

## Queue Using Linked List

```text
Front                Rear
 ↓                    ↓
10 → 20 → 30 → 40 → None
```

### Enqueue

Insert at Rear.

### Dequeue

Remove from Front.

---

## Time Complexity

| Operation | Array Queue | Linked List Queue |
|------------|------------|-------------------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(n) | O(1) |
| Front | O(1) | O(1) |
| Rear | O(1) | O(1) |

---

## Advantages

- Maintains order of elements.
- Efficient scheduling mechanism.
- Easy implementation.
- Used extensively in operating systems.

---

## Disadvantages

- Limited flexibility compared to other structures.
- Array implementation may waste memory.
- Dequeue from Python list is O(n).

---

## Applications

### Operating Systems

```text
CPU Scheduling
Process Scheduling
```

### Networking

```text
Packet Routing
```

### Printing

```text
Print Queue
```

### Graph Algorithms

```text
Breadth First Search (BFS)
```

### Simulation Systems

```text
Waiting Lines
```

---

## Queue vs Stack

| Feature | Queue | Stack |
|----------|--------|--------|
| Principle | FIFO | LIFO |
| Insert | Rear | Top |
| Delete | Front | Top |
| Example | Ticket Queue | Stack of Plates |

---

## Visualization

```text
QUEUE (FIFO)

Enqueue:
10 → 20 → 30 → 40

Dequeue:
10 removed first
```

```text
Front                     Rear
 ↓                         ↓
10 → 20 → 30 → 40 → None
```

---

## Interview Definition

**A Queue is a linear data structure that follows the FIFO (First In First Out) principle, where insertion occurs at the rear and deletion occurs at the front.**