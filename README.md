# Student-Management-System-JDBC
A console-based Student Management System developed using Core Java, JDBC and MySQL to perform student record management operations.


# Student Management System (Java + JDBC + MySQL)

A console-based Student Management System developed using **Core Java, JDBC, and MySQL**. This project demonstrates database connectivity and CRUD operations using Java Database Connectivity (JDBC).

## 🚀 Technologies Used

- Java
- JDBC (Java Database Connectivity)
- MySQL
- MySQL Connector/J
- Eclipse IDE

## 📌 Project Features

- Add a new student
- View all students
- Search student by ID
- Update student details
- Database connectivity using JDBC
- Execute SQL queries using PreparedStatement
- Retrieve records using ResultSet

> Delete Student functionality is planned as the next development step.

## 📂 Project Structure

```text
Student-Management-System-JDBC/
│
├── src/
│   └── com/
│       └── sms/
│           ├── main/
│           │   └── Main.java
│           │
│           ├── dao/
│           │   └── StudentDAO.java
│           │
│           ├── model/
│           │   └── Student.java
│           │
│           └── util/
│               └── DBConnection.java
│
├── .gitignore
└── README.md
```

## 🗄️ Database Configuration

Database Name: `student_management`

Table Name: `students`

### Table Structure

| Column | Data Type |
|---|---|
| student_id | INT (Primary Key) |
| student_name | VARCHAR(100) |
| age | INT |
| email | VARCHAR(100) |
| course | VARCHAR(100) |
| marks | DOUBLE |

### Create Database

```sql
CREATE DATABASE student_management;

USE student_management;

CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    age INT,
    email VARCHAR(100),
    course VARCHAR(100),
    marks DOUBLE
);
```

## ⚙️ How to Run the Project

1. Clone this repository.
2. Open the project in Eclipse IDE.
3. Install and configure MySQL.
4. Add MySQL Connector/J to the project build path.
5. Create the `student_management` database and `students` table.
6. Configure your MySQL username and password in `DBConnection.java`.
7. Run `Main.java`.

## 🎯 Learning Outcomes

Through this project, I practiced:

- Java OOP concepts
- JDBC architecture
- MySQL database operations
- PreparedStatement and ResultSet
- DAO (Data Access Object) design pattern
- Exception handling
- Java and database integration

## 👨‍💻 Author

**Goutam Nag**

B.Tech – Computer Science and Engineering

Interested in Java Backend Development and Software Engineering.

---

⭐ If you find this project useful, feel free to star the repository!