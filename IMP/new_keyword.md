# `new` Keyword

## Definition

- The `new` keyword is used to **dynamically allocate memory** at runtime. 
- It creates an object or variable on the **heap memory** and returns its address.

---

## Syntax

### Object Creation

```cpp
Student* s1 = new Student();
```

### Variable Creation

```cpp
int* num = new int;
```

### Array Creation

```cpp
int* arr = new int[5];
```

---

## Why Use `new`?

`new` is used when:

- Memory size is known only at runtime.
- Objects need to exist beyond the current function scope.
- Building dynamic data structures such as:
  - Linked Lists
  - Trees
  - Graphs
  - Dynamic Arrays

---

## Without `new`

```cpp
Student s1;
```

### Memory

```text
Stack
┌─────┐
│ s1  │
└─────┘
```

- Created on the stack.
- Automatically destroyed when it goes out of scope.

---

## With `new`

```cpp
Student* s1 = new Student();
```

### Memory

```text
Stack                     Heap
┌─────────┐               ┌────────────┐
│ s1 ---- │ ----------->  │ Student Obj│
└─────────┘               └────────────┘
```

- Object is stored on the heap.
- Pointer stores its address.

---

## Constructor and `new`

```cpp
Student* s1 = new Student("John");
```

### Steps

```text
Allocate Memory
      ↓
Call Constructor
      ↓
Initialize Object
      ↓
Return Address
```

---

## Accessing Object Members

### Using Pointer

```cpp
s1->name = "John";
```

Equivalent to:

```cpp
(*s1).name = "John";
```

---

## Deallocating Memory

Memory allocated with `new` should be released using `delete`.

```cpp
Student* s1 = new Student();

delete s1;
```

---

## Memory Leak

If memory allocated by `new` is not released:

```cpp
Student* s1 = new Student();
```

and `delete` is never called,

the memory remains occupied even after it is no longer needed.

This is called a **Memory Leak**.

---

## Dynamic Array Example

```cpp
int* arr = new int[5];
```

### Memory

```text
Heap
┌───┬───┬───┬───┬───┐
│   │   │   │   │   │
└───┴───┴───┴───┴───┘
```

Delete using:

```cpp
delete[] arr;
```

---

## Python Equivalent

Python does not use the `new` keyword directly.

```python
s1 = Student()
```

Internally Python performs:

```text
__new__()
    ↓
__init__()
```

### `__new__()`

- Creates the object.
- Allocates memory.

### `__init__()`

- Initializes the object.

---

## C++ vs Python

| Feature | C++ `new` | Python |
|----------|-----------|---------|
| Explicit Memory Allocation | Yes | No |
| Heap Allocation | Yes | Automatic |
| Returns Address | Yes | Internal |
| Manual Memory Management | Yes | No |
| Uses `delete` | Yes | No |
| Garbage Collection | No | Yes |

---

## Real-Life Analogy

Imagine renting a room.

### Stack Allocation

```text
Temporary Hotel Room
Leave Building
Room Removed Automatically
```

### Heap Allocation (`new`)

```text
Rented Apartment
Stays Until You Cancel It
```

`delete` is the cancellation step.

---

## Exam Definition

**The `new` keyword is used to dynamically allocate memory on the heap at runtime. It creates an object or variable, calls its constructor (for objects), and returns the memory address of the allocated space.**