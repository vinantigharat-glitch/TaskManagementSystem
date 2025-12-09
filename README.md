Task Management System – Full Stack Application

The Task Management System is a full-stack web application built using Angular for the frontend, Spring Boot for the backend, and MySQL as the database.
It allows users to create, update, delete, and track tasks with an easy-to-use interface and secure backend services.

The project follows a clean layered architecture and communicates through REST APIs.

⭐ Backend Features (Spring Boot — TaskManagementSystem)
✔ User module
Add new users
Unique username validation
Store encrypted passwords (if enabled)

✔ Task module
Create new tasks
Update task details
Mark task as completed
Delete task
Fetch all tasks of a user

✔ Database Integration
MySQL used for persistent storage
Hibernate/JPA automates table creation (users, tasks)
One-to-Many relationship: One User → Many Tasks

✔ Layered Architecture
Controller – API endpoints
Service – Business logic
Repository – Database operations
Entity – Model classes
DTO – Transfer objects
Utility – Common functionality

✔ Runs on:
http://localhost:8080

⭐ Frontend Features (Angular — TaskManagementFrontEnd)
✔ User Interface
Clean and responsive Angular UI
Forms for adding and updating tasks
Table/list view for all tasks
Status indicators (Pending, In-Progress, Completed)

✔ REST API Integration
Angular services communicate with Spring Boot APIs
Fetch, create, update, delete tasks using HTTPClient
Error handling and validations included

✔ Runs on:
http://localhost:4200

🎯 Tech Stack
--Frontend--
Angular
TypeScript
HTML / CSS
Angular Services & Components
RxJS / Observables

--Backend--
Spring Boot
Spring Web
Spring Data JPA (Hibernate)
MySQL
Maven
Java 17

--Architecture Flow--
Angular UI → Angular Service → REST API → Spring Boot → JPA/Hibernate → MySQL

🧩 Core Functionalities
✔ Add Task
✔ View Tasks
✔ Edit Task
✔ Delete Task
✔ Mark as Completed
✔ View Tasks by User

🚀 End-to-End Process
Angular UI takes task input
Angular sends HTTP request to backend
Spring Boot processes and stores data in MySQL
Backend returns JSON response
Angular updates UI accordingly
