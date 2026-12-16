# BookShelf Manager

A Python command-line inventory application for managing a bookstore's books and stock. The project includes both a functional implementation and an object-oriented version backed by SQLite.

## Features

- Add books and associate them with authors
- Search by title or author
- View inventory and availability
- Update prices and stock, restock items, and record sales
- Generate inventory reports, including dated text-file exports in the object-oriented version

## Implementations

- **Object-oriented:** `OOP_Version/bookshelf_manager_OOP.py` separates book data, database access, inventory rules, and the CLI.
- **Functional:** `Functional_Version/bookshelf_manager_Functional.py` contains the earlier procedural version.

## Requirements

- Python 3
- SQLite, included with Python's standard library

No third-party packages are required.

## Run

From the repository root, start either version:

```bash
python OOP_Version/bookshelf_manager_OOP.py
```

Or run the functional version:

```bash
python Functional_Version/bookshelf_manager_Functional.py
```

The application stores its inventory in a local SQLite database. Keep a backup of any database you want to preserve.

## Learning goals

This project explores Python classes and dataclasses, separation of concerns, relational data modeling, parameterized SQL, input validation, and command-line application design.
