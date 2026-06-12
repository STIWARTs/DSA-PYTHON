# Hashing

## What is Hashing?


`MAINly used for FAST Searching`

    Seraching
        1. Linear Search - O(n)     ~ Search seqentially each elements
        2. Binary Search - O(logn)  ~ a. Sort the arry   b. Mid > or <
        3. Hashing       - O(1)

`IN ARRAY - Index se search krna const time operation hota`

    Simplest eg for hashing
        USing array and store elements(numbers) on same index position

    BUT PROBLEM: 
        When arr = {1, 13, 100000}

Hashing is a technique that converts a key into an index of a hash table using a hash function.

A hash function determines where data should be stored.

```text
Key ──► Hash Function ──► Index

Yaha array(node array [X integer array]) pr hi data store hota, hr element k pass data aur next hota just like linked list but normally hr node null ko point krta, if closed collision condition aati tb voh null next data k address ko point krta


```

    SOLUTION : **Using Hashing Function**
            ITS decides our key(or element or number) stores where

    EG: hashing func - i%size {size : size of array}


        It uses a **hash function** to convert a key into an index (address) in a data structure called a **hash table**.

        Instead of searching through all elements, we directly compute where the element should be stored.

---
## Hash Function

A hash function maps a key to an index.

### Formula

```text
index = hash(key)
```

### Example

```text
hash(key) = key % 10
```

| Key | Index |
|------|------|
| 25 | 5 |
| 37 | 7 |
| 42 | 2 |

---

## Hash Table

A hash table is an array where data is stored at positions determined by the hash function.

### Example

Hash Function:

```text
h(key) = key % 10
```

Insert:

```text
25 → index 5
37 → index 7
42 → index 2
```

Hash Table:

| Index | Value |
|---------|---------|
| 0 | |
| 1 | |
| 2 | 42 |
| 3 | |
| 4 | |
| 5 | 25 |
| 6 | |
| 7 | 37 |
| 8 | |
| 9 | |

---

## Why Use Hashing?

### Advantages

- Fast insertion
- Fast deletion
- Fast searching
- Average time complexity is O(1)

---
--- 

# **Collision**

A collision occurs when two different keys produce the same index.

### Example

Hash Function:

```text
h(key) = key % 10
```

Keys:

```text
25 → 5
35 → 5
```

Both keys map to index 5.

This is called a **collision**.

---

## Collision Resolution Techniques

`**Two types**`

    1. Closed address - multi key map on same index
        -   Chaining
    2. Open addressing - key map on diff index
        -   Linear Probing
        -   Quadratic Probing
        -   Double Hashing

### 1. Chaining

Store multiple elements at the same index using a linked list.

```
    **One More prblm arises - when closed collision happens **

    NOTE: we created a new node array(linkedlist) where we perform O(n) operation for searching????

    SOln: 2 ways To avoid chaining ~ O(n)

    1. ReHashing ~ O(1)
        In which we again apply hashing technique - size of nested node array is depend upon load factor(a threshold value for size of nested node array) - hashing function(a formula which decide indexes to which keys stores on eg: i%sizeofnewnodearr)

    2. creating balanced TREE ~ O(logn) ~ used in java hashing internally
``` 

Example:

```text
Index 5

25 → 35 → 45
```

Hash Table:

```text
0
1
2
3
4
5 → 25 → 35 → 45
6
7
8
9
```

#### Complexity

- Average: O(1)
- Worst: O(n)

---

### 2a. Linear Probing ~ 

If an index is occupied, search the next available slot.

`Array Size >= no. of items to be stored`

Example:

```text
25 → index 5
35 → index 5 (occupied)
     store at index 6
```

Table:

| Index | Value |
|---------|---------|
| 5 | 25 |
| 6 | 35 |

#### Formula | *HASH FUNCTION* - cal (hash value) index position of keys or elements using this function for both storing and searching

```text
new_index = (hash(key) + i) % size

WHERE i = 0 1 2 ....  & hash(key) = i % size
```

---

### 2b. Quadratic Probing

Instead of checking the next position, check squares of offsets.

#### Formula

```text
new_index = (hash(key) + i²) % size
```

Example:

```text
5
6
9
14
...
```

---

### 2c. Double Hashing

Use a second hash function to determine the jump size.

#### Formula

```text
new_index =
(hash1(key) + i * hash2(key)) % size
```

---

## Load Factor

The load factor measures how full a hash table is.

### Formula

```text
Load Factor = Number of Elements / Table Size
```

### Example

```text
Elements = 7
Table Size = 10

Load Factor = 7/10 = 0.7
```

A high load factor increases collisions.

---

## Rehashing

When the load factor becomes too high:

1. Create a larger hash table.
2. Recompute indices for all elements. ~ as hash func size value changes
3. Insert elements into the new table.

This process is called **rehashing**.

---

## Applications of Hashing

- Dictionaries
- Hash Maps
- Hash Sets
- Database Indexing
- Password Storage
- Caching
- Symbol Tables in Compilers

---

## Time Complexity

| Operation | Average Case | Worst Case |
|------------|-------------|------------|
| Search | O(1) | O(n) |
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |

---

## Key Points

- Hashing maps a key to an array index.
- A hash function determines the storage location.
- Collisions occur when multiple keys map to the same index.
- Common collision handling methods:
  - Separate Chaining
  - Linear Probing
  - Quadratic Probing
  - Double Hashing
- Average search, insertion, and deletion time is O(1).