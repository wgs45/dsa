# 💠 Binary Trees

> [!ABSTRACT]
> **Domain:** Data Structures & Algorithms
> **Topic:** Binary Trees
> **Focus:** Tree Terminology · Structural Properties · Mathematical Proofs · Representations
> **Learning Path:** Intuition → Formal Logic → Applied Example → Recap

---

# 💠 01. Tree Fundamentals

## 🧠 Intuition — Why Trees?

A **Tree** is a hierarchical data structure used to represent relationships between objects.

Unlike linear structures such as arrays, linked lists, and queues, trees organize data into parent-child relationships.

**Real-world applications:**

- 📁 File systems and directory structures.
- 🌐 HTML DOM and XML documents.
- 🔍 Database indexing and searching.
- 🧭 Decision trees and hierarchical classification.

## 🧪 Formal Logic — Definition of a Tree

A tree is a finite set of one or more nodes satisfying these conditions:

1. There is one specially designated node called the **Root**.
2. The remaining nodes are partitioned into `n >= 0` disjoint sets: `T1, T2, ..., Tn`.
3. Each set is itself a tree, called a **Subtree** of the root.

### Tree Structure

```text
              Root
             /    \
          Node A  Node B
          /  \       \
       Node C Node D  Node E
```

**Key characteristics:**

- One root node.
- Every non-root node has exactly one parent.
- No cycles exist.
- Every node is reachable from the root.

## 🛠️ Applied Example — Hierarchical Structure

```text
University
├── Engineering
│   ├── Computer Science
│   └── Electrical Engineering
└── Business
    ├── Finance
    └── Management
```

**System Impact:** Trees provide an efficient way to model hierarchical relationships and enable recursive traversal of structured data.

---

# 💠 02. Tree Terminology

## 🧠 Intuition — Understanding Relationships

Every node has a structural role determined by its position and connections.

Understanding these terms is essential before studying tree algorithms.

## 🧪 Formal Logic — Core Terminology

| Term            | Definition                                                  |
| --------------- | ----------------------------------------------------------- |
| Root            | Topmost node; has no parent.                                |
| Node            | An individual element in a tree.                            |
| Edge / Branch   | Connection between two nodes.                               |
| Degree of Node  | Number of children a node has.                              |
| Degree of Tree  | Maximum degree among its nodes.                             |
| Leaf / Terminal | Node with degree 0.                                         |
| Nonterminal     | Node with at least one child.                               |
| Parent          | Immediate predecessor of a node.                            |
| Child           | Immediate descendant of a parent.                           |
| Siblings        | Nodes sharing the same parent.                              |
| Ancestor        | Any node along the path from root to a node.                |
| Descendant      | Any node below a particular node.                           |
| Subtree         | A node together with all its descendants.                   |
| Level           | Position of a node relative to the root.                    |
| Height / Depth  | Length of the longest root-to-leaf path, measured in edges. |

> [!IMPORTANT]
> **Degree of a node != Degree of a tree.**
>
> - Node degree: Number of children of that particular node.
> - Tree degree: Maximum number of children possessed by any node in the tree.

### 📐 Level Convention

Using the common convention where the root is at level 1:

```text
                 A              Level 1
               /   \
              B     C           Level 2
             / \     \
            D   E     F          Level 3
           /
          G                       Level 4
```

| Node | Level | Degree |
| ---- | ----: | -----: |
| A    |     1 |      2 |
| B    |     2 |      2 |
| C    |     2 |      1 |
| D    |     3 |      1 |
| E    |     3 |      0 |
| F    |     3 |      0 |
| G    |     4 |      0 |

**Tree height:** 4 levels, or 3 edges.

> [!NOTE]
> Some textbooks define root depth as 0 instead of level 1. Always check the convention used in the question.

## 🛠️ Applied Example — Identifying Relationships

Given:

```text
          A
         / \
        B   C
       / \
      D   E
```

- Root: A
- Parent of D: B
- Children of B: D, E
- Siblings: D and E
- Ancestors of D: A, B
- Leaves: C, D, E
- Degree of A: 2
- Degree of B: 2
- Degree of tree: 2

**System Impact:** Correctly identifying node relationships is foundational for implementing traversal, insertion, deletion, and searching algorithms.

---

# 💠 03. Binary Trees

## 🧠 Intuition — Why Binary Trees?

A Binary Tree is a specialized tree where each node can have at most two children.

This restriction creates predictable structural properties that make searching, sorting, and hierarchical processing easier.

## 🧪 Formal Logic — Definition

A binary tree is a finite set of nodes that is either:

1. Empty.
2. Consists of a root and two disjoint binary trees called:
   - Left Subtree
   - Right Subtree

### Structural Representation

```text
              Root
             /    \
       Left Child  Right Child
           /           \
      Subtree L     Subtree R
```

**Important properties:**

- Every node has at most two children.
- Left and right subtrees are distinguishable.
- A node may have zero, one, or two children.
- Left and right children are not interchangeable.

### 🌳 General Tree → Binary Tree

Any general tree can be represented as a binary tree using the **Left-Child Right-Sibling (LCRS)** representation.

| Binary Pointer | Meaning      |
| -------------- | ------------ |
| Left Child     | First child  |
| Right Child    | Next sibling |

## 🛠️ Applied Example — Binary Tree Shapes

### Complete Binary Tree

```text
           A
         /   \
        B     C
       / \   /
      D   E F
```

All levels are completely filled except possibly the last, which is filled from left to right.

### Skewed Binary Tree

```text
        A
         \
          B
           \
            C
             \
              D
```

A tree where every internal node has only one child, forming a chain.

**System Impact:** Binary trees provide a structured foundation for binary search trees, heaps, expression trees, and many recursive algorithms.

---

# 💠 04. Mathematical Properties of Binary Trees

## 🧠 Intuition — Why These Properties Matter

Binary trees have predictable maximum sizes.

These properties help estimate:

- Memory requirements.
- Maximum number of nodes.
- Tree height.
- Structural relationships between leaves and internal nodes.

## 🧪 Formal Logic — Maximum Nodes per Level

The maximum number of nodes at level `i` is:

```text
N(i) = 2^(i-1), where i >= 1
```

Each node can produce at most two children.

### Example

| Level | Maximum Nodes |
| ----- | ------------: |
| 1     |             1 |
| 2     |             2 |
| 3     |             4 |
| 4     |             8 |
| 5     |            16 |

```text
                 A                 1
              /     \
             B       C             2
            / \     / \
           D   E   F   G           4
          / \ / \ / \ / \
         H  I J K L M N O          8
```

## 🧪 Formal Logic — Maximum Nodes in a Binary Tree

For a binary tree with height `k`, measured in levels:

```text
N(max) = 2^k - 1
```

Derivation:

```text
N(max) = 1 + 2 + 4 + ... + 2^(k-1)
```

Using the geometric series:

```text
N(max) = 2^k - 1
```

### Example

For a tree with 4 levels:

```text
N(max) = 2^4 - 1
       = 16 - 1
       = 15
```

<details>
<summary>🧪 Proof by Mathematical Induction</summary>

**Base Case:**

For `k = 1`:

```text
N(1) = 2^1 - 1
     = 1
```

The property holds.

**Inductive Hypothesis:**

Assume the maximum number of nodes for `k` levels is:

```text
N(k) = 2^k - 1
```

**Inductive Step:**

The next level can contain at most twice as many nodes as the previous level.

```text
N(k+1) = 2 * N(k) + 1
```

Substitute the hypothesis:

```text
N(k+1) = 2 * (2^k - 1) + 1
       = 2^(k+1) - 2 + 1
       = 2^(k+1) - 1
```

Therefore, the property holds for all `k >= 1`.

</details>

> [!IMPORTANT]
> **Height convention matters.**
>
> If height is measured in edges and the root is at height 0, the maximum number of nodes is:
>
> `N(max) = 2^(h+1) - 1`

## 🧪 Formal Logic — Leaf Nodes vs Degree-2 Nodes

For any nonempty binary tree:

```text
n0 = n2 + 1
```

Where:

| Variable | Meaning                               |
| -------- | ------------------------------------- |
| `n0`     | Number of leaf nodes (zero children). |
| `n1`     | Number of nodes with one child.       |
| `n2`     | Number of nodes with two children.    |
| `n`      | Total number of nodes.                |
| `B`      | Total number of branches (edges).     |

### Proof

Total nodes:

```text
n = n0 + n1 + n2
```

A tree with `n` nodes has exactly `n - 1` edges:

```text
B + 1 = n
```

Count edges based on children:

```text
B = n1 + 2*n2
```

Substitute:

```text
n1 + 2*n2 + 1 = n0 + n1 + n2
```

Cancel `n1` and simplify:

```text
n0 = n2 + 1
```

### 🛠️ Applied Example

```text
             A
           /   \
          B     C
         / \     \
        D   E     F
```

- Leaf nodes: D, E, F → `n0 = 3`
- Degree-2 nodes: A, B → `n2 = 2`
- Degree-1 nodes: C → `n1 = 1`

Verify:

```text
n0 = n2 + 1
  3 = 2 + 1
```

The property holds.

**System Impact:** These mathematical properties allow developers to verify tree structures and derive memory or node-count constraints without traversing every node.

---

# 💠 05. Full vs Complete Binary Trees

## 🧠 Intuition — Why the Difference Matters

Full and complete binary trees are often confused because both describe highly structured trees.

However, they impose different structural requirements.

## 🧪 Formal Logic — Comparison

| Property           | Full Binary Tree                  | Complete Binary Tree                                       |
| ------------------ | --------------------------------- | ---------------------------------------------------------- |
| Definition         | Every level is completely filled. | Every level except possibly the last is completely filled. |
| Last Level         | Completely filled.                | Filled from left to right.                                 |
| Missing Children   | Not allowed.                      | Allowed only at the right side of the last level.          |
| Node Count         | `2^k - 1` for `k` levels.         | Can contain any valid count for its height.                |
| Common Application | Theoretical structures.           | Binary heaps.                                              |

### Full Binary Tree

```text
              A
            /   \
           B     C
          / \   / \
         D   E F   G
```

Every possible position is occupied.

For a full binary tree with `k` levels:

```text
N = 2^k - 1
```

### Complete Binary Tree

```text
              A
            /   \
           B     C
          / \   /
         D   E F
```

All levels except the last are full.

The final level is filled from left to right without gaps.

> [!WARNING]
> A perfect binary tree is both full and complete. However, the term **full binary tree** is sometimes used differently across textbooks.
>
> In this lecture, full means all levels are completely filled.

## 🛠️ Applied Example — Binary Heap

A Binary Heap uses a complete binary tree structure.

Why?

- Predictable height.
- Efficient array representation.
- No unnecessary gaps in the last level.
- Efficient insertion and deletion.

**System Impact:** Understanding completeness is essential for implementing heaps and priority queues using compact sequential storage.

---

# 💠 06. Binary Tree Representations

## 🧠 Intuition — How Do We Store Trees?

A tree is an abstract structure, but computers need a concrete memory representation.

Two common approaches:

1. Sequential Representation (Array).
2. Linked Representation (Pointers).

## 🧪 Formal Logic — Sequential Representation

A complete binary tree can be stored in an array.

For **1-based indexing**, the relationships are:

| Operation   | Formula     | Condition        |
| ----------- | ----------- | ---------------- |
| Parent      | `i / 2`     | `i != 1`         |
| Left Child  | `2 * i`     | `2 * i <= n`     |
| Right Child | `2 * i + 1` | `2 * i + 1 <= n` |

Where:

- `i` = Current node index.
- `n` = Total number of nodes.

### Example

```text
               A
             /   \
            B     C
           / \   /
          D   E F
```

Array representation:

| Index | 1   | 2   | 3   | 4   | 5   | 6   |
| ----- | --- | --- | --- | --- | --- | --- |
| Value | A   | B   | C   | D   | E   | F   |

### Index Relationships

For node `B` at index 2:

- Parent: `2 / 2 = 1` → A
- Left Child: `2 * 2 = 4` → D
- Right Child: `2 * 2 + 1 = 5` → E

For node `C` at index 3:

- Parent: `3 / 2 = 1` → A
- Left Child: `3 * 2 = 6` → F
- Right Child: `3 * 2 + 1 = 7` → Does not exist.

### ⚡ Optimization — Complexity

| Operation                         | Time Complexity |
| --------------------------------- | --------------- |
| Access by Index                   | O(1)            |
| Find Parent                       | O(1)            |
| Find Children                     | O(1)            |
| Insert at Next Available Position | O(1)            |
| Delete Last Node                  | O(1)            |

[!WARNING] These insertion and deletion costs assume a complete-tree structure and a known array size; heap insertion and deletion additionally require O(log n) reheapification.

### Disadvantages

- Wasted memory for sparse or skewed trees.
- Insertion and deletion can require reorganizing elements.
- Not suitable for arbitrary tree shapes without potentially large unused array regions.

## 🛠️ Applied Example — C Array Implementation

```c
#include <stdio.h>

int main(void) {
    char tree[] = {'A', 'B', 'C', 'D', 'E', 'F'};
    int n = 6;
    int i = 2;  // Current node: B (1-based index)

    printf("Parent: %c\n", tree[i / 2 - 1]);

    if (2 * i <= n)
        printf("Left: %c\n", tree[2 * i - 1]);

    if (2 * i + 1 <= n)
        printf("Right: %c\n", tree[2 * i]);

    return 0;
}
```

**System Impact:** Array-based representation enables constant-time index relationships, making it particularly effective for complete binary trees and heaps.

---

# 💠 07. Linked Representation

## 🧠 Intuition — Why Pointers?

Unlike sequential representation, linked representation stores each node independently.

Each node contains:

- Data.
- Pointer to the left child.
- Pointer to the right child.

This allows the tree to grow dynamically without requiring a continuous array.

## 🧪 Formal Logic — Node Structure

### C Structure Definition

```c
typedef struct node *tree_pointer;

typedef struct node {
    int data;                    // Stores node value
    tree_pointer left_child;     // Points to left subtree
    tree_pointer right_child;    // Points to right subtree
} node;
```

### Memory Layout

```text
             Node
       ┌───────────────┐
       │     Data      │
       ├───────────────┤
       │  Left Child   │
       ├───────────────┤
       │  Right Child  │
       └───────────────┘
```

### Linked Tree Example

```text
              [A]
             /   \
           [B]   [C]
          /  \
        [D]  [E]
```

Each node contains pointers connecting it to its children.

## 🛠️ Applied Example — Creating a Node

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct node {
    int data;
    struct node *left_child;
    struct node *right_child;
} Node;

Node *create_node(int value) {
    Node *new_node = malloc(sizeof(Node));  // Allocate memory

    if (new_node == NULL)
        return NULL;                        // Handle allocation failure

    new_node->data = value;                 // Assign data
    new_node->left_child = NULL;            // Initialize left pointer
    new_node->right_child = NULL;           // Initialize right pointer

    return new_node;                        // Return node address
}

int main(void) {
    Node *root = create_node(10);

    if (root == NULL)
        return 1;

    root->left_child = create_node(20);
    root->right_child = create_node(30);

    free(root->left_child);                 // Free child nodes
    free(root->right_child);
    free(root);                             // Free root

    return 0;
}
```

**System Impact:** Linked representation supports dynamically allocated, irregular tree structures without wasting memory on unused array positions.

---

# ⚡ 08. Sequential vs Linked Representation

## 🧪 Formal Comparison

| Feature          | Sequential (Array)        | Linked (Pointer)                                |
| ---------------- | ------------------------- | ----------------------------------------------- |
| Memory           | Contiguous                | Non-contiguous                                  |
| Storage          | Array indices             | Node pointers                                   |
| Parent Access    | O(1)                      | Requires traversal unless parent pointer exists |
| Child Access     | O(1)                      | O(1)                                            |
| Memory Overhead  | Low per node              | Additional pointer storage                      |
| Sparse Trees     | Inefficient               | Efficient                                       |
| Dynamic Growth   | Limited by array capacity | Naturally dynamic                               |
| Best Application | Complete Binary Trees     | General Binary Trees                            |

## ⚡ Optimization — Choosing the Right Representation

Use sequential representation when:

- The tree is complete or nearly complete.
- Fast index-based access is important.
- Implementing binary heaps.

Use linked representation when:

- The tree has an irregular structure.
- Dynamic insertion and deletion are required.
- Memory should not be reserved for missing child positions.

---

# 🔄 09. Knowledge Integration — Revision Workflow

## 🧠 Conceptual Connection

```text
                 TREE
                  │
          Hierarchical Structure
                  │
            BINARY TREE
                  │
         ┌────────┴────────┐
         │                 │
    Properties        Representations
         │                 │
    ┌────┴────┐       ┌────┴────┐
    │         │       │         │
  Height   Node     Array    Linked
           Counts
    │         │       │         │
    └────┬────┘       └────┬────┘
         │                 │
    Full / Complete    Implementation
         │                 │
         └────────┬────────┘
                  │
             APPLICATIONS
                  │
           Heap / BST / AST
```

## 🏁 Rapid Revision — Interview Cheat Sheet

| Question                                        | Answer        |
| ----------------------------------------------- | ------------- |
| Maximum children in a binary tree node?         | 2             |
| Maximum nodes at level `i`?                     | `2^(i-1)`     |
| Maximum nodes for `k` levels?                   | `2^k - 1`     |
| Number of edges in a tree?                      | `n - 1`       |
| Relationship between leaves and degree-2 nodes? | `n0 = n2 + 1` |
| Parent index (1-based)?                         | `i / 2`       |
| Left child index (1-based)?                     | `2 * i`       |
| Right child index (1-based)?                    | `2 * i + 1`   |
| Best representation for a heap?                 | Array         |
| Best representation for an irregular tree?      | Linked        |
| Leaf node degree?                               | 0             |
| Root parent?                                    | None          |

## 🏁 Final Takeaways

- 💠 A tree is a hierarchical, non-linear data structure.
- 🌳 A binary tree allows at most two children per node.
- 🧪 Maximum nodes per level follow powers of two.
- ⚡ Maximum nodes for `k` levels equal `2^k - 1`.
- 🔍 Leaf nodes always equal degree-2 nodes plus one in a nonempty binary tree.
- 📐 Full and complete binary trees have different structural requirements.
- 🛠️ Sequential representation uses array indices.
- 🔗 Linked representation uses pointers and dynamic memory.

> [!IMPORTANT]
> **Core Mental Model**
>
> Don't memorize binary tree formulas independently.
>
> Understand the structure first:
>
> 1. Every node can have at most two children.
> 2. Each level can contain twice as many nodes as the previous level.
> 3. Every non-root node contributes exactly one incoming edge.
> 4. Array indexing follows the parent-child position.
> 5. Pointer representation follows explicit memory connections.
>
> Once these relationships become intuitive, most binary tree properties can be derived rather than memorized.
