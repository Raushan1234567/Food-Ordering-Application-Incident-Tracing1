# Request-ID Tracing Across Nginx, Application and Database Logs

## 1. Project Overview

This project helps a small engineering team investigate failed food orders by connecting logs from three different components:

1. Nginx (reverse proxy)
2. Backend Application
3. PostgreSQL Database

When an order fails, developers normally need to search multiple log files separately. This project solves that problem by using a common **Request ID** across all three components.

A developer can search using one Request ID and retrieve the related log records to understand what happened during that request.

## 2. Problem Statement

When a food-ordering application returns errors, developers need to inspect separate Nginx, application and database logs to identify the root cause.

This makes debugging slower and creates difficulties for small teams where multiple developers are responsible for operating the application.

Our solution connects these logs through a common Request ID so that any teammate can trace a failed synthetic food order.

## 3. Project Objectives

- Generate a unique Request ID for every incoming request.
- Forward the Request ID from Nginx to the backend.
- Include the Request ID in application logs.
- Associate database operations and database-side log records with the same Request ID.
- Search related logs using one Request ID.
- Maintain an incident history.
- Help developers identify the source of failed synthetic orders.

## 4. System Architecture

The expected request flow is:

```text
          User
            |
            v
          Nginx
            |
            | Request ID
            v
      Backend Application
            |
            | Request ID
            v
        PostgreSQL
            |
            v
     Related Log Records
            |
            v
      Log Search System
            |
            v
       Developer
```

All three components must record information that can be correlated using the same Request ID.

## 5. Technology Stack

The proposed technologies are:

| Component | Technology |
|---|---|
| Reverse Proxy | Nginx |
| Backend | Spring Boot / Node.js |
| Database | PostgreSQL |
| Logging | Structured JSON Logs |
| Frontend | React / Simple Web Interface |
| Containerization | Docker and Docker Compose |
| Version Control | Git and GitHub |

The final technology choices will be documented by the team.

## 6. Main Features

### Feature 1: Request ID Generation

Every incoming request will receive a unique Request ID.

Example:

```text
req-2026-001
```

The same ID must be maintained throughout the request lifecycle.

### Feature 2: Nginx Logging

Nginx will record the Request ID in its access logs and forward it to the backend application.

### Feature 3: Application Logging

The backend application will include the Request ID in its structured logs.

Example:

```json
{
  "request_id": "req-2026-001",
  "service": "food-order-service",
  "event": "order_created",
  "status": "success"
}
```

### Feature 4: PostgreSQL Log Correlation

Database operations will be associated with the same Request ID.

The team must demonstrate that database-side log records can be correlated with the corresponding application request, including when connection pooling is used.

### Feature 5: Log Search and Incident History

Developers will be able to search using a Request ID and view related records from Nginx, the application and PostgreSQL.

## 7. Project Directory Structure

The proposed directory structure is:

```text
request-id-tracing/
│
├── nginx/
│   └── nginx.conf
│
├── backend/
│   ├── src/
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   └── Dockerfile
│
├── database/
│   └── init.sql
│
├── logs/
│
├── docs/
│   └── PRD.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

The team may modify this structure based on its implementation.

## 8. Installation and Setup

### Prerequisites

Install the following tools:

- Git
- Docker Desktop or Docker Engine
- Docker Compose
- A code editor such as VS Code

### Step 1: Clone the Repository

```bash
git clone <repository-url>
```

Move into the project directory:

```bash
cd request-id-tracing
```

### Step 2: Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure the required application and database settings.

**Important:** Never commit `.env` files, passwords, tokens or other secrets to GitHub.

### Step 3: Start the Application

After the Docker Compose configuration is implemented, run:

```bash
docker compose up --build
```

Check running containers:

```bash
docker compose ps
```

### Step 4: View Container Logs

View all service logs:

```bash
docker compose logs
```

View individual service logs:

```bash
docker compose logs nginx
docker compose logs backend
docker compose logs db
```

The actual service names must match the team's Docker Compose configuration.

### Step 5: Stop the Application

```bash
docker compose down
```

## 9. Testing the Application

The team must demonstrate the following scenarios.

| Test | Expected Result |
|---|---|
| Successful synthetic order | Same Request ID appears in all three log sources |
| Invalid order request | Request ID is available in relevant logs |
| Simulated application failure | Application error can be traced |
| Simulated database failure | Database error can be correlated with the Request ID |
| Multiple simultaneous requests | Every request receives a unique Request ID |
| Search by Request ID | Related log records are displayed |
| Invalid Request ID | No matching records are displayed |

## 10. Example Demonstration

Consider a synthetic food order with the following Request ID:

```text
req-2026-001
```

The expected records might look like:

**Nginx Log**

```text
POST /api/orders
request_id=req-2026-001
status=200
```

**Application Log**

```text
request_id=req-2026-001
event=order_processing
status=success
```

**Database Log**

```text
request_id=req-2026-001
event=order_insert
status=success
```

If the order fails, the developer should be able to search for:

```text
req-2026-001
```

The system should display the related records and help identify the component responsible for the failure.

*These are illustrative log examples. The actual output will depend on the implementation.*

## 11. Team Responsibilities

| Team Member | Responsibility |
|---|---|
| Member 1 | Nginx configuration, Request ID forwarding and access logs |
| Member 2 | Backend implementation and application logging |
| Member 3 | PostgreSQL correlation, log storage and search |

All team members must understand the complete workflow and contribute to the project through GitHub pull requests.

## 12. GitHub Contribution Guidelines

All team members must follow these practices:

- Work on separate feature branches.
- Create meaningful pull requests.
- Review teammates' pull requests.
- Do not push directly to the `main` branch.
- Maintain proper documentation.
- Never commit passwords, tokens or API keys.
- Every student must raise at least one meaningful PR per week.

## 13. Sprint Deliverables

The team is expected to deliver:

1. Approved Product Requirements Document.
2. Working food-ordering demonstration application.
3. Nginx Request ID integration.
4. Backend Request ID propagation and structured logs.
5. PostgreSQL log correlation.
6. Search functionality for Request IDs.
7. Incident history.
8. Docker Compose configuration.
9. Setup and execution documentation.
10. Evidence of successful and failed request tracing.

## 14. Real-World Exposure

The team must fully complete at least ONE of the following:

**Option A – Real Users Over Time**
- 2–3 real users use the project continuously.
- Maintain traffic/analytics screenshots and written testimonials.

**Option B – Outside-Campus Feedback**
- Collect feedback from outside-campus mentors, companies or industry professionals.
- Maintain names, roles, dates and documented improvements.

**Option C – Hackathon or Technical Event**
- Present the project at a hackathon or similar technical event.
- Maintain participation proof and documented feedback.

The reviewer must be reachable for validation, and supporting evidence must be maintained.

## 15. Success Criteria

The project will be considered successful when:

- A synthetic food order generates a unique Request ID.
- The same Request ID is recorded across Nginx, the backend and PostgreSQL.
- Developers can search using that ID.
- Related log records can be retrieved.
- A deliberately failed order can be traced to its source.
- The project can be started using the documented setup instructions.

## 16. Future Improvements

Possible improvements beyond the current sprint include:

- Advanced log dashboards.
- Real-time incident alerts.
- Performance monitoring.
- Distributed tracing across additional services.
- Automated incident reports.

These improvements are not part of the current sprint commitment.

---

**Project principle:**

One request. One unique ID. Three connected log sources. One clear incident history.