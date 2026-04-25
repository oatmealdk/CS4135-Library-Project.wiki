Quick reference for HTTP API endpoints. In production-style use, clients call the **API Gateway** on port **8080**, so the paths below would be the same whether you hit the gateway or a service's direct port.

| Service | Direct port | Via gateway |
|--------|---------------------|-------------|
| API Gateway | 8080 | `http://localhost:8080` |
| user-service | 8081 | same paths, prefix unchanged |
| borrowing-service | 8082 | same |
| book-service | 8083 | same |
| notification-service | 8084 | same |
| search-service | 8085 | same |
| Eureka | 8761 | (not routed through gateway) |
| Config Server | 8888 | (not routed through gateway) |

**Gateway routes** (from `api-gateway` `application.yml`): `/api/auth/**`, `/api/users/**`, `/api/borrows/**`, `/api/fines/**`, `/api/books/**`, `/api/categories/**`, `/api/search/**`, `/api/notifications/**`.

---

## Interactive API Docs (OpenAPI / Swagger)

OpenAPI documentation is now enabled for each business service using SpringDoc.

- User service: `http://localhost:8081/swagger-ui.html` (`/v3/api-docs`)
- Borrowing service: `http://localhost:8082/swagger-ui.html` (`/v3/api-docs`)
- Book service: `http://localhost:8083/swagger-ui.html` (`/v3/api-docs`)
- Notification service: `http://localhost:8084/swagger-ui.html` (`/v3/api-docs`)
- Search service: `http://localhost:8085/swagger-ui.html` (`/v3/api-docs`)

These pages provide live request/response schemas and let reviewers execute endpoints directly from the browser.  
When running through the API Gateway, use the same endpoint paths under `http://localhost:8080`.

---

## Endpoint table for all important endpoints

| Method | Path | Service | Description |
|--------|------|---------|-------------|
| GET | `/api/auth/me` | user-service | Current user from `Authorization` header |
| GET | `/api/auth/validate` | user-service | Validates token, returns success message |
| POST | `/api/auth/login` | user-service | Login, returns token + user |
| POST | `/api/auth/logout` | user-service | Logout (revokes token), authorisation required |
| POST | `/api/auth/register` | user-service | Register user, **201 Created** |
| GET | `/api/books` | book-service | Paginated catalogue search/filter (query params below) |
| POST | `/api/books` | book-service | Add book |
| GET | `/api/books/{bookId}` | book-service | Get book by id |
| GET | `/api/books/{bookId}/availability` | book-service | Availability summary (e.g. for borrowing) |
| PUT | `/api/books/{bookId}` | book-service | Update book |
| DELETE | `/api/books/{bookId}` | book-service | Remove from catalogue (**204** if success) |
| PUT | `/api/books/{bookId}/decrement-copies` | book-service | Decrement available copies |
| PUT | `/api/books/{bookId}/increment-copies` | book-service | Increment available copies |
| POST | `/api/borrows` | borrowing-service | Create borrow, **201 Created** |
| GET | `/api/borrows/{recordId}` | borrowing-service | Single borrow record |
| PUT | `/api/borrows/{recordId}/return` | borrowing-service | Return book |
| PUT | `/api/borrows/{recordId}/renew` | borrowing-service | Renew loan |
| GET | `/api/borrows/user/{userId}` | borrowing-service | All borrows for user |
| GET | `/api/borrows/book/{bookId}/active` | borrowing-service | Active borrows for a book |
| GET | `/api/borrows/admin/overdue` | borrowing-service | Admin list of current overdue borrows |
| POST | `/api/borrows/maintenance/run-overdue-check` | borrowing-service | Manual overdue pass (same as scheduler) |
| PUT | `/api/borrows/maintenance/{recordId}/due-date` | borrowing-service | Set due date of borrow for testing |
| GET | `/api/categories` | book-service | List categories |
| POST | `/api/categories` | book-service | Create category |
| DELETE | `/api/categories/{categoryId}` | book-service | Delete category (**204**) |
| GET | `/api/fines` | borrowing-service | Admin, list all fines |
| PUT | `/api/fines/{fineId}/pay` | borrowing-service | Mark fine paid |
| GET | `/api/notifications/recent` | notification-service | Recent notifications |
| GET | `/api/notifications/users/{userId}/recent` | notification-service | Recent notifications for user |
| GET | `/api/search` | search-service | Search/browse via book-service (query params below) |
| GET | `/api/search/suggestions` | search-service | Autocomplete suggestions; **`q` required** |
| GET | `/api/users/{userId}/exists` | user-service | Whether user id exists (internal) |
| GET | `/api/users/{userId}/desk-profile` | user-service | Desk-facing name/email for patron (internal) |
| PUT | `/api/users/me` | user-service | Update current user (name/password), authorisation required |
| DELETE | `/api/users/me` | user-service | Delete current account, authorisation required |

---

## Query parameters (GET)

### `GET /api/books`

| Parameter | Required | Default | Notes |
|-----------|----------|---------|--------|
| `title` | no | — | Filter |
| `author` | no | — | Filter |
| `categoryId` | no | — | Filter |
| `status` | no | — | `BookStatus` enum |
| `publishYearFrom` | no | — | Filter |
| `publishYearTo` | no | — | Filter |
| `page` | no | `0` | Page index |
| `size` | no | `20` | Page size |

### `GET /api/search`

| Parameter | Required | Default | Notes |
|-----------|----------|---------|--------|
| `title`, `author`, `categoryId`, `status`, `publishYearFrom`, `publishYearTo` | no | — | Filters |
| `keyword` | no | — | Extra keyword search |
| `page` | no | `0` | |
| `size` | no | `20` | |

### `GET /api/search/suggestions`

| Parameter | Required | Notes |
|-----------|----------|--------|
| `q` | **yes** | Prefix/text for suggestions |

---

## Request bodies

| Endpoint | Body |
|----------|------|
| `POST /api/auth/register` | `RegisterRequest` |
| `POST /api/auth/login` | `LoginRequest` |
| `POST /api/books` | `BookDTO` |
| `PUT /api/books/{bookId}` | `BookDTO` |
| `POST /api/borrows` | `BorrowRequest` (`userId`, `bookId`) |
| `POST /api/categories` | `CategoryDTO` |
| `PUT /api/borrows/maintenance/{recordId}/due-date` | `SetDueDateRequest` (`dueDate`) |
| `PUT /api/users/me` | `UpdateUserDetailsRequest` (optional name/password) |

---

## Error behaviour (borrowing-service)

Controllers map:

- `IllegalArgumentException` → **404** with message body  
- `IllegalStateException` → **422** with message body  

---

## Spring Boot Actuator (all runnable services)

Each service exposes **health** and **info** (and gateway the same). Default base path: **`/actuator`**.

| Path | Purpose |
|------|---------|
| `GET /actuator/health` | Liveness/readiness |
| `GET /actuator/info` | Build/info metadata |

**Additional exposure** (where configured):

| Service | Extra actuator endpoints |
|---------|---------------------------|
| book-service | `circuitbreakers`, `metrics` |
| borrowing-service | `circuitbreakers`, `metrics` |

---

## Config Server (port 8888)

Not routed through the API Gateway. Uses native classpath config (`classpath:/config/`).

Standard **Spring Cloud Config** HTTP API:

- `GET /{application}/{profile}`  
- `GET /{application}/{profile}/{label}`  
- Property/yaml resolution per [Spring Cloud Config Server documentation](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_environment_repository).

---

## Eureka (port 8761)

Service registry UI and Eureka REST API (framework). Not part of the application domain API; use for **ops** and **service discovery**.

---

*Obtained from controller mappings in `book-service`, `borrowing-service`, `user-service`, `search-service`, `notification-service`, and routes in `api-gateway`. Infrastructure endpoints summarized from `application.properties` / `application.yml`.*