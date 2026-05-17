# "Task Flow" - Full-Stack Developer Curriculum

Welcome to the Task Flow curriculum! This project is designed to help you understand the end-to-end flow of a modern web application, from basic REST APIs to real-time event-driven systems.

## Project Overview
You will be building a **Real-time Task Management System**. The project is divided into five incremental modules.

## How to use this guide
1.  **Read the instructions** for each module in this file.
2.  **Complete the exercises** and implementation steps.
3.  **Document your decisions** in `WORKBOOK.md` whenever you see an "Architecture Exercise" prompt.
4.  **Verify your work** using the provided verification steps.

---

## Module 1: Infrastructure & Architecture Setup

### Goal
Establish the foundational infrastructure and start thinking about how components fit together.

### Steps
1.  **Initialize your workbook:** Open `WORKBOOK.md` and complete **Architecture Exercise 1**.
2.  **Infrastructure with Docker:** We need a database and a message broker.
    *   Create a `docker-compose.yml` file in the root directory.
    *   Configure two services:
        *   `db`: Using `postgres:latest`.
        *   `rabbitmq`: Using `rabbitmq:3-management`.
3.  **Start the infrastructure:** Run `docker-compose up -d`.
4.  **Verify:**
    *   Access the RabbitMQ Management UI at `http://localhost:15672` (default guest/guest).
    *   Ensure you can connect to PostgreSQL on port `5432`.

---

## Module 2: Core Backend (REST API)

### Goal
Build a robust RESTful API using Spring Boot to handle task data.

### Steps
1.  **Generate a Spring Boot project:** Use Spring Initializr (or your IDE) to create a project in a `/backend` folder.
    *   **Dependencies:** Spring Web, Spring Data JPA, PostgreSQL Driver, Lombok.
2.  **Database Configuration:** Update `src/main/resources/application.properties` to connect to your Dockerized Postgres.
3.  **Domain Model:** Create a `Task` entity with fields: `id`, `title`, `description`, `status` (e.g., TODO, IN_PROGRESS, DONE), and `priority` (e.g., LOW, MEDIUM, HIGH).
4.  **Persistence:** Create a `TaskRepository` interface extending `JpaRepository`.
5.  **Service & Controller:** Implement a `TaskController` with the following endpoints:
    *   `GET /api/tasks`: Get all tasks.
    *   `POST /api/tasks`: Create a new task.
    *   `PUT /api/tasks/{id}`: Update an existing task.
    *   `DELETE /api/tasks/{id}`: Delete a task.

---

## Module 3: Core Frontend (Angular)

### Goal
Build a user interface to interact with your tasks.

### Steps
1.  **Initialize Angular:** Create a new Angular project in the `/frontend` folder: `ng new task-flow-fe`.
2.  **Service Layer:** Create a `TaskService` to handle HTTP calls to your Spring Boot API.
3.  **Dashboard:** Create a component to list all tasks in a table or card view.
4.  **Task Creation:** Create a form to add new tasks.
5.  **Task Management:** Add buttons to update task status or delete tasks.
6.  **CORS:** If you see CORS errors, configure Spring Boot to allow requests from `http://localhost:4200`.

---

## Module 4: Event-Driven Backend & RabbitMQ

### Goal
Introduce asynchronous messaging to decouple features.

### Brief Lesson: What is RabbitMQ?
RabbitMQ is a **Message Broker**. It acts as a middleman that receives messages from one part of your system (**Producers**) and delivers them to another (**Consumers**).
*   **Decoupling:** The producer doesn't need to know who the consumer is or if they are even online.
*   **Scale:** You can have many consumers processing messages from a single queue.

### Steps
1.  **Dependency:** Add `spring-boot-starter-amqp` to your backend.
2.  **Configuration:** Define a `DirectExchange` and a `Queue` in a `@Configuration` class.
3.  **The Producer:** Update your `TaskController`. When a **High-Priority** task is created, send a message (e.g., the task title) to the RabbitMQ exchange.
4.  **The Consumer:** Create a new component `@RabbitListener`. This component should listen to the queue and simply log: `"Notification: High Priority Task Created - [Task Title]"`.
5.  **Architecture Exercise 2:** Complete the prompt in `WORKBOOK.md`.

---

## Module 5: Real-time Integration

### Goal
Make the UI feel "alive" by pushing updates instantly.

### Steps
1.  **SSE in Backend:** Create an endpoint in Spring Boot that returns an `SseEmitter`.
2.  **Broadcasting:** When your RabbitMQ consumer receives a message, use the `SseEmitter` to broadcast that event to all connected clients.
3.  **Angular Integration:** Use the `EventSource` API in your Angular service to listen to the backend SSE stream.
4.  **UI Feedback:** Show a "toast" notification or a popup whenever a high-priority task is created by someone else (or yourself).
