# Backend Architecture

## Stack

- Package manager: pnpm
- Runtime: Node.js
- Language: TypeScript
- Framework: Express
- Database: PostgreSQL
- Synchronization: TinyBase
- Authentication: Better Auth
- Logging: Pino
- Containerization: Docker
- Application hosting: Render
- Database hosting: Supabase
- Monitoring: TBD

## Responsibilities

The backend provides:

- User authentication.
- Remote persistence for Habits and Entries only.
- Synchronization between clients and the backend.
- User data isolation.

## Authentication

- Better Auth provides email OTP sign-in and sessions. A valid OTP for an unknown email creates a User.
- Development logs OTPs. Staging and production send OTPs with Resend from `RESEND_FROM_EMAIL` on a verified sending subdomain.
- Configure `BETTER_AUTH_SECRET` and `BETTER_AUTH_URL` in every runtime stage; use HTTPS for staging and production. Staging and production require `RESEND_API_KEY`; production also requires `RESEND_FROM_EMAIL`.
- Better Auth deletes a User only from a fresh Session (`freshAge`, default 1 day). The `email-verification` OTP type is reserved for confirming User deletion: its email asks to confirm the deletion, and `emailVerification.autoSignInAfterVerification` makes verifying it create the fresh Session.
- Deleting a User cascades to their `habit_data` row and closes their sync connections.
- Every OTP request starts the resend cooldown, even for an email without a User; otherwise the cooldown would reveal which emails are registered. A failed send clears it in `sendVerificationOTP`, because Better Auth skips after hooks for errors that aren't `APIError`s.

## Data ownership and storage

- PostgreSQL is the remote persistent store.
- Each User's TinyBase `MergeableStore` is one JSON row in `habit_data`, rewritten on every change. See [ADR 0001](adr/0001-store-synced-data-as-one-json-row-per-user.md).
- Users must not be able to read or modify another User's data.
- `pnpm db:migrate` runs Better Auth's migrations, then `src/db/migrations/*.sql` once each.

## Synchronization model

- TinyBase `MergeableStore`s merge with CRDT/LWW semantics; no custom conflict resolution.
- A TinyBase `WsServer` on the Express port syncs each User on the path `sync/<userId>`.
- Connections are authorized by `Origin` and the session cookie on connect only. See [ADR 0001](../adr/0001-authenticate-sync-websocket-with-session-cookie.md).
- Clients may write only known `habits` and `entries` cells, and no Values.
- The backend runs as a single instance, because each path's store lives in its memory.
