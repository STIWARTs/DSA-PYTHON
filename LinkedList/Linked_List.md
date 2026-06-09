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

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Access | O(n) |
| Search | O(n) |
| Insert at Beginning | O(1) |
| Insert at End | O(n) |
| Delete at Beginning | O(1) |
| Delete at End | O(n) |

---

## Applications

- Implementing Stacks
- Implementing Queues
- Graph Representation
- Hash Tables
- Dynamic Memory Allocation
- Music Playlists
- Browser History