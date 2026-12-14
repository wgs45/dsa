# 💠 Binary Tree Traversals — Cyber-Scholar Dashboard

> [!ABSTRACT]
> **Domain:** Data Structures & Algorithms
> **Topic:** Binary Tree Traversals
> **Focus:** Preorder · Inorder · Postorder · Recursion · Tree Reconstruction · Tree Equality
> **Learning Path:** Intuition → Formal Logic → Applied Example → Recap

---

# 💠 01. Traversal Fundamentals

## 🧠 Intuition — What Is Tree Traversal?

Tree Traversal is the process of visiting every node in a tree exactly once following a specific order.

Unlike arrays, trees do not have a natural linear sequence.

Therefore, traversal algorithms define how we move through the tree.

**Common applications:**

- 🔍 Searching for specific values.
- 📁 Processing hierarchical data.
- 🧮 Evaluating mathematical expressions.
- 🌐 Processing DOM structures.
- 🛠️ Copying and deleting tree structures.

## 🧪 Formal Logic — Traversal Operations

Three fundamental operations define binary tree traversal:

| Symbol | Operation | Meaning                     |
| ------ | --------- | --------------------------- |
| L      | Left      | Traverse the left subtree.  |
| V      | Visit     | Process the current node.   |
| R      | Right     | Traverse the right subtree. |

There are six possible combinations:

| Combination | Traversal Order      |
| ----------- | -------------------- |
| LVR         | Left → Visit → Right |
| LRV         | Left → Right → Visit |
| VLR         | Visit → Left → Right |
| VRL         | Visit → Right → Left |
| RVL         | Right → Visit → Left |
| RLV         | Right → Left → Visit |

However, we conventionally traverse the left subtree before the right subtree.

Therefore, only three standard traversals remain:

| Traversal | Sequence | Visiting Position      |
| --------- | -------- | ---------------------- |
| Inorder   | LVR      | Between left and right |
| Postorder | LRV      | After left and right   |
| Preorder  | VLR      | Before left and right  |

> [!IMPORTANT]
> **Remember the position of V (Visit).**
>
> - Preorder: Visit first.
> - Inorder: Visit in the middle.
> - Postorder: Visit last.

## 🛠️ Applied Example — Traversal Overview

Given:

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

| Traversal | Output           |
| --------- | ---------------- |
| Preorder  | A, B, D, E, C, F |
| Inorder   | D, B, E, A, C, F |
| Postorder | D, E, B, F, C, A |

**System Impact:** Traversal algorithms transform hierarchical tree structures into predictable linear sequences, enabling efficient processing and reconstruction.

---

# 💠 02. Preorder Traversal (VLR)

## 🧠 Intuition — Visit First

Preorder traversal processes the current node before visiting its children.

The order is:

1. Visit the root.
2. Traverse the left subtree.
3. Traverse the right subtree.

**Mental Model:** Parent → Left → Right.

## 🧪 Formal Logic — Algorithm

```c
Preorder(Tree T) {
    if (T is not empty) {

        Display(T->data);                 // Visit root

        Preorder(T->left_child);          // Traverse left
        Preorder(T->right_child);         // Traverse right
    }
}
```

### Traversal Flow

```text
             ROOT
               |
          Visit Root
               |
          Left Subtree
               |
         Right Subtree
```

## 🛠️ Applied Example — Preorder

Given:

```text
                 60
                /  \
              20    70
             /  \
           10    40
                /  \
               30   50
```

Step-by-step:

| Step | Operation                       | Output                     |
| ---- | ------------------------------- | -------------------------- |
| 1    | Visit 60                        | 60                         |
| 2    | Visit left child 20             | 60, 20                     |
| 3    | Visit left child 10             | 60, 20, 10                 |
| 4    | Return and visit 40             | 60, 20, 10, 40             |
| 5    | Visit left child 30             | 60, 20, 10, 40, 30         |
| 6    | Visit right child 50            | 60, 20, 10, 40, 30, 50     |
| 7    | Return and visit right child 70 | 60, 20, 10, 40, 30, 50, 70 |

<badge color="success">Final Output</badge>

```text
Preorder:
60, 20, 10, 40, 30, 50, 70
```

### ⚡ Optimization — Common Applications

- Copying a tree.
- Serializing a tree when null-child markers are included.
- Generating prefix expressions.
- Processing parent nodes before their descendants.

**System Impact:** Preorder is useful when parent information must be processed before its child nodes.

---

# 💠 03. Inorder Traversal (LVR)

## 🧠 Intuition — Visit in the Middle

Inorder traversal processes the current node between its left and right subtrees.

The order is:

1. Traverse the left subtree.
2. Visit the root.
3. Traverse the right subtree.

**Mental Model:** Left → Parent → Right.

## 🧪 Formal Logic — Algorithm

```c
Inorder(Tree T) {
    if (T is not empty) {

        Inorder(T->left_child);           // Traverse left

        Display(T->data);                 // Visit root

        Inorder(T->right_child);          // Traverse right
    }
}
```

### Traversal Flow

```text
             ROOT
               |
          Left Subtree
               |
           Visit Root
               |
         Right Subtree
```

## 🛠️ Applied Example — Inorder

Given:

```text
                 60
                /  \
              20    70
             /  \
           10    40
                /  \
               30   50
```

Step-by-step:

| Step | Operation | Output                     |
| ---- | --------- | -------------------------- |
| 1    | Visit 10  | 10                         |
| 2    | Visit 20  | 10, 20                     |
| 3    | Visit 30  | 10, 20, 30                 |
| 4    | Visit 40  | 10, 20, 30, 40             |
| 5    | Visit 50  | 10, 20, 30, 40, 50         |
| 6    | Visit 60  | 10, 20, 30, 40, 50, 60     |
| 7    | Visit 70  | 10, 20, 30, 40, 50, 60, 70 |

<badge color="success">Final Output</badge>

```text
Inorder:
10, 20, 30, 40, 50, 60, 70
```

> [!IMPORTANT]
> **Binary Search Tree (BST) Property**
>
> Inorder traversal of a Binary Search Tree produces values in ascending order, assuming distinct keys and the standard BST ordering rule.

### ⚡ Optimization — Common Applications

- Retrieving sorted values from a BST.
- Generating infix expressions.
- Processing left-to-right hierarchical relationships.

**System Impact:** Inorder traversal is particularly useful for retrieving sorted data from binary search trees without requiring an additional sorting algorithm.

---

# 💠 04. Postorder Traversal (LRV)

## 🧠 Intuition — Visit Last

Postorder traversal processes the current node only after both of its subtrees have been processed.

The order is:

1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root.

**Mental Model:** Left → Right → Parent.

## 🧪 Formal Logic — Algorithm

```c
Postorder(Tree T) {
    if (T is not empty) {

        Postorder(T->left_child);         // Traverse left

        Postorder(T->right_child);        // Traverse right

        Display(T->data);                 // Visit root
    }
}
```

### Traversal Flow

```text
             ROOT
               |
          Left Subtree
               |
         Right Subtree
               |
           Visit Root
```

## 🛠️ Applied Example — Postorder

Given:

```text
                 60
                /  \
              20    70
             /  \
           10    40
                /  \
               30   50
```

Step-by-step:

| Step | Operation | Output                     |
| ---- | --------- | -------------------------- |
| 1    | Visit 10  | 10                         |
| 2    | Visit 30  | 10, 30                     |
| 3    | Visit 50  | 10, 30, 50                 |
| 4    | Visit 40  | 10, 30, 50, 40             |
| 5    | Visit 20  | 10, 30, 50, 40, 20         |
| 6    | Visit 70  | 10, 30, 50, 40, 20, 70     |
| 7    | Visit 60  | 10, 30, 50, 40, 20, 70, 60 |

<badge color="success">Final Output</badge>

```text
Postorder:
10, 30, 50, 40, 20, 70, 60
```

### ⚡ Optimization — Common Applications

- Deleting a tree safely.
- Evaluating postfix expressions.
- Calculating directory sizes.
- Processing child nodes before their parent.

**System Impact:** Postorder ensures child nodes are processed before their parent, making it especially suitable for recursive deletion and bottom-up computations.

---

# 💠 05. Traversal Comparison

## 🧪 Formal Comparison

All three traversals use recursion, but the position of the visit operation changes.

| Feature            | Preorder        | Inorder          | Postorder      |
| ------------------ | --------------- | ---------------- | -------------- |
| Order              | VLR             | LVR              | LRV            |
| Visit Position     | First           | Middle           | Last           |
| Root Processed     | Before children | Between children | After children |
| Common Application | Tree copying    | BST sorting      | Tree deletion  |
| Expression Form    | Prefix          | Infix            | Postfix        |

### ⚡ The Simplest Way to Remember

```text
PREORDER:
Visit → Left → Right

INORDER:
Left → Visit → Right

POSTORDER:
Left → Right → Visit
```

> [!TIP]
> When solving examination questions, write `VLR`, `LVR`, or `LRV` beside the tree before starting.
>
> Then follow the order recursively instead of guessing the output.

---

# 💠 06. Binary Tree Reconstruction

## 🧠 Intuition — Can We Rebuild a Tree from Traversal?

A traversal sequence records the order in which nodes are visited.

However, one traversal alone generally does not contain enough information to determine the original tree structure.

Different tree structures can produce the same traversal sequence.

This introduces an important concept: **Tree Reconstruction and Uniqueness**.

## 🧪 Formal Logic — Inorder Only

Given:

```text
Inorder = a, b, c, d
```

Can we reconstruct the original tree?

No. There are multiple possible trees.

For example:

**Tree A**

```text
          a
           \
            b
             \
              c
               \
                d
```

Inorder:

```text
a, b, c, d
```

**Tree B**

```text
              c
             / \
            b   d
           /
          a
```

Inorder:

```text
a, b, c, d
```

Both trees produce the same traversal.

**Conclusion:** Inorder alone cannot uniquely identify a binary tree.

## 🧪 Formal Logic — Preorder Only

Given:

```text
Preorder = a, b, c, d
```

Multiple structures are possible.

**Tree A**

```text
          a
           \
            b
             \
              c
               \
                d
```

**Tree B**

```text
              a
             /
            b
           /
          c
         /
        d
```

Both produce:

```text
a, b, c, d
```

**Conclusion:** Preorder alone cannot uniquely identify a binary tree.

## 🧪 Formal Logic — Postorder Only

Given:

```text
Postorder = a, b, c, d
```

Multiple structures are possible.

**Tree A**

```text
          d
         /
        c
       /
      b
     /
    a
```

**Tree B**

```text
              d
             / \
            b   c
           /
          a
```

Both produce:

```text
a, b, c, d
```

**Conclusion:** Postorder alone cannot uniquely identify a binary tree.

---

# 💠 07. Tree Uniqueness — Traversal Pairs

## 🧠 Intuition — Why Two Traversals?

A single traversal generally cannot distinguish the left and right subtree boundaries.

Combining two traversal sequences can provide enough structural information to reconstruct the tree.

However, not every pair guarantees uniqueness.

## 🧪 Formal Logic — Preorder + Postorder

Question:

Does a binary tree have a unique structure when given:

```text
Preorder:  a, b, c, d
Postorder: d, c, b, a
```

**Answer: NO.**

Consider two possible structures.

**Tree A — Left-Skewed**

```text
          a
         /
        b
       /
      c
     /
    d
```

**Tree B — Right-Skewed**

```text
          a
           \
            b
             \
              c
               \
                d
```

Both produce:

```text
Preorder:  a, b, c, d
Postorder: d, c, b, a
```

**Conclusion:** Preorder + Postorder does not uniquely determine an arbitrary binary tree.

> [!IMPORTANT]
> The ambiguity comes from nodes having only one child. Without additional information, we cannot always determine whether that child belongs to the left or right subtree.

## 🧪 Formal Logic — Preorder + Inorder

Question:

Does a binary tree have a unique structure when given:

```text
Preorder: a, b, d, e, c, f
Inorder:  d, b, e, a, f, c
```

**Answer: YES**, assuming all node values are distinct.

### Reconstruction Process

**Step 1 — Identify the root.**

The first element of preorder is always the root.

```text
Root = a
```

**Step 2 — Divide inorder.**

Find `a` in the inorder sequence.

```text
Inorder: d, b, e | a | f, c
```

Therefore:

- Left subtree: d, b, e
- Right subtree: f, c

**Step 3 — Reconstruct the left subtree.**

The next three preorder elements belong to the left subtree.

```text
Preorder: b, d, e
Inorder:  d, b, e
```

Root = b.

```text
       b
      / \
     d   e
```

**Step 4 — Reconstruct the right subtree.**

Remaining preorder:

```text
Preorder: c, f
Inorder:  f, c
```

Root = c.

```text
       c
      /
     f
```

**Final Tree**

```text
              a
             / \
            b   c
           / \ /
          d  e f
```

**Verification**

```text
Preorder:  a, b, d, e, c, f
Inorder:   d, b, e, a, f, c
```

Both match the original sequences.

**Conclusion:** Preorder + Inorder uniquely determines a binary tree when all node values are distinct.

## 🧪 Formal Logic — Postorder + Inorder

Question:

Does a binary tree have a unique structure when given:

```text
Postorder: d, e, b, f, c, a
Inorder:   d, b, e, a, f, c
```

**Answer: YES**, assuming all node values are distinct.

### Reconstruction Process

**Step 1 — Identify the root.**

The final element of postorder is always the root.

```text
Root = a
```

**Step 2 — Divide inorder.**

```text
Inorder: d, b, e | a | f, c
```

Therefore:

- Left subtree: d, b, e
- Right subtree: f, c

**Step 3 — Reconstruct the left subtree.**

```text
Postorder: d, e, b
Inorder:   d, b, e
```

Root = b.

```text
       b
      / \
     d   e
```

**Step 4 — Reconstruct the right subtree.**

```text
Postorder: f, c
Inorder:   f, c
```

Root = c.

```text
       c
      /
     f
```

**Final Tree**

```text
              a
             / \
            b   c
           / \ /
          d  e f
```

**Verification**

```text
Postorder: d, e, b, f, c, a
Inorder:   d, b, e, a, f, c
```

Both match the original sequences.

**Conclusion:** Postorder + Inorder uniquely determines a binary tree when all node values are distinct.

## 🏁 Traversal Pair Uniqueness Summary

| Traversal Combination | Unique? | Reason                                                     |
| --------------------- | ------- | ---------------------------------------------------------- |
| Inorder Only          | NO      | Root position is unknown.                                  |
| Preorder Only         | NO      | Left/right subtree boundaries are unknown.                 |
| Postorder Only        | NO      | Left/right subtree boundaries are unknown.                 |
| Preorder + Postorder  | NO      | Single-child orientation can be ambiguous.                 |
| Preorder + Inorder    | YES     | Root and subtree boundaries can be determined recursively. |
| Postorder + Inorder   | YES     | Root and subtree boundaries can be determined recursively. |

> [!IMPORTANT]
> These uniqueness guarantees assume distinct node values and ordinary binary trees without extra structural constraints.

---

# 💠 08. Equality of Binary Trees

## 🧠 Intuition — How Do We Compare Two Trees?

Two binary trees are equal if:

1. Both have the same structure.
2. Corresponding nodes contain the same data.
3. Their left subtrees are equal.
4. Their right subtrees are equal.

Comparing only node values is insufficient.

Two trees can contain identical values but have different structures.

## 🧪 Formal Logic — Recursive Definition

The equality function checks two trees recursively.

There are three main conditions:

| Condition              | Meaning                                                    |
| ---------------------- | ---------------------------------------------------------- |
| Both pointers are NULL | Both subtrees are empty, so they are equal.                |
| One pointer is NULL    | Structures differ, so they are not equal.                  |
| Both pointers exist    | Compare their data and recursively compare their children. |

### C Implementation

```c
int equal(tree_pointer first, tree_pointer second) {

    return (
        (!first && !second) ||

        (first && second &&
         (first->data == second->data) &&

         equal(first->left_child, second->left_child) &&

         equal(first->right_child, second->right_child))
    );
}
```

### Algorithm Breakdown

**Case 1 — Both trees are empty**

```c
!first && !second
```

Returns TRUE.

**Case 2 — Both nodes exist and data matches**

```c
first && second && (first->data == second->data)
```

Checks whether both nodes exist and their values are equal.

**Case 3 — Compare left subtrees**

```c
equal(first->left_child, second->left_child)
```

Recursively checks the left side.

**Case 4 — Compare right subtrees**

```c
equal(first->right_child, second->right_child)
```

Recursively checks the right side.

All conditions must be TRUE for the trees to be equal.

## 🛠️ Applied Example — Equal Trees

**Tree A**

```text
          10
         /  \
        20   30
```

**Tree B**

```text
          10
         /  \
        20   30
```

Result:

```text
equal(Tree A, Tree B) = TRUE
```

## 🛠️ Applied Example — Unequal Trees

**Tree A**

```text
          10
         /  \
        20   30
```

**Tree B**

```text
          10
         /
        20
         \
          30
```

Result:

```text
equal(Tree A, Tree B) = FALSE
```

Although both trees contain the same values, their structures are different.

### ⚡ Complexity Analysis

Let `n` represent the number of nodes in the trees.

| Complexity      | Value | Explanation                                      |
| --------------- | ----- | ------------------------------------------------ |
| Time            | O(n)  | Each corresponding node is checked at most once. |
| Auxiliary Space | O(h)  | Recursive call stack depends on tree height.     |

Where `h` is the maximum recursion depth.

- Balanced tree: O(log n) stack space.
- Skewed tree: O(n) stack space.

**System Impact:** Recursive equality checking allows structural comparison of hierarchical data while examining each corresponding node only once.

---

# 💠 09. Knowledge Integration — Traversal Mental Model

## 🧠 Conceptual Connection

```text
                   BINARY TREE
                        |
                   TRAVERSAL
                        |
             ┌──────────┼──────────┐
             |          |          |
          PREORDER   INORDER   POSTORDER
             |          |          |
             VLR        LVR        LRV
             |          |          |
          Parent      Middle     Children
           First      Visit      First
             |          |          |
          Copying      BST       Deletion
                     Sorting
                        |
                  RECONSTRUCTION
                        |
             ┌──────────┼──────────┐
             |          |          |
          PRE + IN   POST + IN  PRE + POST
             |          |          |
           Unique     Unique    Not Unique
             |
          TREE EQUALITY
             |
        Structure + Data
             |
          Recursion
```

---

# 🏁 10. Rapid Revision — Interview Cheat Sheet

## Traversal Fundamentals

| Question                                   | Answer              |
| ------------------------------------------ | ------------------- |
| What does L mean?                          | Left subtree.       |
| What does V mean?                          | Visit current node. |
| What does R mean?                          | Right subtree.      |
| Preorder sequence?                         | VLR                 |
| Inorder sequence?                          | LVR                 |
| Postorder sequence?                        | LRV                 |
| Which traversal visits root first?         | Preorder            |
| Which traversal visits root in the middle? | Inorder             |
| Which traversal visits root last?          | Postorder           |

## Tree Reconstruction

| Question                                                       | Answer                     |
| -------------------------------------------------------------- | -------------------------- |
| Can inorder alone uniquely reconstruct a tree?                 | NO                         |
| Can preorder alone uniquely reconstruct a tree?                | NO                         |
| Can postorder alone uniquely reconstruct a tree?               | NO                         |
| Can preorder + postorder uniquely reconstruct any binary tree? | NO                         |
| Can preorder + inorder uniquely reconstruct a tree?            | YES, with distinct values. |
| Can postorder + inorder uniquely reconstruct a tree?           | YES, with distinct values. |
| First element of preorder?                                     | Root                       |
| Last element of postorder?                                     | Root                       |

## Tree Equality

| Question                          | Answer                                 |
| --------------------------------- | -------------------------------------- |
| What makes two trees equal?       | Same structure and corresponding data. |
| What if both pointers are NULL?   | TRUE                                   |
| What if only one pointer is NULL? | FALSE                                  |
| Time complexity?                  | O(n)                                   |
| Recursive space complexity?       | O(h)                                   |

---

# 🏁 11. Final Takeaways

- 💠 Tree traversal visits every node according to a defined order.
- ⚡ Preorder = Visit → Left → Right.
- 🔄 Inorder = Left → Visit → Right.
- 🛠️ Postorder = Left → Right → Visit.
- 🔍 Inorder traversal of a BST produces sorted values when keys are distinct.
- 🧪 Preorder + Inorder uniquely reconstructs a binary tree with distinct values.
- 🧪 Postorder + Inorder uniquely reconstructs a binary tree with distinct values.
- ⚠️ Preorder + Postorder alone does not guarantee uniqueness.
- 🔒 Tree equality requires identical structure and matching node values.
- 💻 Recursive traversal uses the call stack to manage subtree processing.

> [!IMPORTANT]
> **Core Mental Model**
>
> Don't memorize traversal outputs.
>
> Understand where the root is visited:
>
> 1. Preorder: Root comes first.
> 2. Inorder: Root comes between left and right.
> 3. Postorder: Root comes last.
>
> For reconstruction, remember:
>
> - Preorder identifies the root at the beginning.
> - Postorder identifies the root at the end.
> - Inorder identifies the boundary between left and right subtrees.
>
> Once you understand these three relationships, you can solve most binary tree traversal and reconstruction problems logically.
