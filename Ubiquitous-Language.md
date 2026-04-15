The following ubiquitous language includes terms used consistently across all models and code.

| Term | Definition |
|---|---|
| Patron | The term used to refer to students or staff members who borrow books from the library. |
| Borrow | When a patron checks out an available book, creating a borrow record. |
| Return | When a patron brings back a borrowed book, which closes the borrow record. |
| Renewal | When a patron extends the due date of a borrow record, subject to a maximum limit. |
| Fine | A penalty for a certain amount of money applied when a patron misses a due date (plus a 1-day grace period). Calculated based on the number of chargeable days past the due date. |
| Available Copies | Number of borrowable versions of a specific book. |
| Book Status | The lifecycle state of a book: AVAILABLE, BORROWED, RESERVED, REMOVED. |
| Borrowed Status | The lifecycle state of a borrow record: ACTIVE, RETURNED, OVERDUE, RENEWED. |
| Notification | An alert received by a patron when a book has an upcoming due date, is overdue, or if a fine has been applied. |
| Catalogue | The complete collection of books included in the E-Library system. |
| Role | The access level of a user of the system, which will dictate what actions are available to them: STUDENT, STAFF, ADMIN. |
| Token Expired | When a patron's JWT authentication token has passed its `expiresAt` timestamp and can no longer be used. The patron must re-authenticate to receive a new token. (Previously referred to as "Session Expired" - updated because the system is stateless with no server-side sessions.) |
| Remove from Catalogue | When an admin soft-deletes a book by setting its status to REMOVED. The book no longer appears in search results but historical borrow records are preserved. (Previously referred to as "Delete" - updated to reflect soft-delete implementation.) |
| Search | A filtered query using keywords and/or parameters to find specific books. |
| Browse | Viewing the full, unfiltered catalogue. A browse request is a search with no filters applied. |

## Updates from Event Storming & Domain Storytelling

The following terms were added or refined during the event storming and domain storytelling sessions:

| Change | Original | Updated | Reason |
|---|---|---|---|
| Delta 7 | "Session Expired" | "Token Expired" | System is stateless with no server-side sessions; authentication is purely JWT-based (from Domain Story 4) |
| Delta 8 | "Delete book" | "Remove from Catalogue" | Implementation is a soft delete; "delete" is misleading (from Domain Story 6) |
| Delta 9 | "Browse" / "Search" used interchangeably | "Search" = filtered query; "Browse" = full unfiltered catalogue | Removes ambiguity in API naming, UI labels, and documentation (from Domain Story 8) |
| Delta 3 | — | Fine definition updated | Added reference to 1-day grace period following Hotspot 3 resolution |