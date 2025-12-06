# Testing and Quality

## Test stack
- **Runner:** Vitest (`jsdom` environment)
- **Assertions:** @testing-library/react + user-event
- **Coverage:** V8 (`text`, `lcov` reports to `coverage/`)

## Commands
- `yarn test` – run full suite
- `yarn test:watch` – watch mode
- `yarn test -- --coverage` – coverage report
- `yarn typecheck` – TypeScript over app + tests (`tsconfig.tests.json`)
- `yarn lint` – ESLint

## Locations
- Tests live in `tests/**/*.test.tsx?`
- Setup: `tests/setup.ts`

## Writing tests
- Prefer Testing Library queries (`screen.getBy...`); avoid implementation details.
- Mock IPC/File APIs via preload bridges; avoid Node globals in renderer tests.
- Use `userEvent` for realistic interactions.

## Quality gates
- Run `yarn lint`, `yarn typecheck`, and `yarn test` before merging.
- Keep coverage meaningful; target wizard flows, data grid sorting/search, template/library actions.
