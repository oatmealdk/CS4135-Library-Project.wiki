## Service Discovery (Eureka)

Dynamic service discovery is implemented with a dedicated `eureka-server` microservice running on port 8761. Runtime services are configured as Eureka clients via `spring-cloud-starter-netflix-eureka-client` and point to `eureka.client.service-url.defaultZone` in their `application.properties` files.

Discovery is actively used in inter-service calls. Three services define `@LoadBalanced` `RestTemplate` beans (borrowing-service, search-service, book-service), and all cross-context REST calls use service names rather than fixed host:port addresses:

- `search-service` calls `http://book-service/…`
- `borrowing-service` calls `http://book-service/api/books/…` and `http://user-service/api/users/…`

Service instances are resolved through the Eureka registry at runtime, so if a service restarts on a different port or has multiple instances, calls are routed automatically without configuration changes. Dynamic behaviour can be verified through the Eureka dashboard at `http://localhost:8761`.

## Centralised Configuration

### How clients consume the configuration server

The configuration server lives in `backend/config-server`. Each microservice imports its values using:

```properties
spring.config.import=${SPRING_CONFIG_IMPORT:optional:configserver:http://localhost:8888}
```

This allows an override at the `SPRING_CONFIG_IMPORT` environment variable and is treated as optional so that services can still start if the config server is unreachable.

The purpose of the config server is so that settings relevant to a specific service do not get hardcoded across the many classes that live in that service's folder and file structure. The settings for each service live in a `<service-name>.properties` file within `backend/config-server/src/main/resources/config`.

### Environment separation & strategy

Defaults for shared properties across the microservices are stored in the properties files in the config-server directory. Some of these values are injected with environment variables from a `.env` file (e.g. JWT secret, RabbitMQ credentials, database URLs). If required, overrides such as endpoint changes can be made using environment variables, enforcing a form of environment separation between the config-server, the application's microservices, and the environment variables.

### Versioning & change control

The configuration server is intrinsically versioned through living in the Git repository. The centralised configuration files were all committed to the `backend/config-server/src/main/resources/config` directory, so traceability throughout the configuration's changes are present via the commit history. Changes to the config can also be monitored and controlled through GitHub pull requests. It also enables rolling back to previous config versions if the configurations were to break at any point.

## Resilience Patterns

### Circuit breakers, timeouts, fallbacks & retries

Since the E-Library system centres around the borrowing of books, resilience is primarily implemented in the borrowing microservice using Resilience4j. It is applied to critical cross-service calls in the client classes created to enforce anti-corruption:

| Client Method | Circuit Breaker Name | Retry | Fallback Behaviour |
|---|---|---|---|
| `UserServiceClient.validateUser` | `userService` | Yes | Fail-closed: returns `{exists: false, isActive: false}` so borrowing is denied safely |
| `UserServiceClient.getDeskProfile` | `userServiceDesk` | Yes | Separate breaker/retry to isolate desk-profile reads from borrow validation traffic |
| `BookServiceClient.checkAvailability`, `decrementCopies`, `incrementCopies` | `bookService` | Yes | Protected with breaker + retry with fallback behaviour |
| `BookServiceClient.getBookSummary` | `bookServiceSummary` | Yes | Separate breaker/retry to isolate admin reads from borrow write operations |

Circuit breaker settings are stored in the centralised configuration server properties files. Retry and timeout settings are also stored in the same way.

### Circuit breaker demo walkthrough

The following steps demonstrate reproducible, observable circuit breaker functionality for the borrowing microservice. Screenshots with proof are located in the PDF submitted for Assignment 3:

1. `user-service` and `borrowing-service` are both registered as UP in Eureka before the fault occurs.
2. After stopping `user-service`, Eureka no longer displays its availability while `borrowing-service` remains marked as UP.
3. A borrow request is rejected as shown in the UI when `user-service` is down, but the application remains responsive.
4. `borrowing-service` logs show the fallback warning for the failed `user-service` call (`No route to host`), confirming the circuit breaker is active.
5. After restarting `user-service`, normal borrow flow succeeds again, confirming resilience and recovery.