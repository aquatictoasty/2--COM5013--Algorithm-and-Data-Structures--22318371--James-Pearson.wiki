# Architecture & Design

The application relies on a hybrid storage model in order to satisfy conflicting requirements (Instant Access / Ordered Display).

## 1. The Core Storage (Hybrid Model)
The references to Book objects are stored in two data structures simultaneously.

### A. Hash Map (The Primary Store)
• Implementation: Python dict (Open Addressing).

• Purpose: Unique ID (ISBN) Lookup.

• Complexity: O(1) Average Case.  

• Justification: A Sorted Array would require O(n) for insertion, which is too slow for a dynamic library. The Hash Map guarantees near- 
  instant access regardless of library size. 
 
### B. Binary Search Tree (The Index)
• Implementation: Custom BinarySearchTree class.

• Purpose: Search by Title and Alphabetical Display.

• Complexity: O(log n) Search, O(n) Ordered Traversal. 
 
• Optimisation: The BST is implemented iteratively. Standard recursive BSTs hit Python's recursion limit (typically 1000 frames). By using an 
  infinite loop (while True) and an explicit stack, this system is crash-proof even with the unlikelihood of unbalanced trees.

## 2. Loan Management (Encapsulation)
• Waitlists: Handled via collections.deque.

• Logic: Removing the first item from a standard list is O(n) because all elements shift. deque.popleft() is O(1).  

• Design: The queue is encapsulated inside the Book object, which adheres to OOP principles.


