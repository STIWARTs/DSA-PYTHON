# Linked List

## Definition

-   A **Linked List** is a linear data structure 
-   elements (called nodes) are stored in non-contiguous memory locations. 
-   Each node contains:


        1. Data
        2. Address (Pointer) to the next node

> Each node is an object too

> Unlike arrays, linked list elements are not stored in consecutive memory locations.

     ADV than Array 
        -   1.For write operation (insertion & deletion)
        -     array requires shifting which takes time - O(n) ~ linear
        -     In linkeed List write operation - O(1) ~ const
        -   2.Memory saves no wastage
        -   3.Using can creates more Data Structures, LIKE: Doubly, Circular, Stacks, Queues
    DIS than Array
        -     Read(searching) requires - O(n) ~ Linear
        -     In array use formula access with index ~ Constant 

`Array - Read Heavy`

`Linked List - Write Heavy`

## Linked List vs Array

| Feature | Array | Linked List |
|----------|--------|-------------|
| Memory | Contiguous | Non-Contiguous |
| Size | Fixed | Dynamic |
| Access | O(1) | O(n) |
| Insertion | O(n) | O(1) at beginning |
| Deletion | O(n) | O(1) at beginning |
| Extra Memory | No | Pointer Required |

---

## Structure of a Node

```text
┌──────┬───────┐
│ Data │ Next  │
└──────┴───────┘
```

Example:

```text
┌────┬────┐    ┌────┬────┐    ┌────┬──────┐
│ 10 │  •─┼──► │ 20 │  •─┼──► │ 30 │ NULL │
└────┴────┘    └────┴────┘    └────┴──────┘
```

---

## Types of Linked Lists

### 1. Singly Linked List

Each node points to the next node only.

```text
10 → 20 → 30 → NULL
```


### 2. Doubly Linked List

Each node has two pointers:

```text
NULL ← 10 ⇄ 20 ⇄ 30 → NULL
```

Node Structure:

```cpp
prev | data | next
```


### 3. Circular Linked List

Last node points back to the first node.

```text
10 → 20 → 30
↑          ↓
└──────────┘
```

---

## Advantages

- Dynamic size.
- Efficient insertion and deletion.
- No need for contiguous memory.
- Memory allocated as needed.

---

## Disadvantages

- Extra memory required for pointers.
- Sequential access only.
- Searching is slower than arrays.
- More complex implementation.

---

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Access | O(n) |
| Search | O(n) |
| Insert at Beginning | O(1) |
| Insert at End | O(n) |
| Delete at Beginning | O(1) |
| Delete at End | O(n) |


## Applications

- Implementing Stacks
- Implementing Queues
- Graph Representation
- Hash Tables
- Dynamic Memory Allocation
- Music Playlists
- Browser History

---

**In Python, a linked list is commonly implemented using a Node class and a head reference pointing to the first node.**

## Step 1: Create a Node Class

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

## Node Structure

```text
┌────┬──────┐
│ 10 │ None │
└────┴──────┘
```

## Step 2: Create Nodes

```python
n1 = Node(10)
n2 = Node(20)
n3 = Node(30)
```
---

## Step 3: Connect Nodes

```python
n1.next = n2
n2.next = n3
```

Result:

```text
[10] → [20] → [30] → None
```

---

## Step 4: Create Head

The first node is called the **head**.

```python
head = n1
```

Visualization:

```text
head
 ↓
10 → 20 → 30 → None
```

---

## Complete Program

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Create nodes
n1 = Node(10)
n2 = Node(20)
n3 = Node(30)

# Connect nodes
n1.next = n2
n2.next = n3

# Head node
head = n1
```

---

## Traversing the Linked List

To visit every node:

```python
current = head

while current:
    print(current.data, end=" -> ")
    current = current.next

print("None")
```

Output:

```text
10 -> 20 -> 30 -> None
```

---

## Traversal Flow

```mermaid
flowchart LR
    Head --> N1[10]
    N1 --> N2[20]
    N2 --> N3[30]
    N3 --> Null[None]
```

---

## Creating a LinkedList Class

Instead of storing only nodes, we usually create a LinkedList class.

```python
class LinkedList:
    def __init__(self):
        self.head = None
```

Create a linked list:

```python
ll = LinkedList()
```

Current state:

```text
head → None
```

---

## Full Structure

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None


class LinkedList:
    def __init__(self):
        self.head = None
```

---

## Important Terms

| Term | Meaning |
|--------|---------|
| Node | Stores data and next reference |
| Head | First node of the linked list |
| Next | Reference to the next node |
| None | End of the linked list |
| Traversal | Visiting all nodes |

---

## Example Representation

```text
head
 ↓
┌────┬────┐    ┌────┬────┐    ┌────┬──────┐
│ 10 │  •─┼──► │ 20 │  •─┼──► │ 30 │ None │
└────┴────┘    └────┴────┘    └────┴──────┘
```
