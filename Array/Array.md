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