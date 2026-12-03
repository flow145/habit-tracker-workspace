---
status: accepted
---

# Store Synced Data as One JSON Row per User

Each User's `MergeableStore` is one JSON row in `habit_data`, written by a custom persister. TinyBase's PostgreSQL persisters can't store a `MergeableStore` as tables and keep only one store per table in JSON mode.

## Considered Options

- `createPgPersister` with a table per User: holds pool connections per syncing User and needs manual cleanup on User deletion.

## Consequences

- `ON DELETE CASCADE` removes a User's data with the User.
- Habits and Entries can't be queried with SQL.
