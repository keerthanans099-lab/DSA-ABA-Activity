# BST Insertion and Searching

**Topic:** 04 Binary Search Tree
**File:** bst_search_insert.c

## Problem Statement
Write a C program to perform insertion and searching operations in a Binary Search Tree (BST).

## Algorithm
**Insert(root, key):**
1. If `root == NULL`, create a node with the key and return it.
2. If `key < root->data`, set `root->left = Insert(root->left, key)`.
3. If `key > root->data`, set `root->right = Insert(root->right, key)`.
4. If the key is equal, print "Duplicate" and do not insert.
5. Return `root`.

**Search(root, key):**
1. If `root == NULL`, the key is not found.
2. If `key == root->data`, the key is found.
3. If `key < root->data`, search the left subtree, otherwise the right subtree.

## How to Compile and Run
```
gcc -Wall bst_search_insert.c -o bst_search_insert
bst_search_insert.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Operations | Expected Result | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Insert 50, 30, 70, 20, 40, 60, 80, then display inorder | 20 30 40 50 60 70 80 | | |
| 2 | Normal | Search 60 in that tree | Found | | |
| 3 | Normal | Search 25 in that tree | Not found | | |
| 4 | Edge | Search in an empty tree | Not found, no crash | | |
| 5 | Edge | Insert 50 twice | Duplicate rejected | | |
| 6 | Edge | Insert 10, 20, 30, 40 (skewed) | Inorder 10 20 30 40, search 40 found | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Insert | O(h), O(log n) average, O(n) worst | O(h) recursive, O(1) iterative |
| Search | O(h), O(log n) average, O(n) worst | O(h) recursive, O(1) iterative |
# Deleting a Node from a BST

**Topic:** 04 Binary Search Tree
**File:** bst_deletion.c

## Problem Statement
Write a C program to delete a node from a Binary Search Tree (BST).

## Algorithm
**Delete(root, key):**
1. If `root == NULL`, print "Key not found" and return NULL.
2. If `key < root->data`, set `root->left = Delete(root->left, key)`.
3. If `key > root->data`, set `root->right = Delete(root->right, key)`.
4. If the key matches, there are three cases:
   - Leaf node: free the node and return NULL.
   - One child: save the child, free the node, and return the child.
   - Two children: find the inorder successor (the smallest node in the right subtree), copy its data into this node, then delete the successor from the right subtree.
5. Return `root`.

## How to Compile and Run
```
gcc -Wall bst_deletion.c -o bst_deletion
bst_deletion.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
Each case starts with the tree built from 50, 30, 70, 20, 40, 60, 80, unless stated.

| No. | Type | Delete | Expected Inorder After | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Leaf | 20 | 30 40 50 60 70 80 | | |
| 2 | Two children | 30 | 20 40 50 60 70 80 | | |
| 3 | Root with two children | 50 | 20 30 40 60 70 80 | | |
| 4 | One child | Tree 50, 30, 20 then delete 30 | 20 50 | | |
| 5 | Edge | Delete 99 (not present) | Not found message, tree unchanged | | |
| 6 | Edge | Delete from an empty tree | Message, no crash | | |
| 7 | Edge | Tree with only 10, delete 10 | Empty tree | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Delete | O(h), O(log n) average, O(n) worst | O(h) recursion stack |
