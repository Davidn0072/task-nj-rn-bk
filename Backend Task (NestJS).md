# Backend Task (NestJS)

## Important

**Do NOT proceed to next phase unless explicitly instructed.**
Each checkbox represents a task that must be completed before moving forward.
Do not Make Commit to Git hub By yourself
---

## Project Requirements

Build a REST API using **NestJS** and **TypeScript**.
The Database Shuld be PostgreSQL 

### Authentication

* [x] Implement user registration (Register).
* [x] Implement user login (Login).
* [x] Implement JWT-based authentication.
* [x] Protect authenticated routes using JWT guards.
* [x] Validate incoming request payloads.

#### User Entity

Each user must include the following fields:

* [x] ID
* [x] Name
* [x] Email
* [x] Password
* [x] Created At

### Task Management

Implement full CRUD functionality for tasks.

#### Task Entity

Each task must include the following fields:

* [ ] ID
* [ ] User ID
* [ ] Title
* [ ] Description
* [ ] Status (`Todo`, `In Progress`, `Done`)
* [ ] Due Date
* [ ] Created At

#### CRUD Operations

* [ ] Create Task
* [ ] Get All Tasks
* [ ] Get Single Task
* [ ] Update Task
* [ ] Delete Task

### Authorization

* [ ] Users can view only their own tasks.
* [ ] Users can edit only their own tasks.
* [ ] Users can delete only their own tasks.
* [ ] Ensure proper ownership validation on all task operations.

### General Requirements

* [x] Use TypeScript.
* [x] Maintain clean and readable code.
* [x] Implement basic error handling.
* [x] Follow NestJS best practices.
* [x] Organize code into modules, controllers, services, and DTOs.

### Suggested Deliverables

* [x] Authentication module
* [x] User module
* [ ] Task module
* [x] Database integration
* [ ] API documentation (optional)
* [x] Environment configuration
* [x] README with setup instructions
