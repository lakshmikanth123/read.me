# Design

## Problem and users
- **Students** miss events buried in chat groups. They need one searchable list, a saved list, registration with a clear outcome, and to hear about changes.
- **Organizers** juggle forms and sheets. They need drafts, publishing, a live participant list, capacity control, export and check-in.
- **Admin** decides which clubs exist and who first runs them, so nobody can post as a chapter they do not belong to.

## Architecture
A single FastAPI service over SQLite. `routes/` handles HTTP, `services.py` holds shared rules (visibility, registration, waitlist, notifications), `db.py` handles connections, transactions and migrations. A monolith suits one campus and a small team.

## Database
    users ─< sessions
    users ─< club_organizers >─ clubs ─< events
    users ─< saved_events     >─ events
    users ─< registrations    >─ events ─< announcements
    users ─< notifications    >─ events

- `registrations` has `UNIQUE(event_id, user_id)`, so duplicates are impossible. Cancelling changes status; registering again reuses the row and joins the back of the queue with a new ticket.
- Seat counts are computed from registrations, not stored, so they cannot drift.
- Times are stored as UTC text in one fixed format. Input must carry a timezone.

## API
| Area | Endpoints |
|---|---|
| Auth | `POST /auth/signup`, `/auth/login`, `/auth/logout`; `GET /auth/me` |
| Clubs | `GET, POST /clubs`; `POST /clubs/{id}/organizers`; `GET, POST /clubs/{id}/events` |
| Events | `GET /events`; `GET, PATCH, DELETE /events/{id}`; `POST .../publish`, `.../cancel`; `GET, POST .../announcements` |
| Student | `PUT, DELETE /events/{id}/save`; `POST, DELETE /events/{id}/registration`; `GET /me/saved`, `/me/registrations`, `/me/notifications`; `POST /me/notifications/{id}/read` |
| Organizer | `GET /events/{id}/registrations`, `.../registrations.csv`; `POST .../check-in` |

Errors: 401 not logged in, 403 not your club, 404 missing or hidden draft, 409 conflicts with current state, 422 bad input.

## Key decisions
- **No overselling.** Registration, cancellation and capacity changes run inside `BEGIN IMMEDIATE`, which takes the write lock before the seat count is read. A test races 12 students for 3 seats.
- **Waitlist instead of "full".** Freed or added seats go to the queue in order, automatically, and those students are notified.
- **Lifecycle** is draft → published → cancelled. Published events cannot be deleted or hidden again, because students may rely on them. "Finished" is derived from the end time.
- **Organizer is a per-club relationship**, not a user role. One person can be a student and run two clubs.
- **Opaque tokens, not JWT.** Only their hash is stored, and logout revokes immediately, at the cost of one lookup per request. Passwords use scrypt.
- **Safe to retry.** Registering or saving twice has no extra effect.
- **Clashes warn but do not block**; the student chooses.
- **CSV export escapes formulas**, since names are user input that will be opened in Excel.

## Assumptions
One campus; free events; individual (not team) registration; no organizer approval of registrations; cancellation allowed until start.

## Limitations and next steps
- Email ownership is not verified, so the domain restriction alone does not prove someone is a VIT student. Add email OTP or college SSO before real use.
- No login rate limiting, password reset or organizer removal.
- Notifications are in-app only. Email or WhatsApp delivery would use a queue and worker.
- SQLite allows one writer at a time and ties the service to one machine. Move to PostgreSQL (row locks with `SELECT ... FOR UPDATE`) when running several instances.
- Participant and saved lists are not paginated.
