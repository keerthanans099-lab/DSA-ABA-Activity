# Creating a Threaded Binary Search Tree

**Topic:** 03 Threaded Binary Tree
**File:** create_threaded_tree.c

## Problem Statement
Write a C program to create a threaded binary search tree by inserting nodes.

## Algorithm
Each node has `data`, `left`, `right`, and two flags `lthread`, `rthread` (1 means the pointer is a thread, 0 means a real child). A left thread points to the inorder predecessor and a right thread to the inorder successor.
1. Allocate the new node with both flags set to 1.
2. If the tree is empty, make the new node the root with NULL threads, and stop.
3. Start at the root. Compare the key with the current node's data.
4. If the key is equal, print "Duplicate" and stop.
5. If the key is smaller: if `lthread == 0`, move to `left`, otherwise stop here as the parent.
6. If the key is larger: if `rthread == 0`, move to `right`, otherwise stop here as the parent.
7. Insert as the left child: `new->left = parent->left`, `new->right = parent`, `parent->lthread = 0`, `parent->left = new`.
8. Insert as the right child: `new->right = parent->right`, `new->left = parent`, `parent->rthread = 0`, `parent->right = new`.

If your code uses only right threads or a header node, change the steps to match.

## How to Compile and Run
```
gcc -Wall create_threaded_tree.c -o create_threaded_tree
create_threaded_tree.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Insert order | Expected Result | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | 50, 30, 70, 20, 40, 60, 80 | Inorder: 20 30 40 50 60 70 80 | | |
| 2 | Edge | Only 10 | Single root, inorder: 10 | | |
| 3 | Edge | 10, 20, 30 (increasing) | Inorder: 10 20 30 | | |
| 4 | Edge | 30, 20, 10 (decreasing) | Inorder: 10 20 30 | | |
| 5 | Edge | 50, 30, 50 | Duplicate rejected, inorder: 30 50 | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Insert one node | O(h), O(log n) average, O(n) worst | O(1) |
| Insert n nodes | O(n log n) average, O(n^2) worst | O(n) for the nodes |
# Inorder Traversal of a Threaded BST Without Recursion or Stack

**Topic:** 03 Threaded Binary Tree
**File:** threaded_traversal.c

## Problem Statement
Write a C program to perform Inorder Traversal of a threaded binary search tree without using recursion or a stack.

## Algorithm
1. If the tree is empty, print "Tree is empty" and stop.
2. Set `ptr = root`. While `ptr->lthread == 0`, move `ptr = ptr->left`. This finds the smallest node.
3. While `ptr != NULL`: print `ptr->data`.
4. If `ptr->rthread == 1`, set `ptr = ptr->right` (the thread gives the inorder successor).
5. Otherwise set `ptr = ptr->right` and keep moving left while `ptr->lthread == 0`.
6. Repeat from step 3.

The threads replace the stack, so no extra memory is needed.

## How to Compile and Run
```
gcc -Wall threaded_traversal.c -o threaded_traversal
threaded_traversal.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Tree built from | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | 50, 30, 70, 20, 40, 60, 80 | 20 30 40 50 60 70 80 | | |
| 2 | Edge | Only 10 | 10 | | |
| 3 | Edge | 10, 20, 30 | 10 20 30 | | |
| 4 | Edge | 30, 20, 10 | 10 20 30 | | |
| 5 | Edge | Empty tree | Empty message, no crash | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Inorder traversal | O(n) | O(1) |
