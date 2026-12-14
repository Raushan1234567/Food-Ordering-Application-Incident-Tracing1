# PRD: Request-ID Tracing Across Nginx, Application and Database Logs

**Project:** Food-Ordering Application Incident Tracing  
**Team size:** 3 students  
**Category:** Incident Logs and History

## 1. Problem and Evidence

**Who has the problem?**

Small engineering teams operating a food-ordering application, particularly developers responsible for debugging application incidents.

**What is the problem?**

When a food order fails, developers need to search Nginx, application and PostgreSQL logs separately. Because the logs are not connected by a common identifier, identifying the cause takes additional time.

**Evidence to collect before PRD approval:**
- Interview at least one developer who has experienced this debugging problem.
- Record their name, role, date and an example of the difficulty they faced.
- Document an observation or demonstration showing how the same request is difficult to trace across separate logs.

*Evidence status: To be collected and attached by the team.*

## 2. Users You Can Reach

The team will identify and contact at least one real person from each user type.

| User type | Potential user to contact |
|---|---|
| Backend developer | A developer who works with APIs |
| DevOps engineer | A developer who manages Nginx, deployment or server logs |
| Database developer | A developer who works with PostgreSQL |

**Names and contact details:** To be confirmed by the team.

## 3. Goal and Success Measure

**Goal:** By [Sprint end date], enable a developer to trace a failed synthetic food order across Nginx, application and PostgreSQL logs using one Request ID.

**Success measure:**

- Test at least 10 synthetic requests, including successful and deliberately failed requests.
- Verify that the same Request ID is present in all three log sources for each traceable request.
- Retrieve the related records using the Request ID.
- Identify the source of each deliberately simulated failure.

**Target:** 100% of the 10 test requests must have correctly correlated log records across all three components.

## 4. Features (with Pass/Fail Tests)

| Feature | Pass condition | Fail condition |
|---|---|---|
| 1. Request ID generation and propagation | Each incoming request receives a unique ID, which is forwarded from Nginx to the backend. | ID is missing, duplicated or changes unexpectedly. |
| 2. Nginx and application logging | Both Nginx and backend logs contain the same Request ID. | The ID is missing or does not match. |
| 3. PostgreSQL log correlation | Database-side log records can be associated with the same Request ID. | The database-side evidence cannot be linked to the request. |
| 4. Log search and incident history | A developer searches one Request ID and retrieves its related records from all three sources. | Search misses records or displays unrelated requests. |

## 5. Sprint 1 Scope and Non-Goals

**What will be delivered in this sprint:**

- A working sample food-ordering application or an existing application adapted for the demonstration.
- Nginx configured as a reverse proxy.
- Request ID generation and propagation.
- Structured logging in the backend.
- PostgreSQL database log correlation.
- A simple interface or API to search logs using a Request ID.
- At least one successful and one deliberately failed synthetic order.
- Docker Compose setup and README documentation.

**What will NOT be built in this sprint:**

- Real payment gateway integration.
- Real customer data or real food-order transactions.
- Kubernetes deployment.
- Production-scale distributed tracing.
- Paid monitoring platforms or advanced alerting systems.
- A complete commercial observability platform.

## 6. Route to Real Users

**Who will use the project?**

- Backend developers.
- DevOps engineers.
- Database developers.

**How will the team reach them?**

- Contact developers through professional or academic networks.
- Approach mentors or developers outside the immediate project team.
- Demonstrate the tracing workflow using synthetic food orders.
- Ask users to search for a failed request and evaluate whether the logs help identify its cause.

**When will feedback be collected?**

- During initial problem validation: Week 1.
- After the first working tracing implementation: Weeks 3–4.
- After improvements and final demonstration: Week 5.

**Feedback evidence:** Maintain user names, roles, dates, feedback and improvements made.

**Real-world exposure requirement:** The team must fully complete at least ONE approved option:

1. 2–3 real users using the project continuously, supported by traffic/analytics screenshots and written testimonials.
2. Documented feedback from outside-campus mentors, companies or industry professionals, including names, roles, dates and improvements made.
3. Presentation at a hackathon or similar technical event, supported by participation proof and documented feedback.

The reviewer must be reachable for independent validation, and all supporting evidence must be maintained.

---

**Final success definition:** Any team member should be able to enter one Request ID and trace a synthetic food order across Nginx, the application and PostgreSQL logs, identify where it failed, and view its incident history.