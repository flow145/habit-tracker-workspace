# Web app architecture

## Tools

- package manager: pnpm
- language: TypeScript
- framework: React
- build tool: Vite
- PWA: vite-plugin-pwa with a web app manifest and service worker
- based on my react-starter with code quality tools setup
- habit data: TinyBase `MergeableStore` with IndexedDB persister
- sync: TinyBase WebSocket synchronizer over `reconnecting-websocket`
- device-local UI state: Zustand
- router: Wouter
- styling: CSS Modules
- headless accessible UI library: [Base UI](https://base-ui.com/llms.txt)
- forms and validation: Base UI's Form
- testing: mostly integration (Vitest, Testing Library) and some e2e (Playwright, planned)
- i18n: just English for now but use i18next to organize strings and pluralization
- date and time: date-fns

## Rules

- Organize `src` using Feature-Sliced Design (FSD). Keep non-Shared layers and slices flat; use segment directories only within `shared`.

## Habit Data Representation

- Calendar dates are represented as `DayString` values in `YYYY-MM-DD` form and manipulated through `Day`.
- JavaScript `Date` is used only for timestamps and determining the current local date.
- Habit colors are persisted as stable identifiers. Supported identifiers remain valid for existing habits even if they are no longer offered for selection.
- A persisted `Entry` represents one explicit completion.
- Only `complete` is persisted. `incomplete` and `not-required` are calculated at runtime.
- An Entry's row ID is `${habitId}/${day}`, so a Habit has at most one Entry per Day by construction.
- Computed entries are transient view data and are not persisted.
- Habit strength is derived from completion history and the current schedule and is not persisted.
- `schedule` is a single `object` cell, so concurrent edits merge it as a whole instead of mixing fields into a schedule nobody chose.
- Only `notes` has a default. Other cells are required without defaults.
- Rows missing a required cell and Entries whose Habit does not exist are ignored, not cleaned up. They appear when a deletion on one device merges with a later edit on another.

## State and Persistence

- A TinyBase `MergeableStore` is the source of truth for Habits and Entries while the app runs. An IndexedDB persister keeps its durable copy.
- UI modules read Habit data through `tinybase/ui-react` hooks. Habit actions write to the store synchronously, with no optimistic updates or rollbacks.
- The UI waits for the initial load. Autosave starts only after a successful load, so unreadable stored data is never overwritten. If the load fails, the app keeps working in memory without persistence.
- Save failures are reported but do not roll back the UI.
- Zustand holds only device-local UI state.

## Synchronization

- Sync runs after a successful local load, while a User the server confirmed since launch is signed in. A failed Session check doesn't stop it.
- The synchronizer is created on the socket's first open, because TinyBase gives up on a socket whose first attempt fails. After each reconnect it pulls remote changes, then pushes local ones.
- On close code `1008` the app re-checks the Session and keeps reconnecting. A confirmed sign-out stops sync.
- Last sync updates on each message received, or sent while connected. It's stored in `localStorage` per User and cleared on sign-out.

See [ADR 0002](adr/0002-use-tinybase-mergeable-store-for-habit-data.md) for the reasoning behind this design.
