# Peer Review Remediation Summary
This page documents how the team addressed each recommendation from the peer-review feedback. It includes which items were implemented in code and then which items were documented as known limitations for this coursework scope (we considered the feedback itself when making this choice, as some recommendations called our current implementations appropriate for a university protoyype, but to explicitly highlight scope for future improvement).

## Potential Data Inconsistency Risk (No Transactional Outbox Pattern)

### Recommendation
The borrowing flow can become inconsistent if a database transaction succeeds but event publication fails (or vice versa), and suggested a Transactional Outbox pattern for production-grade reliability.

### What we changed
- **Documented as a known limitation** in `README.md` under **Known Limitations and Rationale**.
- Clarified that this is an acknowledged prototype trade-off and that production systems should adopt an outbox + relay approach.

### Status
- **Addressed through documentation and architectural transparency**.
- **Not implemented in code** (outbox pattern intentionally out of scope for this iteration).

---

## Search Service is Architecturally Thin

### Recommendation

The search-service currently provides limited additional behavior over book-service and should either be justified or merged.

### What we changed

- **Documented the rationale** in `README.md` under **Known Limitations and Rationale**.
- Explicitly noted that search-service is intentionally lightweight now, while preserving a clean path for future dedicated indexing/search infrastructure (e.g., Elasticsearch).

### Status
- **Addressed through documentation and intentional architecture rationale**.
- No structural merge performed in this iteration.

---

## No API Documentation

### Recommendation

Add discoverable API documentation (Swagger/OpenAPI) across services.

### What we changed

- Added SpringDoc OpenAPI dependency to all business services:
  - `backend/user-service/pom.xml`
  - `backend/borrowing-service/pom.xml`
  - `backend/book-service/pom.xml`
  - `backend/notification-service/pom.xml`
  - `backend/search-service/pom.xml`
- Updated user-service security to allow docs endpoints:
  - `backend/user-service/src/main/java/com/elibrary/user_service/config/SecurityConfig.java`
  - Allowed: `/v3/api-docs/**`, `/swagger-ui/**`, `/swagger-ui.html`
- Added Swagger URL references in `README.md`.

### Status

- **Implemented in code** and documented.

---

## Configuration Security

### Recommendation

Provide clearer secure configuration guidance (including JWT secret requirements) and practical env setup.

### What we changed

- Added `.env.example` with required variables for local/docker setup:
  - DB URLs
  - DB credentials
  - RabbitMQ credentials
  - JWT secret placeholder + generation guidance (including HS256 length requirement)
- Updated `.gitignore` to allow committing `.env.example`.
- Updated `README.md` run instructions to reference `.env.example`.
- Added a security note in `README.md` (prototype env-based config vs production secrets manager).

### Status

- **Addressed in docs and partly implemented in config** (appropriate for coursework scope).

---

## 6.2.6 Frontend Test Coverage

### Recommendation

Add meaningful frontend test coverage for core user-facing flows (especially borrow flow).

### What we changed

- Added frontend test bootstrap:
  - `frontend/src/setupTests.js`
- Added borrow-flow integration test suite:
  - `frontend/src/__tests__/BorrowFlow.test.js`
- Coverage in the new tests:
  - Successful borrow path
  - Borrow failure path
  - Unavailable book path (no copies left)
- Updated `.gitignore` rules so frontend tests can be tracked.

### Status

- **Implemented in code**.

---

## Files Added/Updated (High-Level)
- Added: `.env.example`
- Added: `frontend/src/setupTests.js`
- Added: `frontend/src/__tests__/BorrowFlow.test.js`
- Updated: `.gitignore`
- Updated: `README.md`
- Updated: `backend/*/pom.xml` for business services (OpenAPI dependency)
- Updated: `backend/user-service/.../SecurityConfig.java` (Swagger/OpenAPI endpoint access)

---

## Note for evaluators

- The team intentionally separated:
  - **Implemented improvements** (OpenAPI, frontend tests, env template/security guidance),
  - from **documented architectural limitations** (transactional outbox and thin search-service rationale) that are acknowledged and justified within prototype constraints, in accordance with what was recommended for each individual piece of feedback within the reviewing group's document.
