# User Management System 👤

A complete user management web application built with Spring Boot that implements full CRUD (Create, Read, Update, Delete) operations.

---

### 🛠️ Tech Stack
* **Backend:** Spring Boot 3.x, Spring Data JPA
* **Database:** H2 Database (In-Memory)
* **Frontend:** Thymeleaf, HTML5, CSS
* **Build Tool:** Maven

---

### ✨ Features
* **Create:** Add new users with name, email, and content.
* **Read:** Display all registered users in a responsive list.
* **Update:** Edit existing user profile information.
* **Delete:** Remove users with UI confirmation.
* **Persistence:** Automatic database table initialization with H2 Console access.

---

### 📂 Project Structure
```text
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
