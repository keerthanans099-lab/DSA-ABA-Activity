# BFS Traversal Using an Adjacency Matrix

**Topic:** 05 Graphs and Traversals
**File:** bfs.c

## Problem Statement
Write a C program to perform Breadth First Search (BFS) traversal of a graph using an adjacency matrix.

## Algorithm
Let `adj[V][V]` be the adjacency matrix, `visited[V]` all 0, and a queue.
1. Read the start vertex `s`. Mark `visited[s] = 1` and enqueue `s`.
2. While the queue is not empty: dequeue `u` and print it.
3. For every vertex `v` from 0 to V-1: if `adj[u][v] == 1` and `visited[v] == 0`, mark it visited and enqueue it.

## How to Compile and Run
```
gcc -Wall bfs.c -o bfs
bfs.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Graph (undirected) | Start | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|---|
| 1 | Normal | 5 vertices, edges 0-1, 0-2, 1-3, 2-4 | 0 | 0 1 2 3 4 | | |
| 2 | Normal | Same graph | 3 | 3 1 0 2 4 | | |
| 3 | Edge | 4 vertices, edges 0-1 and 2-3 (disconnected) | 0 | 0 1 (2 and 3 not reached) | | |
| 4 | Edge | 1 vertex, no edges | 0 | 0 | | |
| 5 | Edge | Cycle: 3 vertices, edges 0-1, 1-2, 2-0 | 0 | 0 1 2, each vertex once | | |
| 6 | Edge | Start vertex out of range | any invalid | Error message or safe handling | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| BFS with adjacency matrix | O(V^2) | O(V) for visited and queue, plus O(V^2) for the matrix |
# DFS Traversal Using an Adjacency Matrix

**Topic:** 05 Graphs and Traversals
**File:** dfs.c

## Problem Statement
Write a C program to perform Depth First Search (DFS) traversal of a graph using an adjacency matrix.

## Algorithm
Let `adj[V][V]` be the adjacency matrix and `visited[V]` all 0.

**DFS(u):**
1. Mark `visited[u] = 1` and print `u`.
2. For every vertex `v` from 0 to V-1: if `adj[u][v] == 1` and `visited[v] == 0`, call `DFS(v)`.

Call `DFS(start)` from the start vertex.

## How to Compile and Run
```
gcc -Wall dfs.c -o dfs
dfs.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Graph (undirected) | Start | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|---|
| 1 | Normal | 5 vertices, edges 0-1, 0-2, 1-3, 2-4 | 0 | 0 1 3 2 4 | | |
| 2 | Normal | Same graph | 3 | 3 1 0 2 4 | | |
| 3 | Edge | 4 vertices, edges 0-1 and 2-3 (disconnected) | 0 | 0 1 (2 and 3 not reached) | | |
| 4 | Edge | 1 vertex, no edges | 0 | 0 | | |
| 5 | Edge | Cycle: 3 vertices, edges 0-1, 1-2, 2-0 | 0 | 0 1 2, each vertex once | | |
| 6 | Edge | Start vertex out of range | any invalid | Error message or safe handling | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| DFS with adjacency matrix | O(V^2) | O(V) for visited and the recursion stack, plus O(V^2) for the matrix |
