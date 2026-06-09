# Creating a Linked List in Java

## Definition

A **Linked List** is a linear data structure where elements (nodes) are connected through references.

Each node contains:

1. Data
2. Reference to the next node

```text
┌──────┬──────┐
│ Data │ Next │
└──────┴──────┘
```

---

## Step 1: Create a Node Class

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```

### Explanation

- `data` stores the value.
- `next` stores a reference to the next node.
- `null` means there is no next node.

---

## Node Structure

```text
┌────┬──────┐
│ 10 │ null │
└────┴──────┘
```

---

## Step 2: Create Nodes

```java
Node n1 = new Node(10);
Node n2 = new Node(20);
Node n3 = new Node(30);
```

Memory:

```text
n1 → [10 | null]
n2 → [20 | null]
n3 → [30 | null]
```

---

## Step 3: Connect Nodes

```java
n1.next = n2;
n2.next = n3;
```

Result:

```text
[10] → [20] → [30] → null
```

---

## Step 4: Create Head

The first node is called the **head**.

```java
Node head = n1;
```

Visualization:

```text
head
 ↓
10 → 20 → 30 → null
```

---

## Complete Program

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

public class Main {
    public static void main(String[] args) {

        Node n1 = new Node(10);
        Node n2 = new Node(20);
        Node n3 = new Node(30);

        n1.next = n2;
        n2.next = n3;

        Node head = n1;
    }
}
```

---

## Traversing the Linked List

To visit every node:

```java
Node current = head;

while (current != null) {
    System.out.print(current.data + " -> ");
    current = current.next;
}

System.out.println("null");
```

Output:

```text
10 -> 20 -> 30 -> null
```

---

## Traversal Flow

```mermaid
flowchart LR
    Head --> N1[10]
    N1 --> N2[20]
    N2 --> N3[30]
    N3 --> Null[null]
```

---

## Creating a LinkedList Class

Instead of managing only nodes, we usually create a LinkedList class.

```java
class LinkedList {
    Node head;

    LinkedList() {
        head = null;
    }
}
```

Create a linked list:

```java
LinkedList list = new LinkedList();
```

Current state:

```text
head → null
```

---

## Full Structure

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class LinkedList {
    Node head;

    LinkedList() {
        head = null;
    }
}
```

---

## Important Terms

| Term | Meaning |
|--------|---------|
| Node | Stores data and next reference |
| Head | First node of the linked list |
| Next | Reference to the next node |
| null | End of the linked list |
| Traversal | Visiting all nodes |

---

## Example Representation

```text
head
 ↓
┌────┬────┐    ┌────┬────┐    ┌────┬──────┐
│ 10 │  •─┼──► │ 20 │  •─┼──► │ 30 │ null │
└────┴────┘    └────┴────┘    └────┴──────┘
```

---

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Access | O(n) |
| Search | O(n) |
| Traversal | O(n) |
| Insert at Beginning | O(1) |

---

## Java vs C++ vs Python

| Feature | Java | C++ | Python |
|----------|-------|-------|---------|
| Null Value | `null` | `nullptr` | `None` |
| Memory Management | Garbage Collector | Manual (`delete`) | Garbage Collector |
| Node Creation | `new Node()` | `new Node()` | `Node()` |
| Pointer Syntax | Hidden | Explicit (`*`, `->`) | Hidden |

---

## Interview / Exam Definition

**A Linked List in Java is a dynamic linear data structure consisting of nodes, where each node contains data and a reference to the next node. The first node is accessed through a head reference, and nodes are connected using object references.**