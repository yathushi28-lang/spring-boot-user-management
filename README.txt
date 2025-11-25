User Management System
=====================

Description:
A complete user management web application built with Spring Boot that implements full CRUD operations (Create, Read, Update, Delete) for user data.

Technologies Used:
- Spring Boot 3.x
- H2 Database (in-memory)
- Thymeleaf Templates
- Spring Data JPA
- Maven

Features Implemented:
- Create new users with name, email, and content
- View all users in a list
- Edit existing user information
- Delete users with confirmation
- Automatic database table creation
- Responsive web interface

Assignment Requirements Met:
✅ Part A - User Interface Design
✅ Part B - CRUD Operations (Create, Select, Update, Delete)
✅ Part C - Domain Endpoints (GET, POST, DELETE mappings)

How to Run:
1. Open project in IntelliJ IDEA
2. Ensure Java 17+ is installed
3. Run UserManagementApplication.java
4. Open browser to: http://localhost:8080/users
5. Start managing users!

Project Structure:
src/
├── main/java/com/student/usermanagement/
│   ├── controller/UserController.java
│   ├── entity/User.java
│   ├── repository/UserRepository.java
│   └── UserManagementApplication.java
└── main/resources/
    ├── templates/users/
    │   ├── list.html
    │   └── form.html
    └── application.properties

Database Access:
- H2 Console: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:mem:testdb
- Username: sa
- Password: (leave empty)

Created for: In Class Assignment 2 - User Management System