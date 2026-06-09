### Array
    >   linear data structure
    >   store multiple items of same type (homogenous)
    >   In continuous memory location


    **PROBLEM in Normal | Static Array**
        -   Fixed Size (memory waste)
        -   homogenous (lack of flexibility) 

    **Disadvantages Referential Array**
        -   Extra memory
        -   speed (slow) 

    **ADV Dynamic Array**
        - Resizes automatically.
        - Uses memory efficiently.
        - Allows insertion and deletion during runtime. 

    **Disadv of array**
        - For write operation (insertion & deletion)
        - array requires shifting which takes time - O(n) - linear

    **Array 3 Types**
    1. Static      -    homogenous          ~ CALL BY VALUE
    2. Referential -    heterogenous        ~ CALL BY REFERENCE
    3. Dynamic     -    homogenous          ~ CALL BY REFERENCE



```Python list is a referential array & also a dynamic array```

`Referential array makes array - heterogenous`

`Dynamic Array makes array - Resize automatically`

`Linked list efficient the write operation - insertion & deletion ~ O(1)`


## Dynamic Array :  

A concept uses static array

*   size adjust by
*   creates new static array of double size
*   eg:  1 -> 2 -> 4 -> 8 -> 16 .......

## How Dynamic Arrays Work

IF capacity is full.

Dynamic array:

1. Allocates a larger array.
2. Copies existing elements.
3. Inserts new element.
4. Deletes old array.

---

### Example

Before:

```text
Capacity = 4

┌───┬───┬───┬───┐
│10 │20 │30 │40 │
└───┴───┴───┴───┘
```

After resizing:

```text
Capacity = 8

┌───┬───┬───┬───┬───┬───┬───┬───┐
│10 │20 │30 │40 │50 │   │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┘
```

---


## Dynamic Array vs Linked List

| Feature | Dynamic Array | Linked List |
|----------|---------------|-------------|
| Memory Layout | Contiguous | Non-Contiguous |
| Random Access | O(1) | O(n) |
| Insert at End | O(1) Amortized | O(1) |
| Insert in Middle | O(n) | O(n) |
| Extra Memory | Low | Pointer Required |
| Cache Performance | Better | Worse |

---






`In Python, the built-in **list** is implemented as a dynamic array.`

`Unlike static arrays, Python lists can grow and shrink during runtime.`

---

## Creating a Dynamic Array

### Empty Dynamic Array

```python
arr = []
```

Output:

```text
[]
```

---

## Adding Elements

Use `append()` to add elements at the end.

```python
arr = []

arr.append(10)
arr.append(20)
arr.append(30)

print(arr)
```

Output:

```text
[10, 20, 30]
```

---

## Internal Representation

```text
Index:  0    1    2
       ┌────┬────┬────┐
Value: │ 10 │ 20 │ 30 │
       └────┴────┴────┘
```

---

## Accessing Elements

```python
arr = [10, 20, 30]

print(arr[0])
print(arr[1])
```

Output:

```text
10
20
```

---

## Updating Elements

```python
arr[1] = 99

print(arr)
```

Output:

```text
[10, 99, 30]
```

---

## Removing Elements

### Remove by Value

```python
arr.remove(20)
```

---

### Remove Last Element

```python
arr.pop()
```

---

### Remove by Index

```python
arr.pop(1)
```

---

## Inserting Elements

```python
arr.insert(1, 50)
```

Before:

```text
[10, 20, 30]
```

After:

```text
[10, 50, 20, 30]
```

---

## Traversing a Dynamic Array

### Using For Loop

```python
arr = [10, 20, 30]

for item in arr:
    print(item)
```

Output:

```text
10
20
30
```

---

### Using Index

```python
for i in range(len(arr)):
    print(arr[i])
```

---

## Complete Example

```python
arr = []

arr.append(10)
arr.append(20)
arr.append(30)

for item in arr:
    print(item)
```

Output:

```text
10
20
30
```

---

## How Resizing Works Internally

Initially:

```text
Capacity = 4
```

```text
┌───┬───┬───┬───┐
│10 │20 │30 │40 │
└───┴───┴───┴───┘
```

When full and a new element is inserted:

```text
Add 50
```

Python:

1. Allocates a larger array.
2. Copies existing elements.
3. Inserts the new element.
4. Removes the old array.

Result:

```text
┌───┬───┬───┬───┬───┬───┬───┬───┐
│10 │20 │30 │40 │50 │   │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┘
```
---

## Common Operations

| Operation | Syntax |
|------------|---------|
| Create | `arr = []` |
| Add Element | `arr.append(x)` |
| Insert Element | `arr.insert(i, x)` |
| Remove Element | `arr.remove(x)` |
| Remove Last | `arr.pop()` |
| Access Element | `arr[i]` |
| Update Element | `arr[i] = value` |
| Length | `len(arr)` |

---

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Access | O(1) |
| Update | O(1) |
| Append | O(1) Average |
| Insert | O(n) |
| Delete | O(n) |
| Search | O(n) |

---

## Dynamic Array vs Linked List

| Feature | Dynamic Array | Linked List |
|----------|---------------|-------------|
| Memory Layout | Contiguous | Non-Contiguous |
| Random Access | O(1) | O(n) |
| Insert at End | O(1) Average | O(1) |
| Search | O(n) | O(n) |
| Extra Memory | Low | Higher (Pointers) |

---

## Interview / Exam Definition

**In Python, a dynamic array is implemented using the built-in list data structure. It automatically resizes during runtime, allowing elements to be added or removed without specifying a fixed size in advance.**