# Student Management System
A console-based Java JDBC application backed by MySQL. Supports creating, reading, updating and deleting student records, including search by ID. Prepared statements bind user input safely. Email is unique and IDs are generated automatically.

## Requirements
JDK 8 or newer, running MySQL Server, and a compatible MySQL Connector/J JAR (https://dev.mysql.com/downloads/connector/j/).

## Windows setup
1. Open MySQL Workbench, connect to your local server, open schema.sql and execute it. Alternatively, from Command Prompt in this folder run `mysql -u root -p < schema.sql` if mysql is on PATH.
2. Download and extract Connector/J. Create a `lib` folder and place the connector JAR there.
3. Open Command Prompt in the project folder and run:

```bat
javac -d out src\StudentManagement.java
java -cp "out;lib/*" StudentManagement
```

Enter your MySQL username and password when prompted. Default server address is localhost:3306; change the JDBC URL in source if your port differs. On Linux/macOS use `java -cp "out:lib/*" StudentManagement`.

## Manual test checklist
- Add a fictional student (Aman Kumar, aman@example.com, B.Tech).
- View students and note the generated ID.
- Search that ID, update the course, and search again.
- Restart the program and verify the record persists.
- Delete the record and verify it no longer appears.
- Try a duplicate email and an invalid numeric ID.

## Interview notes
JDBC connects Java to a relational database. PreparedStatement uses placeholders for values instead of concatenating user input into SQL. CRUD means Create, Read, Update and Delete. The primary key uniquely identifies a student. Try-with-resources closes database resources automatically.

This starter project was generated with AI assistance. Compile and test locally, understand the code, and describe your own contributions accurately when submitting it.
