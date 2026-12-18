# Stack Operations Using an Array

**Topic:** 01 Stack and Queue
**File:** stack.c

## Problem Statement
Write a C program to implement stack operations (Push, Pop, and Display) using an array.

## Algorithm
Let `stack[MAX]` be the array and `top = -1` mean an empty stack.

**Push(x)**
1. If `top == MAX - 1`, print "Stack Overflow" and stop.
2. Otherwise do `top = top + 1`.
3. Store `stack[top] = x`.

**Pop()**
1. If `top == -1`, print "Stack Underflow" and stop.
2. Otherwise read the element `stack[top]`.
3. Do `top = top - 1`.

**Display()**
1. If `top == -1`, print "Stack is empty" and stop.
2. Otherwise print the elements from `stack[top]` down to `stack[0]`.

## How to Compile and Run
```
gcc -Wall stack.c -o stack
stack.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
| No. | Type | Operations | Expected Behaviour | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Push 10, 20, 30, then Display | Shows 30, 20, 10 (top first) | | |
| 2 | Normal | Push 10, 20, then Pop | Pops 20, top is now 10 | | |
| 3 | Edge | Pop on an empty stack | Underflow message, no crash | | |
| 4 | Edge | Display on an empty stack | Empty message | | |
| 5 | Edge | Push MAX+1 elements | Overflow message on the last push | | |
| 6 | Edge | Push all, Pop all, Pop again | Underflow message | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Push | O(1) | O(1) extra |
| Pop | O(1) | O(1) extra |
| Display | O(n) | O(1) extra |

The array itself takes O(MAX) space.

# Circular Queue Operations Using an Array

**Topic:** 01 Stack and Queue
**File:** circular_queue.c

## Problem Statement
Write a C program to implement circular queue operations (Insert, Delete, and Display) using an array.

## Algorithm
Let `queue[MAX]` be the array and `front = -1`, `rear = -1` mean an empty queue.

**Insert(x)**
1. If `(rear + 1) % MAX == front`, print "Queue Overflow" and stop.
2. If `front == -1`, set `front = 0` and `rear = 0`.
3. Otherwise set `rear = (rear + 1) % MAX`.
4. Store `queue[rear] = x`.

**Delete()**
1. If `front == -1`, print "Queue Underflow" and stop.
2. Read the element `queue[front]`.
3. If `front == rear`, the queue is now empty, so set `front = -1` and `rear = -1`.
4. Otherwise set `front = (front + 1) % MAX`.

**Display()**
1. If `front == -1`, print "Queue is empty" and stop.
2. Set `i = front`.
3. Print `queue[i]`. If `i == rear`, stop. Otherwise set `i = (i + 1) % MAX` and repeat step 3.

## How to Compile and Run
```
gcc -Wall circular_queue.c -o circular_queue
circular_queue.exe
```

## Sample Input / Output
```
[Paste the real output of your run here.]
```

## Test Cases
Take MAX = [the size in your code] in these cases.

| No. | Type | Operations | Expected Behaviour | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| 1 | Normal | Insert 10, 20, 30, then Display | Shows 10, 20, 30 (front first) | | |
| 2 | Normal | Insert 10, 20, then Delete | Deletes 10 | | |
| 3 | Edge | Delete on an empty queue | Underflow message | | |
| 4 | Edge | Display on an empty queue | Empty message | | |
| 5 | Edge | Insert MAX+1 elements | Overflow on the last insert | | |
| 6 | Edge (wrap-around) | Fill the queue, Delete 2, Insert 2 more | Both inserts succeed using the freed slots at the start | | |
| 7 | Edge | Insert 1, Delete 1, Insert 1 | Works after the queue became empty | | |

## Time and Space Complexity
| Operation | Time | Space |
|---|---|---|
| Insert | O(1) | O(1) extra |
| Delete | O(1) | O(1) extra |
| Display | O(n) | O(1) extra |

The array itself takes O(MAX) space.
