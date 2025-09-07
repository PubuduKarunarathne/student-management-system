# Student Database App (Mini Project)

## Overview
A simple **console-based Java application** to manage student records using **MySQL database** and **JDBC**.

## Features
- Insert new students
- View all students
- Update student department
- Delete student record

## Requirements
- **Java 8** or later
- **MySQL Server**
- **MySQL Connector/J (JDBC Driver)** → place in `lib/` folder of your project

## Database Setup
```sql
CREATE DATABASE studentdb;
USE studentdb;

CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(50)
);
```

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/student-database-app.git
   cd student-database-app
   ```
2. Add MySQL Connector/J JAR file to your classpath.

   Example for Linux/Mac:
   ```bash
   javac -cp .:lib/mysql-connector-j-8.0.xx.jar src/*.java
   java -cp .:lib/mysql-connector-j-8.0.xx.jar src.Main
   ```

   Example for Windows (PowerShell):
   ```powershell
   javac -cp ".;lib/mysql-connector-j-8.0.xx.jar" src/*.java
   java -cp ".;lib/mysql-connector-j-8.0.xx.jar" src.Main
   ```

## Assumptions & Notes
- Default DB credentials in `DBConnection.java`:
  ```java
  private static final String URL = "jdbc:mysql://localhost:3306/studentdb";
  private static final String USER = "root";
  private static final String PASSWORD = "your_password";
  ```
  ➝ Update `USER` and `PASSWORD` with your MySQL credentials.
- Console-based, no GUI required.
- Tested on **Java 11 + MySQL 8.0**.
