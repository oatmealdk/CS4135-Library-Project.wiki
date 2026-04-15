# DDD Model Versioning

## Overview

All UML tactical models for the E-Library system are stored in the `docs/diagrams/` directory of the repository. Changes to the models are tracked through Git commit history, enabling full traceability and the ability to roll back to any previous version if we were required to. Below is the context map which demonstrates the communication between all contexts included in our model.

![Context Map](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/Context%20Map.png)

## Version History

| Bounded Context | Version | Changes | Diagram File |
|---|---|---|---|---|
| Borrowing Context | v1 | Initial tactical design: BorrowRecord aggregate root, Fine, RenewalRecord entities, BorrowStatus value object, FineCalculationService, BorrowRecordRepository, 5 domain events, invariants INV-B1 through INV-B8 | ![Borrowing Context](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/Borrowing%20Context%20UML.png) |
| Borrowing Context | v2 | Added INV-B9 (max 5 concurrent borrows per user). Modified INV-B2 to include 1-day grace period for fines (Delta 3, Delta 6) | ![Borrowing Context V2](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/Borrowing%20Context%20UML%20V2.png) |
| User & Authentication Context | v1 | Initial tactical design: User aggregate root, AuthToken entity, UserRole value object, AuthenticationService, UserRepository, AuthTokenRepository, 3 domain events, invariants INV-U1 through INV-U6 | ![User & Authentication Context](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/User%20%26%20Authentication%20Context%20UML.png) |
| User & Authentication Context | v2 | Added `deactivateUser(userId : Long) : void` to AuthenticationService. Added explicit token revocation cascade policy: on deactivation, `revokeAllByUserId()` is called within the same transaction (Delta 5) | ![User & Authentication Context v2](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/UserAuth%20Context%20diagram%20v2.png) |
| Book Catalogue Context | v1 | Initial tactical design: Book aggregate root, Category aggregate root, BookCategory value object, BookStatus value object, CatalogueManagementService, BookRepository, CategoryRepository, 4 domain events, invariants INV-C1 through INV-C6 | ![Book Catalogue Context](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/Book_catalogue_bounded_contextUML.png) |
| Book Catalogue Context | v2 | Added `version : Long` field to Book entity for optimistic locking (Delta 1). Updated BookRemoved domain event description to clarify soft-delete semantics (Delta 4) | ![Book Catalogue Context V2](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/Book%20Catalogue%20Context%20diagram%20v2.png) |
| Notification & Search Context | v1 | Initial tactical design: NotificationSchedule aggregate root, Notification entity, NotificationType and NotificationStatus value objects, SearchFilter and SearchResult value objects, NotificationDispatchService, SearchService, NotificationScheduleRepository, 3 domain events, invariants INV-N1 through INV-N5 | ![Notification & Search Context](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/NotificationSearchContextUML.png) |
| Notification & Search Context | v2 | Added `cancelledAt : LocalDateTime` field and updated `cancel()` method on NotificationSchedule. Added `cancelPendingForRecord(recordId : Long)` to NotificationScheduleRepository. Added `handleRenewEvent(event : BookRenewed)` to NotificationDispatchService. Added Hotspot 2 renewal cancellation policy note (Delta 2) | ![Notification & Search Context V2](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/diagrams/NotificationSearchContextUML%20V2.png) |

## Versioning Approach

- **v1** diagrams represent the initial tactical design produced during Part A of the assignment.
- **v2** diagrams incorporate all changes identified during the event storming and domain storytelling sessions (Part B). Each change traces back to a specific delta documented on the [Event Storming & Domain Storytelling Session Log](https://github.com/oatmealdk/CS4135-Library-Project/wiki/Event-Storming-&-Domain-Storytelling-Session-Log).
- All diagram changes are committed to the `main` branch with descriptive commit messages referencing the relevant delta numbers.
- Previous versions can be viewed through the Git commit history for any file in `docs/diagrams/`.

## Related Pages

- [Event Storming & Domain Storytelling Session Log](https://github.com/oatmealdk/CS4135-Library-Project/wiki/Event-Storming-&-Domain-Storytelling-Session-Log) - Full list of hotspots, deltas, and UML updates
- [Bounded Context Ownership](https://github.com/oatmealdk/CS4135-Library-Project/wiki/Bounded-Context-Ownership) - Who owns each context
- [Ubiquitous Language](https://github.com/oatmealdk/CS4135-Library-Project/wiki/Ubiquitous-Language) - Shared terminology across all models