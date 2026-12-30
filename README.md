[README.md](https://github.com/user-attachments/files/37027169/README.md)
# Smart Task Manager

A simple full-stack Task Management web application built with **Spring Boot**, **Spring Data JPA**, **H2 Database**, and vanilla **HTML/CSS/JavaScript**.

## Features

### Backend (REST API)
- **GET `/api/tasks`** – Retrieve all tasks
- **GET `/api/tasks/{id}`** – Retrieve a single task by ID
- **POST `/api/tasks`** – Create a new task
- **PUT `/api/tasks/{id}`** – Update a task (title, description, completion status)
- **DELETE `/api/tasks/{id}`** – Delete a task
- **GET `/api/hello`** – Health check endpoint

### Frontend Improvements & Contributions
- **Modern Responsive UI:** Redesigned the interface with clean card layouts, improved spacing, and full mobile compatibility.
- **Task Filtering:** Added **All / Active / Completed** filter tabs to manage tasks easily.
- **Live Task Counter:** Displays active and total task counts (`active / total`) in the header.
- **Empty States:** Clear feedback messages when no tasks match the selected filter.

## Tech Stack
- **Java:** 21
- **Framework:** Spring Boot 3.4.2
- **Database:** H2 (File-based, console available at `/h2-console`)
- **Build Tool:** Maven
- **Frontend:** HTML5, CSS3, JavaScript (Fetch API)

## How to Run
1. Open the project in **IntelliJ IDEA**.
2. Make sure **JDK 21** is selected (`File > Project Structure > Project`).
3. Reload Maven dependencies from `pom.xml`.
4. Run `TaskmanagerApplication.java`.
5. Open your browser and go to: `http://localhost:8080`
    - *(Optional)* H2 Database Console: `http://localhost:8080/h2-console`

Miray Büyüktepe-73681
Selman Burak Uygurtürk-72922

