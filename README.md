# Library Management System

A Java-based console application for managing books, borrowers, and book borrowing/returning operations using MySQL and JDBC.

## Features

### Book Management
- Add new books
- Update book information
- Remove books
- List all books
- Search books by title, author, or genre
- Validate book quantity
- Prevent duplicate ISBN entries

### Borrower Management
- Add borrowers
- Update borrower information
- Remove borrowers
- List all borrowers

### Book Borrowing & Returning
- Borrow books by borrower ID and book ID
- Automatically decrease available book quantity when a book is borrowed
- Return books and restore available quantity
- Store borrowing records and due dates
- Calculate late-return fines

### Database Management
- MySQL database for persistent data storage
- JDBC for Java-to-MySQL connectivity
- Separate tables for books, borrowers, and borrowed books
- PreparedStatement-based database operations

## Technologies Used

- **Java**
- **JDBC**
- **MySQL 8.4**
- **SQL**
- **Git & GitHub**

## Project Structure

```text
Library Management System
│
├── src
│   └── com
│       └── librarymanagement
│           ├── Book.java
│           ├── Borrower.java
│           ├── BorrowedBook.java
│           ├── DBHelper.java
│           ├── Library.java
│           └── LibraryManagementSystem.java
│
├── lib
│   └── mysql-connector-j-8.0.33.jar
│
└── .gitignore
