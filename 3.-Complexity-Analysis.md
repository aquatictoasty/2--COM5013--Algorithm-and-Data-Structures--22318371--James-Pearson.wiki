# Comparative Analysis & Big O Complexity

The decision to use a Hybrid approach was made after evaluating the Big O performance of all alternative architectures against the core requirements.

## 1. Comparison
| Architecture Option | 1. ISBN Lookup (Search) | 2. Add Book (Insertion) | 3. Sorted Display (Catalogue) | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **A. Unsorted List (Naive)** | O(n) (worst) | O(1) | O(n log n) (best) | Rejected: Search is too slow. |
| **B. Sorted Array** | O(log n) (all) | O(n) (worst) | O(n) (all)| Rejected: Insertion is too slow due to element shifting. |
| **C. Pure Hash Map** | **O(1)** (average)| **O(1)** (average) | O(n log n) (best) | Rejected: Requires expensive, on-demand sorting for the catalogue. |
| **D. Balanced Tree (AVL)**| O(log n) (all)| O(log n) (all)| O(n) (all)| Very good:, But O(1) ISBN lookup is superior and added complexity not worth it. |
| **E. Hybrid (Map + BST)** | **O(1)** (average)| O(log n) (average)| **O(n)** (all) | **Chosen:** Provides the best overall performance for all key features. |

## 2. The Sorting Bottleneck Justification

The Hybrid Model's biggest advantage is its **O(n) Sorted Traversal** via the BST, which eliminates the need to run an expensive sorting algorithm every time the catalogue is viewed.

| Sorting Algorithm | Time Complexity | Performance Justification |
| :--- | :--- | :--- |
| **Bubble Sort** | O(n^2) (worst) | **Rejected:** Very slow. 1 million books = up to 1 trillion operations. Not scalable. |
| **Merge Sort** | O(n log n) (all) | **Rejected:** Reliable, but still too slow to run for every catalogue request. 1 million books requires ~20 million steps. |
| **BST Traversal (Selected)**| **O(n)** (all)| **Accepted:** The catalogue is generated with a single, linear pass over the data, requiring only 1 million steps. This is the fastest possible reading time. |

## 3. Scalability Validation (1M Books) (Average case)

| Operation | Time Complexity | Performance (1M Books) |
| :--- | :--- | :--- |
| Insertion (Hash Map + BST) | O(n log n) | 3.2962 seconds |
| ISBN Lookup | **O(1)** | 0.00000191 seconds |
| Title Lookup | O(log n) | 0.00000620 seconds |
| Sorted Transversal | **O(n)** | 0.3517 seconds |


 