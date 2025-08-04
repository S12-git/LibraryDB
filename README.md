# 📚 LibraryDB - Database Schema Design (Task 1)

## 🚀 Objective
This project involves designing a **Library Management System** database using **MySQL**. The task includes:
- Creating the **LibraryDB** database.
- Defining tables with primary and foreign keys.
- Establishing relationships between entities.
- Designing an ER Diagram to visualize the schema.

## 🛠 Tools Used
- MySQL Workbench (for schema and ER Diagram)
- SQL (DDL Commands)
- GitHub (for version control and submission)

## 🗄 Database Schema Overview
The following entities are part of **LibraryDB**:
1. **Members** — Library members who borrow books.
2. **Authors** — Authors who wrote the books.
3. **Books** — Library collection of books.
4. **Borrow_Records** — Tracks borrowing activities.

## 🔗 Entity Relationships
- A **Member** can borrow many **Books**.
- A **Book** is written by one **Author**.
- **Borrow_Records** links **Members** and **Books** with borrow/return status.

## 📝 SQL Script Summary
1. Drop existing LibraryDB (if any) to avoid duplication.
2. Create the **LibraryDB** database.
3. Define tables:
   - `Members`- `member_id`
   - `Authors` - `author_id`
   - `Books` -`book_id` and  to `Authors`
   - `Borrow_Records` - `record_id` -`Members` and `Books`
4. Foreign Keys are set up to maintain referential integrity.
5. ENUM is used in `Borrow_Records` to track the loan status.

## 📊 ER Diagram
An ER diagram illustrating all tables and relationships is included in the repository (`ER_Diagram.png`).

## 📂 Project Structure
