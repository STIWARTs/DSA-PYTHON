# Data Structure 
    A Way to Store and Organize data Efficiently

### Need?? Eg - `Sovle difficult problem efficienlty`
     -  Building OS feature ~ file browser

        Can solve using loops | recuression - inefficient

        Solve using tree - efficiently

    -   Social Media Network Suggestion Friend

        Solve using Graph - efficiently

    -   Browser go back option

        Solve using Stack(LIFO) - efficiently

    -   Text Editor Undo Redo feature

        Solve using Stack - efficiently

## Linear Vs Non Linear

```mermaid
graph TD
    A[Data Structures]

    A --> B[Linear]
    A --> C[Non-Linear Data Structures]

    B --> D[Array]
    B --> E[Linked List]
    B --> F[Stack]
    B --> G[Queue]
    B --> H[hash]

    C --> I[Tree]
    C --> J[Graph]

    I --> K[Binary Tree]
    I --> L[BST]
    I --> M[Heap]

    J --> N[Directed Graph]
    J --> O[Undirected Graph]
```
---

* Read Heavy application - USE ARRAY
* Write Heavy application - USE LINKED LIST


----
----


# Built-in vs User-Defined Data Structures

## Built-in Data Structures

Built-in data structures are provided directly by the programming language.

Python already contains implementations for these structures.

### Examples

```python
list
tuple
set
dict
str
```

### Example

```python
numbers = [10, 20, 30]

student = {
    "name": "John",
    "age": 20
}

unique = {1, 2, 3}
```

### Advantages

- Easy to use
- Optimized implementation
- Less code required
- Faster development

### Disadvantages

- Limited customization
- Internal implementation is hidden

---

## User-Defined Data Structures

User-defined data structures are created by programmers using classes and objects.

They are built to solve specific problems or implement abstract data structures.

### Examples

```text
Linked List
Stack
Queue
Tree
Graph
Hash Table
Trie
Heap
```

### Example

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

```python
class LinkedList:
    def __init__(self):
        self.head = None
```

### Advantages

- Highly customizable
- Better control over memory and behavior
- Can implement specialized algorithms

### Disadvantages

- More code required
- Higher chance of bugs
- Requires maintenance

---

## Comparison Table

| Feature | Built-in DS | User-Defined DS |
|----------|------------|-----------------|
| Provided By | Programming Language | Programmer |
| Implementation | Predefined | Written by User |
| Development Time | Fast | Slower |
| Customization | Limited | High |
| Complexity | Easy | Moderate to High |
| Examples | List, Tuple, Set, Dict | Linked List, Tree, Graph |

---

## Examples in Python

### Built-in List

```python
arr = [10, 20, 30]
```

### User-Defined Linked List

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

---

## Relationship

Many user-defined data structures are implemented using built-in data structures.

Example:

```python
stack = []
```

This stack is implemented using Python's built-in list.

```python
stack.append(10)
stack.pop()
```

---

## Summary

```text
Built-in DS
│
├── List
├── Tuple
├── Set
├── Dictionary
└── String

User-Defined DS
│
├── Linked List
├── Stack
├── Queue
├── Tree
├── Graph
├── Heap
└── Trie
```

---

## Interview Definition

**Built-in data structures are predefined and provided by the programming language, whereas user-defined data structures are created by programmers to meet specific requirements and implement advanced data organization techniques.**