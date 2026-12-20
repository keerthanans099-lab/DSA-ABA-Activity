# Min Leftist Heap Operations

**Topic:** 07 Leftist Tree
**File:** leftist_operations.c

## Problem Statement
Write a C program to implement Min Leftist Heap operations such as Insert, Delete Minimum, Merge, and Display.

## Algorithm
Each node has `data`, `left`, `right` and `npl` (null path length). An empty tree has `npl = 0` and a node has `npl = 1 + npl(right)`.

**Merge(h1, h2):**
1. If `h1 == NULL`, return `h2`. If `h2 == NULL`, return `h1`.
2. If `h1->data > h2->data`, swap `h1` and `h2` so that `h1` has the smaller root.
3. Set `h1->right = Merge(h1->right, h2)`.
4. If `npl(h1->left) < npl(h1->right)`, swap the left and right children.
5. Set `h1->npl = npl(h1->right) + 1` and return `h1`.

**Insert(root, x):** create a single node for `x` and return `Merge(root, newnode)`.

**DeleteMin(root):**
1. If `root == NULL`, print "Heap is Empty" and return NULL.
2. Print the deleted element `root->data`.
3. Save `temp = Merge(root->left, root->right)`, free `root`, and return `temp`.

**Display(root):** if `root != NULL`, print `root->data`, then Display(left), Display(right) (preorder).

## How to Compile and Run
```
gcc -Wall leftist_operations.c -o leftist_operations
leftist_operations.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Operations | Expected Result | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Insert 10, 5, 20, then DeleteMin three times | Deleted elements in order: 5, 10, 20 | | |
| 2 | Normal | Insert 30, 10, 20, then Display | Root is 10 (smallest) | | |
| 3 | Normal | Merge heap {10, 30} with heap {5, 20} | Root is 5, four elements, DeleteMin four times gives 5, 10, 20, 30 | | |
| 4 | Edge | DeleteMin on an empty heap | "Heap is Empty", no crash | | |
| 5 | Edge | Display on an empty heap | Nothing printed or an empty message | | |
| 6 | Edge | Insert 7 twice, DeleteMin twice | Both deletions give 7 | | |
| 7 | Edge | Merge with an empty heap | Result equals the other heap | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Merge | O(log n) | O(log n) recursion stack |
| Insert | O(log n) | O(log n) recursion stack |
| Delete Minimum | O(log n) | O(log n) recursion stack |
| Display | O(n) | O(h) recursion stack |
