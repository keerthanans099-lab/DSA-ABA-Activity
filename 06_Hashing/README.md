# Hashing with Linear Probing

**Topic:** 06 Hashing
**File:** linear_probing.c

## Problem Statement
Write a C program to implement hashing using the Linear Probing technique for collision resolution.

## Algorithm
Let the table size be `SIZE`, every slot be empty (for example -1), and the hash function be `h(key) = key % SIZE`.

**Insert(key):**
1. If the table is full, print "Table full" and stop.
2. Set `i = key % SIZE`.
3. While `table[i]` is not empty, set `i = (i + 1) % SIZE`.
4. Store `table[i] = key`.

**Search(key):**
1. Set `i = key % SIZE` and count the probes.
2. While `table[i]` is not empty and fewer than `SIZE` slots are checked: if `table[i] == key`, it is found, otherwise set `i = (i + 1) % SIZE`.
3. If an empty slot is reached or all slots were checked, the key is not found.

**Display:** print every slot index and its value.

## How to Compile and Run
```
gcc -Wall linear_probing.c -o linear_probing
linear_probing.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
Take SIZE = 10 and h(key) = key % 10 in these cases.

| No. | Type | Operations | Expected Result | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Insert 12, 25, 38 | Slots 2, 5, 8 | | |
| 2 | Collision | Insert 25, 35, 45 | Slots 5, 6, 7 | | |
| 3 | Wrap-around | Insert 19, 29 | 19 in slot 9, 29 in slot 0 | | |
| 4 | Normal | Search 35 in test 2 | Found | | |
| 5 | Edge | Search 99 not inserted | Not found | | |
| 6 | Edge | Insert 11 keys into a table of 10 | The 11th gives a "Table full" message | | |
| 7 | Edge | Search in an empty table | Not found | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Insert and Search | O(1) average, O(n) worst case when many keys collide | O(SIZE) for the table |
# Hashing with Separate Chaining

**Topic:** 06 Hashing
**File:** chaining.c

## Problem Statement
Write a C program to implement hashing using the Separate Chaining technique for collision resolution.

## Algorithm
Let the table be an array of `SIZE` linked list heads, all NULL, with `h(key) = key % SIZE`.

**Insert(key):**
1. Set `i = key % SIZE`.
2. Create a new node with the key.
3. Add it to the list at `table[i]` (at the head or at the end, as your code does).

**Search(key):**
1. Set `i = key % SIZE`.
2. Walk the list at `table[i]`. If a node holds the key, it is found.
3. If the end of the list is reached, the key is not found.

**Display:** for each index, print the keys in its list.

## How to Compile and Run
```
gcc -Wall chaining.c -o chaining
chaining.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
Take SIZE = 10 and h(key) = key % 10 in these cases.

| No. | Type | Operations | Expected Result | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Insert 12, 25, 38 | One key each in buckets 2, 5, 8 | | |
| 2 | Collision | Insert 12, 22, 32 | All three in bucket 2 (order depends on head or tail insertion) | | |
| 3 | Normal | Search 22 in test 2 | Found | | |
| 4 | Edge | Search 99 not inserted | Not found | | |
| 5 | Edge | Search in an empty table | Not found, no crash | | |
| 6 | Edge | Insert more keys than SIZE | Works, because chains grow | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Insert | O(1) at the head, O(chain length) at the end | O(1) extra per key |
| Search | O(1 + n/SIZE) average, O(n) worst | O(1) extra |

The whole structure takes O(SIZE + n) space.
