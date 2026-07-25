BMAD Party Mode: Build an Order Manager microservices system. 
Please generate outputs step by step:

Step 1 – Architecture Design:
- Create target architecture diagram with microservices (Order, Inventory, Payment, Shipping, Notification, Catalog).
- Show event bus and saga coordinator flow.

Step 2 – Backlog & Epics:
- Write backlog epics and user stories with acceptance criteria.
- Provide agile sprint plan.

Step 3 – System Design:
- Generate C4 container diagram.
- Provide API contract specification for each microservice.
- Suggest database schemas (Postgres for orders, MongoDB for inventory).

Step 4 – Code Scaffolding:
- Scaffold Node.js/Express microservices with Sequelize ORM models.
- Include migrations, REST endpoints, and unit test stubs.
- Provide React frontend skeleton for order dashboard.

Step 5 – UX & Testing:
- UX Agent: Wireframes and user flow notes for checkout process.
- Test Agent: Unit tests and integration scenarios for order creation → payment → notification.

Save all outputs into the _bmad-output folder.


=======================
Output:
Step 1: target architecture diagram with microservices, event bus, and saga flow
Step 2: backlog epics, user stories, acceptance criteria, and sprint plan


Prompt:

BMAD Party Mode: Build a complete Order Management microservices system end-to-end. 
Generate all outputs in one run and save them into the _bmad-output folder.

Include:

1. User & Auth:
   - Login and registration microservice with JWT/OAuth2 authentication.
   - User schema with roles (customer, admin).
   - REST endpoints for signup, login, profile management.
   - Password hashing, token refresh, and role-based access control.

2. Product & Catalog:
   - Product microservice with catalog, pricing, stock management.
   - API endpoints for CRUD operations on products.
   - Database schema with productId, name, description, price, stock.
   - Seed sample products with prices for demo.

3. Orders & Payments:
   - Order microservice referencing productId and customerId.
   - Payment microservice with authorization, refunds, invoices.
   - Saga/event bus flow for order → inventory → payment → shipping → notification.
   - Invoice generation stub (PDF/HTML template).
   - Compensation flows for failed payments or inventory issues.

4. Shipping & Notifications:
   - Shipping microservice with tracking and status updates.
   - Notification microservice (email/SMS stubs).
   - Event-driven integration with order lifecycle.
   - Configurable notification templates.

5. System Design:
   - Target architecture diagram with all microservices.
   - C4 container diagram.
   - API contract specification for each service.
   - Database schema suggestions (Postgres for orders, MongoDB for inventory).
   - Event bus integration (Kafka/RabbitMQ) with instructions for connecting services to queues.

6. Code Scaffolding:
   - Node.js/Express microservices with Sequelize ORM models and migrations.
   - REST endpoints for users, products, orders, payments, shipping, notifications.
   - React frontend skeleton for login, product catalog, checkout, order tracking.
   - Unit test stubs with Jest/Mocha.
   - Dockerfiles for each service.
   - Installation instructions: npm install, pip install, database setup, Kafka/RabbitMQ setup.

7. UX & Testing:
   - UX wireframes and user flow notes for login, product browsing, checkout, order tracking.
   - Test strategy with unit tests and integration scenarios (login → product → order → payment → invoice → shipping → notification).
   - Integration test stubs with Postman collections.

8. Cross-Cutting Concerns:
   - Security: JWT middleware, HTTPS/TLS stubs.
   - Monitoring: Prometheus + Grafana dashboards.
   - Logging: Winston/ELK stack integration.
   - CI/CD: GitHub Actions pipeline for build, test, deploy.
   - Kubernetes deployment manifests with Helm charts.

Deliverables:
- All Markdown docs, diagrams, schemas, code stubs, wireframes, test cases, and CI/CD configs saved into _bmad-output.
- Ensure product catalog includes sample products with prices, and orders reference product IDs.
- Include invoice generation stub for demo purposes.
- Provide Docker + Kubernetes manifests for deployment demo.
- Provide installation and dependency setup instructions for Node.js, React, Postgres, Kafka/RabbitMQ, Docker, and Kubernetes.

Step 3: C4 container diagram, API contract summary, and database schema suggestions
Step 4: Node.js/Express scaffolding, Sequelize model/migration examples, test stubs, and React frontend skeleton
Step 5: checkout UX notes and testing scenarios

<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/ce74bfd1-d461-4a3e-b849-bca002e8c4a3" />

