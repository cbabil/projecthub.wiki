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

## Mocking patterns

### Toast notifications
The app uses a toast system instead of `window.alert()`. Mock the ToastContext in tests:

```typescript
const mockAddToast = vi.fn();
vi.mock('../src/renderer/context/ToastContext.js', () => ({
  useToast: () => mockAddToast,
  useToasts: () => ({ toasts: [], removeToast: vi.fn() }),
  ToastProvider: ({ children }) => children
}));

// In tests, assert toast calls:
expect(mockAddToast).toHaveBeenCalledWith('Error message', 'error');
```

### IPC and preload APIs
Mock window.projecthub methods for filesystem operations:

```typescript
(window.projecthub as any).deleteTemplate = vi.fn().mockResolvedValue({ ok: true });
```

## Type safety
- Strict TypeScript with minimal `any` usage (only in IPC variadic args).
- Custom interfaces for external data: `GitHubRelease`, `PackMetadataYaml`, etc.
- Error handling uses `unknown` type with proper type guards.

## Quality gates
- Run `yarn lint`, `yarn typecheck`, and `yarn test` before merging.
- Keep coverage meaningful; target wizard flows, data grid sorting/search, template/library actions.

## Code organization
- Components split into focused files (< 150 lines preferred).
- Custom hooks extract complex state logic from components.
- Contexts use `useMemo`/`useCallback` to prevent unnecessary re-renders.
