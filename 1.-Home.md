# University Library Management System 
### Module: COM5013 Algorithms and Data Structures. 
### Student ID: 22318371 
### Name: James Pearson

## Project Overview.

This project is a high-performance console application designed to simulate a university library system. The primary design goal is to prioritise speed, reliability, fairness, and scalability to handle collections of over 1,000,000 items.  
This system utilises a Hybrid Data Structure approach. It combines a Hash Map for instant lookups with a Binary Search Tree (BST) for ordered cataloguing.

## Key Features

• Instant Lookup: Retrieve books by ISBN in O(1) time using Python's optimised dictionary.  
• Sorted Catalogue: View all books alphabetically using an in-order traversal of a BST, which avoids expensive O(n log n) sorting algorithms.  
• Fair Waitlists: Implements a First-In, First-Out (FIFO) system using O(1) queues (Deques) to manage popular books.  
• Robustness: Uses an iterative implementation of the BST to prevent RecursionError on deep trees.
