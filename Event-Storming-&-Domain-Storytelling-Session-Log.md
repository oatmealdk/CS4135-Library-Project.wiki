## Session Details

| Detail | Info |
|---|---|
| **Date** | April 6th |
| **Duration** | 3 hours |
| **Location** | Remote (Miro board) |
| **Participants** | Fionn O'Sullivan, Oisín Dermot Kelly, Conor Hayes, Rian Quinn |

## Session Overview

We had one large session in which we drafted domain flows in order to identify improvements from our drafted domain model in the initial part of the assignment. From the domain flows we drafted, we identified hotspots, translated them into deltas for which changes were applied to our architecture, and then crafted domain narratives to assert the new domain model can be applied successfully. We then subsequently placed ourselves in the minds of potential stakeholders, and made some small changes to the domain narratives as a result. We also refined the ubiquitous language from the previous section as a result of the session.

## Colour Legend

| Colour | Represents |
|---|---|
| Orange | Domain Event |
| Blue | Command |
| Yellow | Actor |
| Purple | Policy |
| Green | View |

## Event Storming Flows

### User & Authentication Flow

Covers Registration, Login, and Token Validation. Key policies include email uniqueness, password complexity requirements, token expiry and revocation checks.

![User & Authentication Flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/User%20%26%20Authentication%20domain%20flows.png)

### Admin Book Management Flow

Covers Add Book, Update Book, and Remove Book from Catalogue. Key policies include ISBN uniqueness (INV-C3), totalCopies >= 1 (INV-C4), and checking the Borrowing context for active borrows before removal (INV-C2).

![Admin Book Management Flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/Admin%20Book%20Management%20domain%20flows.jpg)

### Borrowing Flow

Covers Borrow Book, Return Book, Renew Book, and Overdue Detection. Key policies include availability check (INV-B1), max concurrent borrows (INV-B9), grace period for fines (INV-B2), renewal cap (INV-B3), and valid status transitions (INV-B5).

![Borrow Book Flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/Borrow%20Book%20domain%20flow.png)
![Renew Book Flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/Renew%20Book%20domain%20flow.png)
![Return Book Flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/Return%20Book%20domain%20flow.png)
![Check overdue records flow](https://github.com/oatmealdk/CS4135-Library-Project/blob/main/docs/event-storming/Check%20overdue%20records%20domain%20flow.png)

## Hotspots & Resolutions

| # | Hotspot | Resolution |
|---|---|---|
| 1 | **Concurrent Borrow**: Two users could borrow the last copy simultaneously, both passing the availability check. | Added the `version` field to Book entity for optimistic locking. Second concurrent request receives a conflict error. |
| 2 | **Notification Cancellation on Renewal**: Original notification schedules remained tied to old due date after renewal. | On `BookRenewed` event, cancel all pending NotificationSchedules for that recordId and create new ones based on the updated due date. Added `cancel()` method and `cancelledAt` field. |
| 3 | **Grace Period for Fines**: Fines applied immediately even if only one day late. | Updated INV-B2: fine only if `returnDate > dueDate + 1 day`. Grace period implemented as a configurable constant in FineCalculationService, able to be update in our configuration server. |
| 4 | **Soft Delete vs Hard Delete**: Hard deleting a book would break historical borrow record references. | Book removal sets `status = REMOVED` (soft delete). Ubiquitous language updated from "delete" to "remove from catalogue." |
| 5 | **Token Revocation on Deactivation**: Deactivating a user didn't invalidate their active JWT tokens. | `deactivate()` now calls `revokeAllByUserId()` in the same transaction. Explicit policy added to AuthenticationService. |
| 6 | **Max Concurrent Borrows**: No limit on simultaneous borrows per user. | Added INV-B9: max 5 active borrow records per user (configurable). BorrowingService checks active borrow count before creating a new record. |

## Deltas Applied to Model

| Delta | Insight | Impact | Context Affected |
|---|---|---|---|
| 1 | Concurrent borrow race condition | Added `version : Long` to Book entity for optimistic locking | Book Catalogue |
| 2 | Notification schedules not cancelled on renewal | Added `cancel()` method and `cancelledAt` field to NotificationSchedule; new policy on BookRenewed event | Notification |
| 3 | No fine grace period | Updated INV-B2 to include 1-day grace period in FineCalculationService | Borrowing |
| 4 | Hard delete breaks borrow history | Clarified "delete" as soft delete (`status → REMOVED`) | Book Catalogue |
| 5 | Deactivation doesn't revoke tokens | Added `deactivateUser()` to AuthenticationService with `revokeAllByUserId()` cascade | User & Auth |
| 6 | No limit on simultaneous borrows | Added INV-B9: max 5 concurrent active borrows per user | Borrowing |
| 7 | "Session expired" vs "Token expired" used interchangeably | Standardised on "Token Expired" across codebase, UI, and docs | User & Auth |
| 8 | "Delete book" vs "Remove from catalogue" inconsistency | Standardised on "Remove from catalogue" in code, API, UI, and docs | Book Catalogue |
| 9 | "Browse" vs "Search" used interchangeably | "Search" = filtered query with parameters; "Browse" = full unfiltered catalogue | Search |

## UML Updates Post-Session

- **Borrowing Context v2**: Added INV-B9 (max 5 concurrent borrows). Modified INV-B2 to include 1-day grace period.
- **Book Catalogue Context v2**: Added `version : Long` field to Book entity. Updated BookRemoved event description to clarify soft-delete semantics.
- **Notification Context v2**: Added `cancel()` method and `cancelledAt` field to NotificationSchedule. Added cancellation policy on BookRenewed event handling.
- **User & Auth Context v2**: Added explicit token revocation cascade policy note to AuthenticationService.

Updated diagrams are committed to `docs/diagrams` in the repository.

## Domain Storytelling

### Narratives Drafted

Below are the domain narratives created as a result of the session. We've detailed this exactly in the PDF submitted.

| Story | Actor | Scenario |
|---|---|---|
| 1 | Dylan (4th year student) | Student borrows a book: full borrow flow including availability check, INV-B9, notification scheduling |
| 2 | Dylan | Student returns an overdue book: fine calculation with grace period, notification sent |
| 3 | James (1st year student) | New student registers and logs in: registration flow, role assignment, JWT issuance |
| 4 | James | Token expires mid-action: expired JWT, 401 response, Axios interceptor redirect, re-authentication |
| 5 | Maura (Admin) | Admin adds a new book: ISBN uniqueness, category assignment, BookAdded event |
| 6 | Maura | Admin tries to remove a currently borrowed book: active borrow check, deletion rejected |
| 7 | System scheduler | System sends a due-date reminder: scheduled notification processing, send/retry/mark as sent |
| 8 | Mark (final year student) | Student searches and filters for a book: SearchFilter validation, pagination, sorted results |

### Stakeholder Validation

The full team reviewed all domain stories during a group review session, acting from the perspective of domain stakeholders. This resulted in the following refinements:

- **Story 2**: Oisín noted the fine calculation explanation initially omitted the grace period. Fionn updated the steps to explicitly show the 1-day grace period subtraction (3 days overdue → 2 chargeable days → €1 fine).
- **Story 4**: Conor pointed out the original draft didn't mention the Axios interceptor's role in the automatic redirect. Oisín added the step to reflect actual frontend behaviour.
- **Story 5**: Fionn suggested the story should explicitly mention the category assignment step, which Conor had originally omitted. Steps were added accordingly.
- **Story 7**: Oisín asked what happens on send failure. Rian added the alternate path covering the retry mechanism and the INV-N4 constraint.

### Ubiquitous Language Updates

Three refinements to the ubiquitous language emerged from the domain storytelling process:

| Original Term | Updated Term | Reason |
|---|---|---|
| "Session expired" | "Token expired" | System is stateless with no server-side sessions; authentication is purely JWT-based (from Story 4) |
| "Delete book" | "Remove from catalogue" | Implementation is a soft delete; "delete" is misleading (from Story 6) |
| "Browse" / "Search" used interchangeably | "Search" = filtered query; "Browse" = full unfiltered catalogue | Removes ambiguity in API naming, UI labels, and documentation (from Story 8) |

Full ubiquitous language glossary: [Ubiquitous Language](https://github.com/oatmealdk/CS4135-Library-Project/wiki/Ubiquitous-Language)