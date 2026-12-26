# C++ Templates & Return Types for DSA

Welcome to the C++ Templates and Return Types repository. This guide covers the return types and coding templates used while solving DSA problems in C++.

## Table of Contents

### 1. Why Return Types Matter
- 1.1 [Why choose the return type carefully?](#11-why-choose-the-return-type-carefully)
- 1.2 [Return by value vs in-place update](#12-return-by-value-vs-in-place-update)

### 2. Common Return Types
- 2.1 [Primitive types](#21-primitive-types)
- 2.2 [Vectors and nested vectors](#22-vectors-and-nested-vectors)
- 2.3 [Pairs and tuples](#23-pairs-and-tuples)
- 2.4 [Maps and sets](#24-maps-and-sets)
- 2.5 [Linear containers](#25-linear-containers)
- 2.6 [Pointers, nodes, and void](#26-pointers-nodes-and-void)

### 3. Coding Templates
- 3.1 [Graph traversal](#31-graph-traversal)
- 3.2 [Binary search and two pointers](#32-binary-search-and-two-pointers)
- 3.3 [Sliding window and prefix sum](#33-sliding-window-and-prefix-sum)

### 4. Study Tracks in This Repo
- 4.1 [Topic index](#41-topic-index)

---

## 1. Why Return Types Matter

### 1.1 Why choose the return type carefully?
- The signature is part of the contract with the caller and with online judges.
- The right type avoids extra copies, overflow, and ambiguous results.

### 1.2 Return by value vs in-place update
- Return a new result when the caller needs the original input unchanged.
- Update in place when the problem allows mutation and extra memory is costly.
- Use references for large outputs only when the ownership story is clear.

[Back to Top](#table-of-contents)

---

## 2. Common Return Types

### 2.1 Primitive types
- `int`, `long long`, `bool`, `char`, `double`.
- Use `long long` when sums or products can exceed 32-bit range.

### 2.2 Vectors and nested vectors
- `vector<int>` for lists, `vector<vector<int>>` for grids and adjacency lists.
- Reserve capacity when the size is known to avoid repeated reallocations.

### 2.3 Pairs and tuples
- `pair<int,int>` for coordinates, ranges, or two related answers.
- `vector<pair<int,int>>` for edge lists and interval lists.

### 2.4 Maps and sets
- `unordered_map` / `unordered_set` for average O(1) lookup.
- `map` / `set` when you need sorted order or lower_bound.

### 2.5 Linear containers
- `string` for text results.
- `stack`, `queue`, and `priority_queue` are usually working structures inside the function, then you return a vector or scalar.

### 2.6 Pointers, nodes, and void
- Linked-list and tree problems often return `Node*` or `TreeNode*`.
- `void` is correct when the problem asks you to mutate the input.

[Back to Top](#table-of-contents)

---

## 3. Coding Templates

### 3.1 Graph traversal
- BFS for unweighted shortest path.
- DFS for connectivity, cycles, and topological exploration.
- See [templates/GraphTraversal.md](./templates/GraphTraversal.md).

### 3.2 Binary search and two pointers
- Binary search needs a monotonic predicate.
- Two pointers work on sorted arrays, palindromes, and partitioning.
- See [templates/SearchAndPointers.md](./templates/SearchAndPointers.md).

### 3.3 Sliding window and prefix sum
- Sliding window maintains a valid range while moving left and right.
- Prefix sums answer range-sum queries in O(1) after O(n) prep.
- See [templates/SlidingWindowPrefixSum.md](./templates/SlidingWindowPrefixSum.md).

[Back to Top](#table-of-contents)

---

## 4. Study Tracks in This Repo

### 4.1 Topic index
- [Return types summary](./ReturnType%20in%20C++/Summary.md)
- [Primitive types](./ReturnType%20in%20C++/PrimitiveTypes.md)
- [Vectors](./ReturnType%20in%20C++/Vectors.md)
- [Pairs](./ReturnType%20in%20C++/Pairs.md)
- [Maps](./ReturnType%20in%20C++/Maps.md)
- [Sets](./ReturnType%20in%20C++/Sets.md)
- [Linear containers](./ReturnType%20in%20C++/LinearContainers.md)
- [Pointers](./ReturnType%20in%20C++/CustomPointers.md)
- [Void](./ReturnType%20in%20C++/VoidType.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
