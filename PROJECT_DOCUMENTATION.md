# University Library Management System (ULMS)

## 1. Introduction

The University Library Management System (ULMS) is a database project developed to manage and organize the operations of a university library using Oracle Database and PL/SQL.

The system provides an organized way to manage books, authors, categories, library branches, staff, members, reservations, loans, fines, and payments.

## 2. Project Objectives

- Organize and manage library information.
- Store and retrieve book records efficiently.
- Manage library members and staff.
- Track book borrowing and return operations.
- Handle reservations and overdue fines.
- Record and manage payments.
- Maintain data accuracy and consistency.

## 3. Technologies Used

- Oracle Database
- Oracle SQL
- PL/SQL
- Oracle Live SQL
- GitHub

## 4. Database Structure

The database consists of 12 main tables:

| Table | Description |
|---|---|
| AUTHORS | Stores author information. |
| CATEGORIES | Stores book categories. |
| BOOKS | Stores book details. |
| BRANCHES | Stores library branch information. |
| BOOK_COPIES | Tracks individual book copies. |
| DEPARTMENTS | Stores department information. |
| STAFF | Stores library staff information. |
| MEMBERS | Stores library member information. |
| RESERVATIONS | Manages book reservations. |
| LOANS | Records borrowing and return transactions. |
| FINES | Stores overdue fines. |
| PAYMENTS | Records fine payments. |

## 5. Main System Features

### Book Management
- Add and manage books.
- Organize books by category and author.
- Track individual book copies.

### Member Management
- Store member information.
- Manage library membership records.

### Staff Management
- Maintain staff information.
- Associate staff members with departments and branches.

### Reservation Management
- Record book reservations.
- Track reservation status.

### Loan Management
- Record borrowing transactions.
- Track borrowing and return dates.
- Manage loan status.

### Fine and Payment Management
- Record overdue fines.
- Track payment transactions.
- Maintain payment records.

## 6. Database Programming Features

The project uses Oracle SQL and PL/SQL features, including:

- Primary Keys and Foreign Keys.
- Constraints for data integrity.
- Stored Procedures.
- Functions.
- Database Triggers.
- Views.
- Cursor-based operations.
- SQL Queries.

## 7. Entity Relationship Diagram (ERD)

The Entity Relationship Diagram (ERD) illustrates the database entities, their attributes, and the relationships between them.

The ERD will be included in the project repository as a separate file.

## 8. Database Implementation

The database is implemented using Oracle SQL and PL/SQL.

The main SQL script includes:
- Table creation statements.
- Relationship and constraint definitions.
- Sample data insertion.
- Stored procedures and functions.
- Triggers and views.
- SQL queries for testing.

## 9. How to Run the Project

1. Open Oracle Live SQL.
2. Sign in to your Oracle account.
3. Open the SQL Worksheet.
4. Copy the contents of `database/ULMS_Database.sql`.
5. Execute the script.
6. Run the provided queries to test the database.

## 10. Project Purpose

This project was developed for academic purposes as part of a Database Concepts and Design course.

It demonstrates practical knowledge of relational database design, SQL, and PL/SQL programming.

## 11. Conclusion

The University Library Management System provides a structured database solution for managing university library operations. It demonstrates how database concepts and programming techniques can be applied to build an organized and reliable information system.

---

**Project:** University Library Management System (ULMS)  
**Database Platform:** Oracle Database  
**Programming Language:** SQL and PL/SQL  
**Project Type:** Academic Database Project
