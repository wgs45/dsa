# 💠 Linked List ADT — Abstract Data Type

> **Domain:** Data Structures & Algorithms (DSA)
> **Module:** Linear Data Structures
> **Core Language:** C
> **Focus:** ADT · Pointer Manipulation · Dynamic Memory Allocation · Insertion · Deletion

---

## 🧭 01. Intuition — Understanding the List ADT

### 💠 What is a List ADT?

A **List Abstract Data Type (ADT)** is a collection of data items arranged in a specific sequence.

Each item has a logical position, allowing operations such as retrieval, insertion, and deletion.

Unlike an array, a linked list does not require its elements to occupy consecutive memory locations.

**Core Characteristics:**

- Ordered collection of data items.
- Each item has a logical index.
- Elements are connected through pointers.
- Dynamic memory allocation allows the structure to grow or shrink.
- The ADT defines _what operations do_, not necessarily _how they are implemented_.

### 🧪 ADT Interface

| Operation                  | Description                      | Return Type |
| -------------------------- | -------------------------------- | ----------- |
| `CreateList()`             | Create an empty list             | `list`      |
| `IsEmpty(L)`               | Check whether the list is empty  | `boolean`   |
| `ListLength(L)`            | Calculate the number of elements | `int`       |
| `ListRetrieve(L, i, Data)` | Retrieve an element at index `i` | `boolean`   |
| `ListInsert(L, i, Data)`   | Insert an element at index `i`   | `boolean`   |
| `ListDelete(L, i)`         | Delete an element at index `i`   | `boolean`   |

> [!IMPORTANT]
> **ADT vs. Implementation**
>
> An ADT describes the behavior and available operations. A linked list is one possible implementation of the List ADT.

---

## 🔬 02. Formal Logic — Linked List Representation

### 💠 Node Structure

A linked list consists of nodes connected through pointers.

Each node contains two components:

1. `Item` — Stores the actual data.
2. `Next` — Stores the address of the next node.

```c
typedef struct Node {
    int Item;              // Data stored in the node
    struct Node *Next;     // Pointer to the next node
} nodeType;

typedef nodeType *nodePtrType;
typedef nodePtrType list;
```

### 🧪 Memory Representation

```text
    L
    |
    v
+------+------+
|  20  |   o--|----+
+------+------+    |
                   v
              +------+------+
              |  45  |   o--|----+
              +------+------+    |
                                 v
                            +------+------+
                            |  76  |   o--|----+
                            +------+------+    |
                                               v
                                          +------+------+
                                          |  84  | NULL |
                                          +------+------+
```

**Pointer Notation:**

| Symbol | Meaning                                     |
| ------ | ------------------------------------------- |
| `L`    | Head pointer of the list                    |
| `->`   | Access a structure member through a pointer |
| `NULL` | No next node / end of list                  |
| `Item` | Actual data value                           |
| `Next` | Address of the next node                    |

> [!NOTE]
> Linked list elements are connected logically, not physically. Their memory addresses do not need to be consecutive.

---

## 🛠️ 03. Applied Example — Creating & Inspecting Lists

### 3.1 Create an Empty List

An empty linked list is represented by a head pointer containing `NULL`.

```c
list CreateList(void)
{
    return NULL;  // Empty list
}
```

### 3.2 Check Whether a List Is Empty

```c
boolean IsEmpty(list L)
{
    return (L == NULL) ? TRUE : FALSE;
}
```

**Example:**

```c
list L = CreateList();

if (IsEmpty(L)) {
    // The list contains no nodes
}
```

### 3.3 Calculate List Length

Traverse the list from the head until reaching `NULL`.

```c
int ListLength(list L)
{
    nodePtrType p;
    int len = 0;

    for (p = L; p != NULL; p = p->Next) {
        len++;  // Count each node
    }

    return len;
}
```

**Traversal Visualization:**

```text
L -> 20 -> 45 -> 76 -> 84 -> NULL

     +1    +1    +1    +1

Length = 4
```

**System Impact:** Traversal requires O(n) time because every node must be visited once, while an empty-list check takes O(1).

---

### 3.4 Locate a Node — PtrTo()

The `PtrTo()` function returns the address of the node at a specified index.

**Valid index range:**

```text
0 <= n < ListLength(L)
```

```c
static nodePtrType PtrTo(list L, int n)
{
    nodePtrType p;

    if (n < 0) {
        return NULL;  // Invalid negative index
    }

    for (p = L; n > 0 && p != NULL; n--, p = p->Next) {
        // Move to the next node
    }

    return p;  // Return node address or NULL
}
```

**Index Mapping:**

```text
L -> 20 -> 45 -> 76 -> 84 -> NULL
     |     |     |     |
    [0]   [1]   [2]   [3]
```

| Index | Item |
| ----: | ---: |
|     0 |   20 |
|     1 |   45 |
|     2 |   76 |
|     3 |   84 |

> [!IMPORTANT]
> An index is a logical position, not a memory address. `PtrTo()` converts that position into a node pointer through traversal.

**System Impact:** `PtrTo()` takes O(n) worst-case time because it may traverse the entire list.

---

### 3.5 Retrieve an Element — ListRetrieve()

Retrieval uses `PtrTo()` to locate the requested node and copies its data into the output parameter.

```c
boolean ListRetrieve(list L, int n, listItemType *Data)
{
    nodePtrType p = PtrTo(L, n);

    if (p == NULL) {
        return FALSE;  // Invalid index
    }

    *Data = p->Item;   // Copy node data into output variable

    return TRUE;
}
```

**Example:**

```c
listItemType Data;

if (ListRetrieve(L, 2, &Data)) {
    printf("%d\n", Data);  // Output: 76
}
```

**Execution Flow:**

```text
Input: ListRetrieve(L, 2, &Data)
                    |
                    v
             PtrTo(L, 2)
                    |
                    v
              Locate node
                    |
                    v
               Item = 76
                    |
                    v
             *Data = 76
                    |
                    v
                TRUE
```

**System Impact:** Retrieval takes O(n) worst-case time because accessing an arbitrary index requires sequential traversal.

---

## ⚡ 04. Insertion — Adding New Nodes

### 💠 Insertion Concept

Insertion creates a new node and connects it to the existing linked list.

There are two important cases:

- Case 1: Insert at the beginning.
- Case 2: Insert at a middle position or at the end.

### 4.1 Case 1 — Insert at the Beginning

**Before:**

```text
L -> 20 -> 45 -> 51 -> NULL

NewPtr -> 56
```

**After:**

```text
L -> 56 -> 20 -> 45 -> 51 -> NULL
```

**Pointer Operations:**

```c
NewPtr->Next = *L;  // New node points to the old head
*L = NewPtr;        // Update head to the new node
```

> [!IMPORTANT]
> The order matters. Connect the new node to the old head before updating the head pointer.

### 4.2 Case 2 — Insert at a Middle Position

**Before:**

```text
L -> 20 -> 45 -> 51 -> NULL

Prev -> 20
NewPtr -> 56
```

**After:**

```text
L -> 20 -> 56 -> 45 -> 51 -> NULL
```

**Pointer Operations:**

```c
NewPtr->Next = Prev->Next;  // Connect new node to the next node
Prev->Next = NewPtr;        // Connect previous node to new node
```

### 🧪 Complete ListInsert()

```c
boolean ListInsert(list *L, int n, listItemType NewItem)
{
    boolean Success = (n >= 0 && n <= ListLength(*L));
    nodePtrType NewPtr, Prev;

    if (Success) {
        NewPtr = malloc(sizeof(nodeType));

        Success = (NewPtr != NULL);

        if (Success) {
            NewPtr->Item = NewItem;

            // Case 1: Insert at the beginning
            if (n == 0) {
                NewPtr->Next = *L;
                *L = NewPtr;
            }

            // Case 2: Insert after the previous node
            else {
                Prev = PtrTo(*L, n - 1);

                NewPtr->Next = Prev->Next;
                Prev->Next = NewPtr;
            }
        }
    }

    return Success;
}
```

**Insertion Example:**

```c
list L = CreateList();

ListInsert(&L, 0, 20);  // Insert 20
ListInsert(&L, 1, 45);  // Insert 45
ListInsert(&L, 2, 51);  // Insert 51
ListInsert(&L, 1, 56);  // Insert 56 at index 1

// Result: 20 -> 56 -> 45 -> 51 -> NULL
```

> [!WARNING]
> `ListInsert()` accepts an index from 0 to `ListLength(L)`, inclusive. Inserting at the current length means appending to the end.

**System Impact:** Insertion requires O(n) worst-case time because validation and locating the previous node require traversal; the actual pointer rewiring takes O(1).

---

## 🔄 05. Deletion — Removing Existing Nodes

### 💠 Deletion Concept

Deletion removes a node by reconnecting the surrounding pointers and releasing the node's allocated memory.

Two important cases:

- Case 1: Delete the first node.
- Case 2: Delete a middle node or the last node.

### 5.1 Case 1 — Delete the First Element

**Before:**

```text
L -> 20 -> 45 -> 51 -> 76 -> NULL

Cur -> 20
```

**After:**

```text
L -> 45 -> 51 -> 76 -> NULL
```

**Pointer Operations:**

```c
Cur = *L;           // Save the old head
*L = (*L)->Next;    // Move head to the next node
free(Cur);          // Release removed node
```

### 5.2 Case 2 — Delete a Middle Element

**Before:**

```text
L -> 20 -> 45 -> 51 -> 76 -> NULL
     |
    Prev

          |
         Cur
```

**After:**

```text
L -> 20 -> 51 -> 76 -> NULL
```

**Pointer Operations:**

```c
Cur = Prev->Next;       // Save the node to remove
Prev->Next = Cur->Next; // Bypass the removed node
free(Cur);              // Release allocated memory
```

### 🧪 Complete ListDelete()

```c
boolean ListDelete(list *L, int n)
{
    nodePtrType Cur, Prev;

    // Validate index
    boolean Success = (n >= 0 && n < ListLength(*L));

    if (Success) {

        // Case 1: Delete the first node
        if (n == 0) {
            Cur = *L;
            *L = (*L)->Next;
        }

        // Case 2: Delete a middle or last node
        else {
            Prev = PtrTo(*L, n - 1);

            Cur = Prev->Next;
            Prev->Next = Cur->Next;
        }

        free(Cur);  // Release memory
    }

    return Success;
}
```

**Deletion Example:**

```c
list L = CreateList();

ListInsert(&L, 0, 20);
ListInsert(&L, 1, 45);
ListInsert(&L, 2, 51);
ListInsert(&L, 3, 76);

ListDelete(&L, 1);  // Remove 45

// Result: 20 -> 51 -> 76 -> NULL
```

> [!CAUTION]
> Always release dynamically allocated memory after removing a node. Failing to call `free()` causes a memory leak.
>
> Never access `Cur` after calling `free(Cur)`.

**System Impact:** Deletion requires O(n) worst-case time for locating the target node, while pointer reconnection and memory release take O(1).

---

## 📊 06. Complexity Analysis — Performance Matrix

| Operation        | Time Complexity | Explanation                  |
| ---------------- | --------------- | ---------------------------- |
| `CreateList()`   | O(1)            | Initialize head pointer      |
| `IsEmpty()`      | O(1)            | Check head pointer           |
| `ListLength()`   | O(n)            | Traverse every node          |
| `PtrTo()`        | O(n)            | Sequential traversal         |
| `ListRetrieve()` | O(n)            | Locate requested node        |
| `ListInsert()`   | O(n)            | Validate and locate position |
| `ListDelete()`   | O(n)            | Validate and locate position |

### ⚡ Linked List vs. Array

| Property            | Array                         | Singly Linked List |
| ------------------- | ----------------------------- | ------------------ |
| Memory layout       | Contiguous                    | Non-contiguous     |
| Random access       | O(1)                          | O(n)               |
| Insert at beginning | O(n)                          | O(1)               |
| Delete at beginning | O(n)                          | O(1)               |
| Dynamic resizing    | Usually requires reallocation | Naturally dynamic  |
| Extra memory        | Minimal                       | Pointer per node   |
| Cache locality      | Better                        | Usually worse      |

> [!NOTE]
> Insertion and deletion are O(1) when the required node or predecessor pointer is already available. Finding that position is generally O(n).

---

## 🔒 07. Technical Pitfalls — Pointer Safety

### Common Mistakes

| Mistake                       | Consequence                 | Correct Approach                           |
| ----------------------------- | --------------------------- | ------------------------------------------ |
| Updating head incorrectly     | Losing access to the list   | Save and reconnect pointers in order       |
| Forgetting `free()`           | Memory leak                 | Release removed nodes                      |
| Dereferencing `NULL`          | Undefined behavior          | Validate pointers first                    |
| Using incorrect index bounds  | Invalid access              | Validate insertion and deletion separately |
| Losing `Next` before rewiring | Broken list                 | Preserve the next-node address             |
| Passing `L` instead of `&L`   | Cannot update caller's head | Pass `list *L`                             |

### 🧪 Pointer Parameter Difference

```c
void Example1(list L)
{
    L = L->Next;  // Only modifies the local pointer
}

void Example2(list *L)
{
    *L = (*L)->Next;  // Modifies the caller's head pointer
}
```

**System Impact:** Passing a pointer to the head pointer allows functions to modify the actual list structure, including replacing its first node.

---

## 🏁 08. Recap — Mental Model for Revision

### 💠 The Six Core Operations

| Operation | Mental Model                 |
| --------- | ---------------------------- |
| Create    | Head = NULL                  |
| IsEmpty   | Head == NULL                 |
| Length    | Count every node             |
| Retrieve  | Traverse to index, read Item |
| Insert    | Allocate → Connect → Update  |
| Delete    | Locate → Bypass → Free       |

### ⚡ Three Pointer Rules to Memorize

**Rule 1 — Insert at the beginning**

```c
NewPtr->Next = *L;
*L = NewPtr;
```

**Rule 2 — Insert after a previous node**

```c
NewPtr->Next = Prev->Next;
Prev->Next = NewPtr;
```

**Rule 3 — Delete after a previous node**

```c
Cur = Prev->Next;
Prev->Next = Cur->Next;
free(Cur);
```

### 🧠 Interview Revision Checklist

- [ ] Explain the difference between an ADT and its implementation.
- [ ] Draw a linked list with nodes and pointers.
- [ ] Explain why linked lists do not support O(1) random access.
- [ ] Implement `PtrTo()` using traversal.
- [ ] Explain why insertion at index 0 requires updating the head.
- [ ] Explain why insertion uses `n <= ListLength(L)`.
- [ ] Explain why deletion uses `n < ListLength(L)`.
- [ ] Explain the difference between `L` and `*L`.
- [ ] Identify potential memory leaks and dangling pointers.
- [ ] Compare array and linked list performance.

---

> [!SUCCESS]
> **FINAL SYSTEM MODEL**
>
> A singly linked list is a dynamic linear data structure in which each node stores data and a pointer to the next node.
>
> Its strength is flexible insertion and deletion through pointer manipulation. Its trade-off is sequential traversal instead of constant-time random access.
>
> **Remember:** Arrays optimize access. Linked lists optimize structural flexibility when the relevant node is already known.
