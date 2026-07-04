# dsa-algorithms

Data Structures and Algorithms implemented in **Python**.

## Overview

This repository contains Python implementations of common data structures and algorithms, mainly for learning, practice, and interview preparation. [page:1]

## Contents

- Arrays and strings
- Linked lists (singly, doubly, circular)
- Stacks and queues
- Trees and binary search trees
- Graphs and traversal algorithms (DFS, BFS)
- Sorting algorithms (bubble, insertion, selection, merge, quick)
- Searching algorithms (linear, binary)
- Hash tables / dictionaries
- Recursion and backtracking patterns

## Folder structure

- `data_structures/` – core data structure implementations (classes, helper methods).
- `algorithms/` – algorithm implementations grouped by topic (sorting, searching, graph, etc.).
- `problems/` – practice problems and solutions using the implementations.
- `tests/` – unit tests for data structures and algorithms (if added). [page:1]

Adjust folder names if they differ in your repo.

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/sriram14062007-glitch/dsa-algorithms.git
   cd dsa-algorithms
   ```

2. (Optional) Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Linux/macOS
   .venv\Scripts\activate      # Windows
   ```

3. Run example scripts or tests:
   ```bash
   python examples/stack_example.py
   pytest                      # if you use pytest
   ```

Update the script names to match your files.

## Usage example

```python
from data_structures.stack import Stack

s = Stack()
s.push(10)
s.push(20)
print(s.pop())   # 20
print(s.peek())  # 10
```

You can follow similar patterns for queues, lists, trees, and graphs.

## Goals

- Build a clear reference for DSA in Python.
- Practice clean code, comments, and tests.
- Use this as preparation material for coding interviews and competitive programming.

## Contributing

If you find bugs or want to add new data structures/algorithms:

- Open an issue describing the change.
- Create a pull request with clear commit messages and basic tests.

---

