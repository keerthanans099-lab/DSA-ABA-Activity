# Level Order Traversal of a Binary Tree

**Topic:** 02 Trees and Traversals
**File:** level_order.c

## Problem Statement
Write a C program to create a binary tree and perform Level Order Traversal.

## Algorithm
Use a queue of node pointers.
1. If `root == NULL`, print "Tree is empty" and stop.
2. Enqueue `root`.
3. While the queue is not empty: dequeue a node, print its data, enqueue its left child if not NULL, then enqueue its right child if not NULL.

## How to Compile and Run
```
gcc -Wall level_order.c -o level_order
level_order.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Tree | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | 1 is root, 2 and 3 its children, 4 and 5 children of 2 | 1 2 3 4 5 | | |
| 2 | Edge | Single node 7 | 7 | | |
| 3 | Edge | Left-skewed: 3, 2, 1 going left | 3 2 1 | | |
| 4 | Edge | Right-skewed: 1, 2, 3 going right | 1 2 3 | | |
| 5 | Edge | Empty tree | Empty message, no crash | | |
| 6 | Edge | Number of nodes larger than the queue size in your code | No overflow | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Level order | O(n) | O(w), where w is the maximum width of the tree, up to O(n) |
# Level Order Traversal of a Binary Tree

**Topic:** 02 Trees and Traversals
**File:** level_order.c

## Problem Statement
Write a C program to create a binary tree and perform Level Order Traversal.

## Algorithm
Use a queue of node pointers.
1. If `root == NULL`, print "Tree is empty" and stop.
2. Enqueue `root`.
3. While the queue is not empty: dequeue a node, print its data, enqueue its left child if not NULL, then enqueue its right child if not NULL.

## How to Compile and Run
```
gcc -Wall level_order.c -o level_order
level_order.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Tree | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | 1 is root, 2 and 3 its children, 4 and 5 children of 2 | 1 2 3 4 5 | | |
| 2 | Edge | Single node 7 | 7 | | |
| 3 | Edge | Left-skewed: 3, 2, 1 going left | 3 2 1 | | |
| 4 | Edge | Right-skewed: 1, 2, 3 going right | 1 2 3 | | |
| 5 | Edge | Empty tree | Empty message, no crash | | |
| 6 | Edge | Number of nodes larger than the queue size in your code | No overflow | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Level order | O(n) | O(w), where w is the maximum width of the tree, up to O(n) |
