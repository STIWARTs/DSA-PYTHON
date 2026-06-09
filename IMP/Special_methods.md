# Python Special Methods (Dunder Methods)

## Definition

Special methods, also known as **Dunder Methods** (Double UNDERSCORE Methods), are predefined methods in Python that begin and end with double underscores (`__`).

They allow custom objects to work with Python's built-in functions and operators.

```python
__init__()
__str__()
__len__()
__add__()
__eq__()
```

---

## Why Use Special Methods?

Without special methods:

```python
class Student:
    pass

s1 = Student()
print(s1)
```

Output:

```text
<__main__.Student object at 0x1234>
```

With special methods:

```python
class Student:
    def __str__(self):
        return "Student Object"
```

Output:

```text
Student Object
```

---

# Common Special Methods

---

## 1. `__init__()`

### Purpose

Initializes an object after creation.

### Triggered By

```python
obj = ClassName()
```

### Example

```python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("John")
```

Python internally:

```python
s1.__init__("John")
```

### Use Cases

- Initialize attributes
- Set default values
- Prepare object state

---

## 2. `__str__()`

### Purpose

Controls how an object is displayed as a string.

### Triggered By

```python
print(obj)
str(obj)
```

### Example

```python
class Student:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Student({self.name})"

s1 = Student("John")
print(s1)
```

Output:

```text
Student(John)
```

Python internally:

```python
s1.__str__()
```

---

## 3. `__len__()`

### Purpose

Defines behavior for the `len()` function.

### Triggered By

```python
len(obj)
```

### Example

```python
class Team:
    def __init__(self):
        self.members = ["A", "B", "C"]

    def __len__(self):
        return len(self.members)

team = Team()

print(len(team))
```

Output:

```text
3
```

Python internally:

```python
team.__len__()
```

---

## 4. `__add__()`

### Purpose

Defines behavior of the `+` operator.

### Triggered By

```python
obj1 + obj2
```

### Example

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        return self.value + other.value

a = Number(10)
b = Number(20)

print(a + b)
```

Output:

```text
30
```

Python internally:

```python
a.__add__(b)
```

---

## 5. `__eq__()`

### Purpose

Defines behavior of `==`.

### Triggered By

```python
obj1 == obj2
```

### Example

```python
class Student:
    def __init__(self, roll):
        self.roll = roll

    def __eq__(self, other):
        return self.roll == other.roll

s1 = Student(1)
s2 = Student(1)

print(s1 == s2)
```

Output:

```text
True
```

---

## 6. `__lt__()`

### Purpose

Defines behavior of `<`.

### Triggered By

```python
obj1 < obj2
```

### Example

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __lt__(self, other):
        return self.value < other.value
```

---

## 7. `__getitem__()`

### Purpose

Allows indexing.

### Triggered By

```python
obj[index]
```

### Example

```python
class Numbers:
    def __init__(self):
        self.data = [10, 20, 30]

    def __getitem__(self, index):
        return self.data[index]

n = Numbers()

print(n[1])
```

Output:

```text
20
```

---

## 8. `__setitem__()`

### Purpose

Allows assignment using indexing.

### Triggered By

```python
obj[index] = value
```

### Example

```python
class Numbers:
    def __init__(self):
        self.data = [10, 20, 30]

    def __setitem__(self, index, value):
        self.data[index] = value
```

---

## 9. `__iter__()`

### Purpose

Makes an object iterable.

### Triggered By

```python
for x in obj
```

### Example

```python
class Numbers:
    def __iter__(self):
        return iter([1, 2, 3])
```

---

## 10. `__next__()`

### Purpose

Returns the next value during iteration.

### Triggered By

```python
next(obj)
```

### Example

```python
class Counter:
    def __init__(self):
        self.x = 0

    def __next__(self):
        self.x += 1
        return self.x
```

---

# Python Operations vs Special Methods

| Operation | Special Method |
|------------|---------------|
| `Class()` | `__init__()` |
| `print(obj)` | `__str__()` |
| `len(obj)` | `__len__()` |
| `obj1 + obj2` | `__add__()` |
| `obj1 == obj2` | `__eq__()` |
| `obj1 < obj2` | `__lt__()` |
| `obj[index]` | `__getitem__()` |
| `obj[index] = value` | `__setitem__()` |
| `for x in obj` | `__iter__()` |
| `next(obj)` | `__next__()` |

---

# Mermaid Flow

```mermaid
flowchart TD
    A[Python Operation]

    A --> B[Object Creation]
    A --> C[print obj]
    A --> D[len obj]
    A --> E[obj1 + obj2]
    A --> F[obj1 == obj2]
    A --> G[obj index]
    A --> H[for loop]

    B --> I[__init__]
    C --> J[__str__]
    D --> K[__len__]
    E --> L[__add__]
    F --> M[__eq__]
    G --> N[__getitem__]
    H --> O[__iter__]
```

---

# Complete Example

```python
class Student:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Student({self.name})"

    def __len__(self):
        return len(self.name)

s1 = Student("John")

print(s1)
print(len(s1))
```

Output:

```text
Student(John)
4
```

---

# Exam Definition

**Special Methods (Dunder Methods)** are predefined Python methods surrounded by double underscores that allow custom objects to interact with Python's built-in functions, operators, and language features.