# Student Management System

A small Java Swing program for registering students, recording two marks each and listing their totals. The GitHub repository is named `Student-Managment-System`.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue)
![Status](https://img.shields.io/badge/status-academic%20project-lightgrey)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/Student-Managment-System)

> **Academic project.** First-year university coursework (a login class plus a grading-table program). It is intentionally small and uses plain arrays instead of a database. `Documentation.pdf` holds the original assignment write-up.

## What it does

The program implements the assignment "prepare a table of student name, Mark 1, Mark 2 and Total, with input taken from the keyboard". Everything is driven through `JOptionPane` dialogs.

## Features

- Welcome dialog with an instructions screen and an admin login step (`Main.java`)
- **Add a student**: name, Mark 1, Mark 2; the total is computed and running column totals are kept
- **Delete a student** by name
- **List students** in a `JTable` (name, marks, total) with a totals row
- Data held in fixed-size arrays (up to 500 entries)

## Architecture

```mermaid
flowchart TD
    A["Welcome dialog"] --> B["Instructions (optional)"]
    A --> C["Admin login dialog"]
    B --> C
    C -->|"credentials accepted"| D["AIUSystem.registration()<br/>main menu"]
    C -->|"rejected or cancelled"| X["Message and stop"]
    D --> E["Add a student"]
    D --> F["Delete a student"]
    D --> G["List students (JTable)"]
    D --> H["Exit"]
    E --> I[("Parallel arrays<br/>Students, mark1, mark2, total")]
    F --> I
    G --> I
    E --> D
    F --> D
    G --> D
```

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Java (default package, no build tool) |
| GUI | Java Swing (`JOptionPane`, `JTable`, `JScrollPane`) |
| Storage | In-memory arrays |

## Project structure

```text
Student-Managment-System/
├── AIUSystem.java      # menu, add / delete / list logic and the data arrays
├── Main.java           # welcome screen and login dialog
└── Documentation.pdf   # assignment brief and sample table
```

## Getting started

Prerequisite: a JDK. The student menu runs on its own:

```bash
git clone https://github.com/Syf-Almjd/Student-Managment-System.git
cd Student-Managment-System
mkdir -p out
javac -d out AIUSystem.java
java -cp out AIUSystem
```

> **Build note:** `Main.java` declares `public class System`, which `javac` rejects (checked with OpenJDK 27: the public class must live in `System.java`) and which would also shadow `java.lang.System`. The login screen therefore needs that class renamed before it can be compiled; the repository is kept as submitted. The login credentials are hard-coded in `Main.java` (see the sample inputs in `Documentation.pdf`).

## Status and limitations

Archived coursework. The list view prints a fixed set of 20 rows, input is not validated beyond integer parsing, and there is no persistence or test suite.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
