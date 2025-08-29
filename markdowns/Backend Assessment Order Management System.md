# Backend Assessment Order Management System

**Goal:** Develop a RESTful API for an Order Management System that allows customers to manage their product orders. The solution should demonstrate best practices in backend development, including clean architecture, database interaction, API design, and comprehensive testing and documentation.

**Research Emphasis:** Candidates are strongly encouraged to conduct thorough research during this assessment. This includes:
- Investigating modern best practices in API design
- Researching industry-standard architectural patterns
- Exploring efficient database design approaches
- Studying security best practices
- Looking into performance optimization techniques

Your ability to research, learn, and apply new concepts is a crucial part of this assessment. Document your research findings and explain your technical decisions in your implementation.

---

### 1. User Story

**Title:** As a Customer, I want to manage my product orders efficiently via a reliable API.

**Description:**
"As a registered customer, I need a robust and secure API to interact with my product orders. This includes functionality to create new orders with specified products and quantities, retrieve details of specific or all my existing orders, modify an order's contents or status (if allowed), and cancel orders. The API should ensure data integrity, provide timely responses, clearly communicate success or failure through standard HTTP practices, and be easy to integrate with client applications."

**Acceptance Criteria:**

*   **API Endpoints & HTTP Methods:**
    *   `POST /api/orders`: Create a new order.
    *   `GET /api/orders`: Retrieve a list of all orders for the authenticated customer.
    *   `GET /api/orders/{orderId}`: Retrieve details of a specific order.
    *   `PATCH /api/orders/{orderId}`: Update an existing order (e.g., status, items - limited to 'Pending' orders).
    *   `DELETE /api/orders/{orderId}`: Cancel an order (limited to 'Pending' orders).
*   **Request & Response Data:**
    *   Order creation request should include `productIds` and `quantities`.
    *   Order details should include `orderId`, `customerId`, `orderDate`, `status`, `totalAmount`, and a list of `orderItems` (each with `productId`, `productName`, `quantity`, `unitPrice`).
*   **Correct Usage of Headers & Response Codes:**
    *   `200 OK` for successful GET and PATCH operations.
    *   `201 Created` for successful POST operations, with `Location` header pointing to the new resource.
    *   `204 No Content` for successful DELETE operations.
    *   `400 Bad Request` for invalid input (e.g., missing required fields, invalid format, insufficient stock).
    *   `401 Unauthorized` for requests without valid authentication.
    *   `403 Forbidden` if the authenticated user attempts to access or modify another customer's order.
    *   `404 Not Found` if a requested order ID does not exist.
    *   `409 Conflict` if an operation cannot be completed due to the current state (e.g., trying to cancel a shipped order).
    *   `500 Internal Server Error` for unexpected server issues.
    *   Use appropriate `Content-Type` headers (e.g., `application/json`).
*   **Authentication/Authorization:** (Core Requirement - Simplified) Only the owner of an order can view/modify/cancel it. Assume a simple mechanism for identifying the customer (e.g., an `X-Customer-ID` header provided by the client, or a placeholder token).
*   **Data Consistency:** Ensure product stock is checked and updated (or rolled back) during order creation.
*   **Error Handling:** All error responses should contain a consistent JSON structure with an `error` message and potentially a `code` or `details`.

---

### 2. Core Coding Guidelines & Techniques to Demonstrate

Beyond DRY, DIE, KISS, candidates *must* demonstrate proficiency in the following:

#### 2.1. DRY: Don't Repeat Yourself
*   **Definition:** Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.
*   **Application:** Reusable validation logic, common error handlers, centralized configuration, shared utility functions (e.g., for database queries, date formatting).

#### 2.2. DIE: Duplication Is Evil
*   **Definition:** A stronger restatement of DRY, emphasizing the negative consequences of duplication across code, documentation, schema, and processes.
*   **Application:** Single source of truth for API routes, database schema definitions, and business logic. No duplicate configuration across environments.

#### 2.3. KISS: Keep It Simple, Stupid
*   **Definition:** The best systems are those that are easy to understand and maintain. Avoid unnecessary complexity.
*   **Application:** Modular code, functions/methods with single responsibilities, clear variable names, easy-to-understand control flow, pragmatic choice of libraries/frameworks.

#### 2.4. Controllers & REST APIs
*   **Requirement:** Implement the API endpoints using a clear controller-service/repository pattern (or similar).
*   **Expectations:**
    *   Controllers should primarily handle HTTP request parsing, input validation (or delegate it), calling appropriate service/business logic, and formatting HTTP responses (status codes, headers, body).
    *   Controllers should be thin and avoid complex business logic.
    *   Adherence to REST principles (resource-oriented URLs, use of HTTP methods for actions).

#### 2.5. Correct Usage of Headers & Response Codes
*   **Requirement:** Strictly adhere to HTTP status codes and headers as defined in the Acceptance Criteria.
*   **Expectations:**
    *   `Location` header for `201 Created` responses.
    *   `Content-Type: application/json` for most responses.
    *   Clear and consistent error response bodies for all 4xx and 5xx codes.

#### 2.6. SQL (or chosen ORM/ODM)
*   **Requirement:** Persistence layer must use a relational database (e.g., PostgreSQL, MySQL, SQLite). Candidates can make use of [Eloquent Models](https://laravel.com/docs/12.x/eloquent) or write raw SQL using the [Query Builder](https://laravel.com/docs/12.x/queries#main-content).
*   **Expectations:**
    *   **Database Schema:** A well-designed, normalized relational schema for `orders`, `order_items`, `products`, and `customers`. Schema definition (e.g., SQL migration scripts, ORM model definitions).
    *   **Data Migrations:** If using an ORM, demonstrate how schema changes are managed (e.g., migration files).
    *   **Transactions:** Proper use of database transactions for operations that involve multiple database writes (e.g., creating an order should deduct product stock and create order items within a single transaction to ensure atomicity).

#### 2.7. Models
*   **Requirement:** Define clear data models for your entities (e.g., Order, OrderItem, Product, Customer).
*   **Expectations:**
    *   Models should represent the structure of your data entities, possibly including validations or basic methods.
    *   Separation of concerns: Models define the data shape, services contain business logic, repositories handle data access.

#### 2.8. Repositories (or Data Access Layer)
*   **Requirement:** Implement a dedicated layer for all database interactions, abstracting away the specifics of the ORM or SQL queries from the business logic.
*   **Expectations:**
    *   A `Repository` class/module for each major entity (e.g., `OrderRepository`, `ProductRepository`).
    *   Repository methods should perform CRUD operations and complex queries related to that entity.
    *   Repositories should return domain objects/models, not raw database results, effectively acting as an interface to the persistence layer.

#### 2.9. Documentation and Research
*   **Requirement:** Provide clear documentation for setting up, running, and using the API, along with research documentation.
*   **Expectations:**
    *   A `README.md` file at the root of the project with:
        *   Project title and description
        *   Setup instructions (how to run the application)
        *   API usage instructions (base URL, authentication method)
        *   Clear explanation of the project structure and design choices
        *   Instructions on how to run tests
    *   A `RESEARCH.md` file documenting:
        *   Research methodology and approaches considered
        *   Sources consulted and references
        *   Justification for technical decisions
        *   Alternatives evaluated
        *   Best practices discovered and implemented
        *   Performance considerations researched
        *   Security measures investigated

#### 2.10. API Specifications (Postman or OpenAPI)
*   **Requirement:** Provide a detailed specification of the API endpoints.
*   **Expectations:**
    *   **OpenAPI Specification:** [Scribe](https://scribe.knuckles.wtf/laravel) helps you generate API documentation for humans from your [Laravel](https://laravel.com/docs/12.x) codebase.

#### 2.11. Tests
*   **Requirement:** Implement automated tests for key components of the application.
*   **Expectations:**
    *   **Unit Tests:** For individual functions or classes.
    *   **Integration Tests:** For testing the interaction between components.
    *   Tests should be runnable via a simple command.

#### 2.12. Elegant JSON Responses
*   **Requirement:** All API responses (success and error) must be well-formed JSON.
*   **Expectations:**
    *   Consistent and well-structured JSON response bodies.
    *   Use of appropriate data types (e.g., numbers for quantities, dates as ISO 8601 strings).
    *   Meaningful and readable field names (e.g., [`camelCase`](https://nl.wikipedia.org/wiki/CamelCase) for JSON keys).
    *   For collection endpoints (e.g., `GET /api/orders`), the response should include a root JSON object that contains an `data` field that holds the actual list of items.

---

### 3. Optional Techniques (Extra Points)

Candidates who demonstrate proficiency in the following areas will receive extra credit:

#### 3.1. Docker
*   **Demonstration:**
    *   Containerize the entire backend application, including any necessary database, using [`Laravel Sail`](https://laravel.com/docs/12.x/sail) or [`Dockerfile`](https://www.docker.com/) and `docker-compose.yaml`.
    *   The setup should enable easy environment spin-up with a single `docker-compose up` command.
    *   Docker setup is lightweight and efficient (e.g., multi-stage builds).

#### 3.2. Robust Authentication & Authorization
*   **Demonstration:**
    *   Implement a more robust authentication mechanism beyond the simple `X-Customer-ID` header (e.g., JWT-based authentication or by using [Laravel Sactum](https://laravel.com/docs/12.x/sanctum)).
    *   Properly secure endpoints, generate and validate tokens.
    *   Rigorously enforce authorization rules (e.g., only logged-in users can create orders, users can only access *their* orders).

#### 3.3. Professional Git Usage
*   **Demonstration:**
    *   A clean, well-structured Git history demonstrating iterative development.
    *   Meaningful commit messages following a [conventional style](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716) (e.g., "feat: add order creation endpoint", "fix: resolve stock deduction bug").
    *   Sensible use of branches (e.g., feature branches, a main/master branch).
    *   Absence of large, uncommented commits or commits with sensitive information.

#### 3.4. Pagination
*   **Demonstration:**
    *   Implement pagination for listing endpoints (`GET /api/orders`).
    *   Allow clients to specify `limit` (page size) and `offset` (or `pageNumber`) via query parameters.
    *   Include relevant pagination metadata in the JSON response for listing endpoints (e.g., `totalCount`, `limit`, `offset`/`page`, `hasNextPage`/`isLastPage`).
    *   Ensure database queries correctly handle limits and offsets for efficient retrieval.