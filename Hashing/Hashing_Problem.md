`For single problem may have multi solution - diff hash functions(used to store keys on indexes)`

# Hashing 

## Example Using Cat, Dog, and Rat

Suppose we have a hash table of size 10.

```text
Indices

0 1 2 3 4 5 6 7 8 9
```

### Hash Function

For simplicity, let's define:

```text
hash(word) = Number of letters in the word
```

---

## Collision Resolution Using Chaining

Store multiple values at the same index.

Hash Table:

| Index | Value |
|---------|---------|
| 0 | |
| 1 | |
| 2 | |
| 3 | Cat → Dog → Rat |
| 4 | |
| 5 | |
| 6 | |
| 7 | |
| 8 | |
| 9 | |

---

## Searching for "Rat"

1. Compute hash.

```text
hash("Rat") = 3
```

2. Go to index 3.

```text
Cat → Dog → Rat
```

3. Traverse the chain until "Rat" is found.

Result:

```text
Found
```

---

# Hashing Using ASCII Values

Let:

```text
hash(word) = (sum of ASCII values of characters) % 10
```

Hash table size = 10

---

## Insert "CAT"

ASCII Values:

```text
C = 67
A = 65
T = 84
```

Sum:

```text
67 + 65 + 84 = 216
```

Hash:

```text
216 % 10 = 6
```

Store at index 6.

| Index | Value |
|---------|---------|
| 6 | CAT |

---

## Insert "DOG"

ASCII Values:

```text
D = 68
O = 79
G = 71
```

Sum:

```text
68 + 79 + 71 = 218
```

Hash:

```text
218 % 10 = 8
```

Store at index 8.

| Index | Value |
|---------|---------|
| 6 | CAT |
| 8 | DOG |

---

## Insert "RAT"

ASCII Values:

```text
R = 82
A = 65
T = 84
```

Sum:

```text
82 + 65 + 84 = 231
```

Hash:

```text
231 % 10 = 1
```

Store at index 1.

| Index | Value |
|---------|---------|
| 1 | RAT |
| 6 | CAT |
| 8 | DOG |

---

## Final Hash Table

```text
Index   Value
-----   -----
0
1       RAT
2
3
4
5
6       CAT
7
8       DOG
9
```

---

## Search Example

To search for CAT:

```text
hash("CAT")
= (67 + 65 + 84) % 10
= 216 % 10
= 6
```

Go directly to index 6.

```text
CAT Found
```

---