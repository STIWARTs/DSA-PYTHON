 # Stack Data Structure

## Definition

A **Stack** is a linear data structure that follows the **LIFO principle**:

> **LIFO = Last In, First Out**

The last element inserted is the first one to be removed.

---

## Real Life Example

- Stack of plates
- Undo operation in editors
- Browser history (back button)

---

## Stack Structure

```text
Top → [ 50 ]
       [ 40 ]
       [ 30 ]
       [ 20 ]
Bottom [ 10 ]
```

Only the **top element** is accessible.

---

## Basic Operations

| Operation | Description |
|-----------|------------|
| push | Insert element at top |
| pop | Remove top element |
| peek/top | View top element |
| isEmpty | Check if stack is empty |

---
`Stack can be implemented through array(in py called list) or linked list.`
## Stack Using List (Python)

```python
stack = []

stack.append(10)  # push
stack.append(20)
stack.append(30)

print(stack)  # [10, 20, 30]

stack.pop()   # removes 30
```

---

## Stack Using Class (OOP)

```python
class Stack:
    def __init__(self):
        self.stack = []

    def push(self, data):
        self.stack.append(data)

    def pop(self):
        if not self.is_empty():
            return self.stack.pop()
        return "Stack Underflow"

    def peek(self):
        return self.stack[-1] if not self.is_empty() else None

    def is_empty(self):
        return len(self.stack) == 0

    def display(self):
        print(self.stack)
```

---

## Example Usage

```python
s = Stack()

s.push(10)
s.push(20)
s.push(30)

s.display()

print("Top:", s.peek())

s.pop()

s.display()
```

---

## Output

```text
[10, 20, 30]
Top: 30
[10, 20]
```

---

## Stack Using Linked List (Concept)

```text
Top → [30] → [20] → [10] → None
```

`Insertion and deletion happen only at the **top**.`

---

## Linked List Stack (Basic Idea)

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None


class Stack:
    def __init__(self):
        self.top = None

    def push(self, data):
        new_node = Node(data)
        new_node.next = self.top
        self.top = new_node

    def pop(self):
        if self.top is None:
            return "Empty Stack"

        value = self.top.data
        self.top = self.top.next
        return value

    def peek(self):
        return self.top.data if self.top else None
```

---

## Time Complexity

| Operation | Complexity |
|-----------|------------|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |

---

## Advantages

- Simple implementation
- Fast operations (O(1))
- Used in recursion, parsing, backtracking

---

## Disadvantages

- Fixed size (if array-based)
- No random access

---

## Applications

- Expression evaluation
- Function call stack
- Undo/Redo operations
- Balanced parentheses checking

---

## Interview Definition

**A stack is a linear data structure that follows LIFO (Last In First Out) principle where insertion and deletion happen only at one end called TOP.**
```