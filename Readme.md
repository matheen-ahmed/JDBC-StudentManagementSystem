# 🎓 JDBC Student Management System

A console-based Student Management System built using **Java, JDBC, and MySQL**.

## 🚀 Features

* Add Student
* View All Students
* Search Student By ID
* Update Student Marks
* Delete Student
* Batch Insert Students
* Transaction Handling
* MySQL Database Integration

## 🛠️ Tech Stack

* Java
* JDBC
* MySQL
* IntelliJ IDEA

## 📂 Project Structure

```text
src
├── DBConnection.java
├── Student.java
├── StudentDAO.java
└── Main.java

database
└── schema.sql
```

## ⚙️ Database Setup

```sql
CREATE DATABASE jdbdlearnsql;

USE jdbdlearnsql;

CREATE TABLE students(
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    marks DOUBLE
);
```

## 📚 JDBC Concepts Covered

* JDBC Architecture
* Connection
* Statement
* PreparedStatement
* ResultSet
* CRUD Operations
* Batch Processing
* Transactions
* Exception Handling

## 🎯 Learning Outcomes

* Understanding JDBC workflow
* Working with MySQL using Java
* Handling transactions
* Performing CRUD operations
* Using PreparedStatement securely

## 👨‍💻 Author

Matheen Ahmed
