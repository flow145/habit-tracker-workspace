---
status: accepted
---

# Use a TinyBase MergeableStore for Habit Data

The web app kept Habit data in IndexedDB behind a repository, mirrored in Zustand with optimistic updates, rollback, and per-Habit queues (ADR 0001). We moved Habits and Entries to a TinyBase `MergeableStore` persisted to IndexedDB, because TinyBase makes local-first apps with client-server synchronization easier to build and handles many of their corner cases, such as merging concurrent edits. The store is the runtime source of truth and React reads it through `tinybase/ui-react`. Zustand remains only for device-local UI state. Synchronization with the backend is added separately.

## Considered Options

- Keep IndexedDB + Zustand: rejected because it duplicates state in two places, needs coordination code, and would need a custom sync and merge layer.
- Plain TinyBase `Store`: rejected because only a `MergeableStore` can be synchronized and merged with the backend.

## Consequences

- Writes are synchronous in memory and persisted in the background, so rollback and queueing code is gone. Persistence failures no longer revert the UI.
- The schedule is one `object` cell so concurrent edits merge it as a whole.
- Entry row IDs are derived from Habit and Day, so uniqueness no longer depends on an IndexedDB index.
- A concurrent edit on another device can bring back a deleted row with only the edited cells. This is accepted: required cells have no defaults, and the UI ignores incomplete rows and Entries without a Habit.
