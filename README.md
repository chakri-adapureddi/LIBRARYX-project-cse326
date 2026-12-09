# LIBRARYX

LIBRARYX is a static academic demonstration of a Smart Library Seat & Resource Booking System.

## Description

Students can register, sign in, discover library seats and resources, reserve time slots, cancel eligible bookings, view history and receive in-app notifications. Administrators can manage seats, resources, bookings and students and view analytics derived from stored records.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- LocalStorage
- SessionStorage-compatible session metadata
- Canvas API
- SVG/CSS icons

## Run locally

Open `index.html` directly, or start a static server:

```powershell
cd C:\projects\LIBRARYX-COMPLETE
python -m http.server 8080
```

Then open `http://127.0.0.1:8080`.

## Shared browser data

LIBRARYX stores demo accounts, seats, bookings, resources and activity in `LocalStorage`, which is scoped to the complete origin (scheme, hostname and port). For student and administrator pages to share data, open both in the same browser profile at the same origin, preferably `http://127.0.0.1:8080/`. Do not mix `localhost` with `127.0.0.1`, `http` with `https`, or ports such as `5500` and `8080`; each has separate browser storage. Login sessions are tab-specific and use `SessionStorage`.

LocalStorage synchronization is limited to tabs in the same browser profile and origin. Cross-device or institutional access requires a shared backend and database.

## Demo account

- Administrator: `admin@libraryx.demo`
- Password: `Admin123!`
- The account password is initialized locally by the first administrator login.

Student accounts are created through `register.html`. No demo student password is distributed.

## Storage

The application uses keys prefixed with `libraryx_` for users, session, seats, bookings, resource bookings, notifications, activity and settings.

## Limitations

LocalStorage is browser-specific and is not synchronized across devices. This application is an academic frontend simulation. Frontend-only authentication is not production-grade security. Passwords use browser Web Crypto where available; a real system requires server-side identity, authorization and database controls.

## GitHub Pages

Upload the project folder contents to a repository. Enable Pages from the repository settings and choose the branch/root folder. Relative paths keep the static application compatible with Pages.

## Documentation

Additional documents are available in `docs/`.
