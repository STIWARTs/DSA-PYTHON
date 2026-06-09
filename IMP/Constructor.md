# Constructor

## Definition

A **constructor** is a special member function (or method) that is automatically called when an object is created. Its main purpose is to initialize the object's data members (attributes).

---

## Why Do We Need a Constructor?

Without a constructor:

```python
class Student:
    pass

s1 = Student()
s1.name = "John"
s1.age = 20
```

We must initialize attributes manually.

With a constructor:

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s1 = Student("John", 20)
```

The object is initialized automatically.

---

* *C++ constructors actually participate in creating the object, while Python's __init__() only initializes an object that has already been created.*

## **Constructor in C++**

### Syntax

```cpp
class Student {
public:
    string name;

    Student(string n) {
        name = n;
    }
};
```

### Usage

```cpp
Student s1("John");
```

### Key Points

- `In C++, Constructor name must be the same as the class name.`
- Has no return type.
- Called automatically when an object is created.

---



## **Constructor in Python**

### Syntax

```python
class Student:
    def __init__(self, name):
        self.name = name
```

### Usage

```python
s1 = Student("John")
```

### Key Points

- Python uses `__init__()` as the constructor-like method.
- It is called automatically after object creation.
- Used to initialize object attributes.

---

## Types of Constructors

### 1. `Default Constructor`

A constructor that takes no parameters.

#### C++

```cpp
class Student {
public:
    Student() {
        cout << "Object Created";
    }
};
```

#### Python

```python
class Student:
    def __init__(self):
        print("Object Created")
```

---

### 2. `Parameterized Constructor`

A constructor that accepts arguments.

#### C++

```cpp
Student(string name) {
    this->name = name;
}
```

#### Python

```python
def __init__(self, name):
    self.name = name
```

---

## Constructor vs Normal Function

| Constructor | Normal Function |
|------------|----------------|
| Called automatically | Called manually |
| Used for initialization | Used for operations |
| Runs when object is created | Runs when invoked |
| Special function | Regular function |

---

## Constructor Workflow

```mermaid
flowchart TD
    A[Create Object] --> B[Constructor Called]
    B --> C[Initialize Attributes]
    C --> D[Object Ready]
```

---

## C++ vs Python Constructor

| Feature | C++ | Python |
|----------|----------|----------|
| Constructor Name | Same as Class Name | __init__() |
| Called Automatically | Yes | Yes |
| Return Type | No Return Type | Returns None Implicitly |
| Constructor Overloading | Supported | Not Directly Supported |
| Purpose | Create + Initialize Object | Initialize Object |

---

## Example

### C++

```cpp
class Student {
public:
    string name;

    Student(string n) {
        name = n;
    }
};

Student s1("John");
```

### Python

```python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("John")
```





## Interview / Exam Definition

**Constructor:**  
A constructor is a special member function or method that is automatically invoked when an object is created and is used to initialize the object's data members.