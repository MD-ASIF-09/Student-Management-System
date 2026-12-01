# Student Management System

A console-based Student Management System built using **Java, JDBC, MySQL, and Maven**. This project demonstrates database connectivity, object-oriented programming, and CRUD operations for managing student records.

## Features

- Add new student records
- View all student records
- Update existing student details
- Delete student records
- Store and retrieve student data using MySQL
- Separate database access and application logic

## Technologies Used

- Java
- JDBC
- MySQL
- Maven

## Project Structure

```text
Student-Management-System/
├── src/
│   └── main/
│       └── java/
│           └── org/
│               └── example/
│                   ├── DBConnection.java
│                   ├── Main.java
│                   ├── Student.java
│                   ├── StudentDAO.java
│                   └── StudentService.java
├── pom.xml
└── README.md
```

## Prerequisites

- JDK
- MySQL Server
- Apache Maven
- IntelliJ IDEA (recommended)

## Database Setup

1. Start your MySQL Server.

2. Create the database:

   ```sql
   CREATE DATABASE student_management;
   ```

3. The application uses the following database connection URL:

   ```text
   jdbc:mysql://localhost:3306/student_management
   ```

4. Set the `DB_PASSWORD` environment variable to your MySQL password.

   **Windows PowerShell:**

   ```powershell
   $env:DB_PASSWORD = "your_mysql_password"
   ```

   Replace the placeholder with your actual MySQL password. This setting applies to the current PowerShell session.

   **Important:** Never commit database credentials or passwords to GitHub.

5. Ensure MySQL Connector/J is configured as a dependency in `pom.xml`.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/MD-ASIF-09/Student-Management-System.git
   ```

2. Open the project in IntelliJ IDEA.

3. Configure the MySQL database using the steps above.

4. Set the `DB_PASSWORD` environment variable in the environment used to run the application.

5. Reload the Maven project and allow dependencies to download.

6. Run `Main.java`.

## Learning Outcomes

This project demonstrates:

- Java classes and objects
- Object-oriented programming concepts
- JDBC database connectivity
- SQL CRUD operations
- PreparedStatement for executing SQL queries
- Maven dependency management
- Separation of application logic and database access

## Author

**Mohamed Asif**

- GitHub: [MD-ASIF-09](https://github.com/MD-ASIF-09)
