# 💠 Circular Linked List, Pointer-Based Stack & Queue

> **Domain:** Data Structures & Algorithms (DSA)
> **Module:** Linear Data Structures
> **Core Language:** C
> **Focus:** Circular Pointers · Stack Operations · Queue Operations · Dynamic Memory Allocation

---

## 🧭 01. Intuition — Circular Linked List

### 💠 What is a Circular Linked List?

A **Circular Linked List** is a linked list in which the last node points back to the first node instead of pointing to `NULL`.

Unlike a conventional singly linked list, there is no natural `NULL` termination point when the list contains elements.

### 🧪 Memory Representation

**Conventional Linked List:**

```text
L -> 20 -> 45 -> 51 -> 76 -> NULL
```

**Circular Linked List:**

```text
       +---------------------------+
       |                           |
       v                           |
L -> 20 -> 45 -> 51 -> 76 ----------+
```

### Key Differences

| Property              | Singly Linked List | Circular Linked List    |
| --------------------- | ------------------ | ----------------------- |
| Last node             | Points to `NULL`   | Points to first node    |
| Traversal termination | `NULL`             | Return to starting node |
| Continuous traversal  | No                 | Yes                     |
| Starting point        | Head pointer       | Any accessible node     |
| Typical application   | General sequences  | Round-robin scheduling  |

> [!IMPORTANT]
> In a circular linked list, checking `p != NULL` is not a valid traversal termination condition because the pointers continuously cycle through the nodes.

### 🛠️ Traversal Example

```c
nodePtrType p = L;

if (p != NULL) {
    do {
        printf("%d ", p->Item);  // Process current node
        p = p->Next;             // Move to next node
    } while (p != L);            // Stop after returning to head
}
```

**System Impact:** Circular traversal allows repeated cycling through nodes without restarting from a separate data structure.

---

## 🔬 02. Formal Logic — Pointer-Based Stack

### 💠 Stack Fundamentals

A **Stack** is a linear data structure that follows the LIFO principle.

**LIFO = Last In, First Out**

The most recently inserted element is the first element removed.

### 🧪 Stack Operations

| Operation | Description                           |
| --------- | ------------------------------------- |
| `PUSH`    | Insert an item at the top             |
| `POP`     | Remove the top item                   |
| `PEEK`    | Read the top item without removing it |
| `IsEmpty` | Check whether the stack is empty      |

### Stack Visualization

```text
       TOP
        |
        v
      +----+
      | 11 |  <- Last inserted
      +----+
        |
      +----+
      | 99 |
      +----+
        |
       ...
        |
      +----+
      | 28 |
      +----+
        |
      +----+
      | 36 |
      +----+
        |
       NULL
```

> [!NOTE]
> Stack insertion and deletion both happen at the same end: `TOP`.

---

## 🛠️ 03. Applied Example — Pointer-Based Stack

### 3.1 Stack Node Structure

Each stack node contains an item and a pointer to the next node.

```c
typedef struct tagStackNode {
    stackItemType Item;          // Stored data
    struct tagStackNode *Next;   // Next stack node
} stackNode, *stackNodePtr;

typedef stackNodePtr stack;
```

**Pointer Relationship:**

```text
Top -> Node -> Node -> Node -> NULL
```

### 3.2 PUSH — Insert an Item

**Concept:** Create a new node and make it the new top of the stack.

**Before:**

```text
Top -> 99 -> ... -> 28 -> 36 -> NULL
```

**Insert 11:**

```text
NewTopPtr -> 11

Top -> 99 -> ... -> 28 -> 36 -> NULL
```

**After:**

```text
Top -> 11 -> 99 -> ... -> 28 -> 36 -> NULL
```

### ⚡ PUSH Pointer Operations

```c
stackNodePtr NewTopPtr = malloc(sizeof(stackNode));

if (NewTopPtr != NULL) {
    NewTopPtr->Item = 11;  // Store new item
    NewTopPtr->Next = Top; // Connect to previous top
    Top = NewTopPtr;       // Update stack top
}
```

**Execution Flow:**

```text
Allocate New Node
       |
       v
Store Item = 11
       |
       v
NewTopPtr->Next = Top
       |
       v
Top = NewTopPtr
       |
       v
New node becomes TOP
```

> [!IMPORTANT]
> `NewTopPtr->Next = Top` must happen before `Top = NewTopPtr`. Otherwise, the original stack connection could be lost.

**System Impact:** PUSH takes O(1) time because it only allocates a node and updates a constant number of pointers.

### 3.3 POP — Remove the Top Item

**Concept:** Remove the current top node and move the top pointer to the next node.

**Before:**

```text
Top -> 11 -> 99 -> ... -> 28 -> 36 -> NULL
```

**Temporary Pointer:**

```text
Temp -> 11
         |
        Next
         |
         v
        99 -> ... -> 28 -> 36 -> NULL
```

**After:**

```text
Top -> 99 -> ... -> 28 -> 36 -> NULL
```

### ⚡ POP Pointer Operations

```c
if (Top != NULL) {
    stackNodePtr Temp = Top; // Preserve old top node
    Top = Top->Next;         // Move top to next node
    free(Temp);              // Release removed node
}
```

**Execution Flow:**

```text
Check Stack Is Not Empty
          |
          v
      Temp = Top
          |
          v
     Top = Top->Next
          |
          v
       free(Temp)
          |
          v
     TOP Successfully Updated
```

> [!WARNING]
> Never execute `Top = Top->Next` when `Top == NULL`. This would dereference a NULL pointer.

**System Impact:** POP takes O(1) time because the top node is directly accessible.

### 3.4 Stack Complexity

| Operation | Time Complexity |
| --------- | --------------- |
| PUSH      | O(1)            |
| POP       | O(1)            |
| PEEK      | O(1)            |
| IsEmpty   | O(1)            |

---

## 🔬 04. Formal Logic — Pointer-Based Queue

### 💠 Queue Fundamentals

A **Queue** is a linear data structure that follows the FIFO principle.

**FIFO = First In, First Out**

The first element inserted is the first element removed.

### 🧪 Queue Operations

| Operation | Description                      |
| --------- | -------------------------------- |
| `ENQUEUE` | Add an item to the rear          |
| `DEQUEUE` | Remove an item from the front    |
| `FRONT`   | Access the first item            |
| `REAR`    | Access the last item             |
| `IsEmpty` | Check whether the queue is empty |

### Queue Visualization

```text
FRONT                           REAR
  |                               |
  v                               v
+----+    +----+    +----+    +----+
| 20 | -> | 45 | -> | 51 | -> | 76 |
+----+    +----+    +----+    +----+
```

> [!IMPORTANT]
> Queue insertion happens at the REAR, while queue deletion happens at the FRONT.

---

## 🛠️ 05. Applied Example — Circular Pointer-Based Queue

### 5.1 Two Queue Implementations

Your lecture introduces two pointer-based queue representations.

| Method   | Pointers     | Characteristics                    |
| -------- | ------------ | ---------------------------------- |
| Method 1 | Front + Rear | Separate pointers track both ends  |
| Method 2 | Rear only    | Front is derived from `Rear->Next` |

### 💠 Method 1 — Separate Front and Rear

```text
Front                           Rear
  |                               |
  v                               v
+----+ -> +----+ -> +----+ -> +----+
| 20 |    | 45 |    | 51 |    | 76 |
+----+    +----+    +----+    +----+
```

Both ends are tracked independently.

### 💠 Method 2 — Rear Pointer Only

The second method uses a circular linked list.

The rear pointer points to the last node, and the last node points back to the first node.

```text
                Rear
                  |
                  v
       +----+ <- +----+
       | 76 |    | 51 |
       +----+    +----+
          |         ^
          |         |
          v         |
       +----+ -> +----+
       | 20 |    | 45 |
       +----+    +----+
          ^
          |
        Front
```

**Core Relationship:**

```c
Front(Q) = Q->Next;
```

Here, `Q` represents the rear pointer.

> [!IMPORTANT]
> The front pointer does not need to be stored separately. It can be obtained by following the rear node's `Next` pointer.

### 5.2 Queue Node Structure

```c
typedef struct tagQueueNode {
    queueItemType Item;          // Stored data
    struct tagQueueNode *Next;   // Next queue node
} queueNode, *queueNodePtr;

typedef queueNodePtr queue;
```

### 5.3 Create an Empty Queue

```c
queue CreateQueue(void)
{
    return NULL;  // No nodes initially
}
```

### 5.4 Check Whether Queue Is Empty

```c
boolean QueueIsEmpty(queue Q)
{
    return (Q == NULL) ? TRUE : FALSE;
}
```

### 5.5 Front Macro

```c
#define Front(Q) ((Q) ? (Q)->Next : NULL)
```

**Explanation:**

| Expression  | Meaning               |
| ----------- | --------------------- |
| `Q`         | Rear pointer          |
| `Q->Next`   | Front node            |
| `Front(Q)`  | Access the front node |
| `Q == NULL` | Empty queue           |

**Example:**

```text
Rear -> 76
          |
          v
         20 -> 45 -> 51
          ^
          |
        Front
```

```c
queueNodePtr FrontPtr = Front(Rear);

// FrontPtr points to node containing 20
```

**System Impact:** The rear-only circular representation reduces queue metadata to one pointer while maintaining direct access to both ends.

---

## ⚡ 06. ENQUEUE — Adding an Item to the Queue

### 💠 Insertion Concept

ENQUEUE inserts a new node at the rear of the circular queue.

The key is to maintain the circular relationship between the rear and front nodes.

### 6.1 Case 1 — Insert into an Empty Queue

Initially:

```text
Rear = NULL
```

Create a new node containing `20`.

Because the queue is empty, the new node must point to itself.

```c
NewNodePtr->Next = NewNodePtr;
Rear = NewNodePtr;
```

**Result:**

```text
        +------+
        |  20  |
        +------+
           |
           +------> Back to itself

Rear -> 20
```

> [!IMPORTANT]
> A one-node circular queue must point back to itself, not to `NULL`.

### 6.2 Case 2 — Insert into a Non-Empty Queue

**Before:**

```text
Front                         Rear
  |                             |
  v                             v
 20 -> 45 -> 51 -> 76
 ^                  |
 |__________________|
```

Insert `84`.

**Step 1 — Allocate a new node.**

```c
queueNodePtr NewNodePtr = malloc(sizeof(queueNode));

NewNodePtr->Item = 84;
```

**Step 2 — Connect the new node to the front.**

```c
NewNodePtr->Next = Rear->Next;
```

**Step 3 — Connect the old rear to the new node.**

```c
Rear->Next = NewNodePtr;
```

**Step 4 — Update the rear pointer.**

```c
Rear = NewNodePtr;
```

**After:**

```text
Front                              Rear
  |                                  |
  v                                  v
 20 -> 45 -> 51 -> 76 -> 84
 ^                         |
 |_________________________|
```

### 🧪 Complete Enqueue()

```c
boolean Enqueue(queue *Q, queueItemType NewItem)
{
    queueNodePtr NewNodePtr = malloc(sizeof(queueNode));

    if (NewNodePtr == NULL) {
        return FALSE;  // Allocation failed
    }

    NewNodePtr->Item = NewItem;

    // Case 1: Empty queue
    if (*Q == NULL) {
        NewNodePtr->Next = NewNodePtr;
        *Q = NewNodePtr;
    }

    // Case 2: Non-empty queue
    else {
        NewNodePtr->Next = (*Q)->Next; // Point to front
        (*Q)->Next = NewNodePtr;       // Old rear points to new node
        *Q = NewNodePtr;               // Update rear
    }

    return TRUE;
}
```

> [!WARNING]
> Preserve the pointer update order. First connect the new node to the old front, then connect the old rear to the new node, and finally update the rear pointer.

**System Impact:** ENQUEUE takes O(1) time because the rear pointer directly identifies the insertion position.

---

## 🔄 07. DEQUEUE — Removing an Item from the Queue

### 💠 Deletion Concept

DEQUEUE removes the front node while preserving the circular connection.

Since the rear pointer points to the last node, the front is obtained through:

```c
FrontPtr = Rear->Next;
```

### 7.1 Case 1 — Remove from a Queue with Multiple Nodes

**Before:**

```text
Front                         Rear
  |                             |
  v                             v
 20 -> 45 -> 51 -> 76
 ^                  |
 |__________________|
```

**Step 1 — Locate the front node.**

```c
queueNodePtr FrontPtr = Rear->Next;
```

**Step 2 — Bypass the front node.**

```c
Rear->Next = FrontPtr->Next;
```

**Step 3 — Release the removed node.**

```c
free(FrontPtr);
```

**After:**

```text
Front                  Rear
  |                      |
  v                      v
 45 -> 51 -> 76
 ^           |
 |___________|
```

### 7.2 Case 2 — Remove the Last Remaining Node

Special handling is required when the front and rear point to the same node.

**Before:**

```text
       Rear
         |
         v
       +----+
       | 20 |
       +----+
         |
         +----> Back to itself
```

After removing the only node:

```text
Rear = NULL
```

### 🧪 Complete Dequeue()

```c
boolean Dequeue(queue *Q, queueItemType *Data)
{
    queueNodePtr FrontPtr;

    // Check for an empty queue
    if (*Q == NULL) {
        return FALSE;
    }

    FrontPtr = (*Q)->Next;  // Locate front node

    *Data = FrontPtr->Item; // Retrieve removed item

    // Case 1: Only one node
    if (FrontPtr == *Q) {
        *Q = NULL;
    }

    // Case 2: Multiple nodes
    else {
        (*Q)->Next = FrontPtr->Next;
    }

    free(FrontPtr);         // Release removed node

    return TRUE;
}
```

> [!CAUTION]
> Always check whether the queue contains only one node before updating the front connection. Otherwise, the rear pointer could reference freed memory.

**System Impact:** DEQUEUE takes O(1) time because the front node is directly accessible through `Rear->Next`.

---

## 📊 08. Complexity Analysis — Performance Matrix

| Operation           | Linked Stack | Circular Linked Queue |
| ------------------- | ------------ | --------------------- |
| Create              | O(1)         | O(1)                  |
| IsEmpty             | O(1)         | O(1)                  |
| Insert              | PUSH: O(1)   | ENQUEUE: O(1)         |
| Remove              | POP: O(1)    | DEQUEUE: O(1)         |
| Access next removal | PEEK: O(1)   | FRONT: O(1)           |

### ⚡ Memory Comparison

| Structure      | Pointer Metadata | Additional Node Memory    |
| -------------- | ---------------- | ------------------------- |
| Pointer Stack  | Top              | One Next pointer per node |
| Queue Method 1 | Front + Rear     | One Next pointer per node |
| Queue Method 2 | Rear only        | One Next pointer per node |

> [!NOTE]
> Method 2 saves one queue-level pointer, not the `Next` pointer inside each node.

---

## 🧠 09. Common Interview Pitfalls

| Mistake                                       | Why It Fails                     | Correct Approach                         |
| --------------------------------------------- | -------------------------------- | ---------------------------------------- |
| Using `NULL` to terminate circular traversal  | Circular list never reaches NULL | Stop when returning to the starting node |
| Forgetting self-reference in a one-node queue | Circular structure breaks        | `NewNodePtr->Next = NewNodePtr`          |
| Updating rear too early                       | May lose the old front reference | Reconnect nodes before changing rear     |
| POP without checking empty stack              | NULL dereference                 | Validate `Top != NULL`                   |
| DEQUEUE without checking empty queue          | Invalid pointer access           | Validate `*Q != NULL`                    |
| Forgetting `free()`                           | Memory leak                      | Release removed node                     |
| Not handling one-node deletion                | Rear points to freed memory      | Set queue pointer to NULL                |

---

## 🏁 10. Recap — Mental Models

### 💠 Three Structures, Three Different Behaviors

| Structure            | Principle                   | Main Pointer                   |
| -------------------- | --------------------------- | ------------------------------ |
| Circular Linked List | Last node connects to first | Head                           |
| Stack                | LIFO                        | Top                            |
| Queue                | FIFO                        | Rear (circular implementation) |

### ⚡ Pointer Operations to Memorize

**1. Stack PUSH**

```c
NewTopPtr->Next = Top;
Top = NewTopPtr;
```

**2. Stack POP**

```c
Temp = Top;
Top = Top->Next;
free(Temp);
```

**3. Circular Queue ENQUEUE**

```c
NewNodePtr->Next = Rear->Next;
Rear->Next = NewNodePtr;
Rear = NewNodePtr;
```

**4. Circular Queue DEQUEUE**

```c
FrontPtr = Rear->Next;
Rear->Next = FrontPtr->Next;
free(FrontPtr);
```

Remember: The complete DEQUEUE implementation must also handle the single-node case.

### 🧪 Final Revision Checklist

- [ ] Explain the difference between conventional and circular linked lists.
- [ ] Explain why circular traversal needs a different stopping condition.
- [ ] Define LIFO and FIFO.
- [ ] Draw the PUSH and POP pointer operations.
- [ ] Explain why stack operations take O(1).
- [ ] Explain the difference between Queue Method 1 and Method 2.
- [ ] Explain why `Rear->Next` identifies the front.
- [ ] Implement circular queue ENQUEUE.
- [ ] Implement circular queue DEQUEUE.
- [ ] Explain the special case of a single-node circular queue.
- [ ] Identify memory leaks and dangling pointers.

---

> [!SUCCESS]
> **FINAL SYSTEM MODEL**
>
> - **Circular Linked List:** Connects the last node back to the first node.
> - **Stack:** Uses LIFO, with insertion and removal at TOP.
> - **Queue:** Uses FIFO, with insertion at REAR and removal at FRONT.
> - **Circular Queue:** Uses `Rear->Next` to identify FRONT while storing only one queue-level pointer.
>
> **Remember:** Stack = LIFO. Queue = FIFO. Circular Queue = FIFO + Rear-to-Front Connection.
