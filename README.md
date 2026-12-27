# Library Management System

A C++ console application for a small in-memory book and borrower workflow.

## Features

- Add and list books; search by title, author, or ISBN.
- Register borrowers and view borrowing records.
- Issue books with a 14-day due date.
- Return books and calculate a late fine at ₹5 per overdue day.

## Build and run

```bash
g++ -std=c++17 Library_management_system.cpp -o library_management
./library_management
```

The application stores records in memory, so data does not persist after exit. This is a DSA practice project using structs, vectors, functions, and basic date handling.
