---
name: testing
description: Rules and workflow for writing, changing, and running tests in Firebot RPG (Jest + ts-jest), including when a test is worth writing at all (never for coverage's sake). Use when adding or editing any `*.test.ts`, when changing code in `src/systems`, `src/data`, or `src/firebot` that has or needs tests, when fixing a bug (regression test), when a data-profile snapshot fails, or when asked to "add tests", "test this", or "run the tests".
---

# Testing Firebot RPG

Jest 30 with the `ts-jest` preset, `node` environment, roots `src/` (`jest.config.js`). There is no
Firebot runtime in tests: anything that would reach Firebot must be mocked or injected.

## Every test needs a reason to exist

We do not write tests for the sake of coverage. Add a test only when it protects behavior that a
manual Firebot run would not catch, or that a later refactor could silently break. Tests that only
add coverage are out of scope.

A test earns its place when it does at least one of these:

- **Guards a fixed bug** — it fails on the pre-fix code (see "Regression tests").
- **Pins behavior that is easy to break and hard to see** — e.g. restarting the world cycle must not
  stack intervals; nobody notices that in a manual run unless they toggle the game and count ticks.
- **Checks an invariant over real data** — e.g. unique ids, ids that resolve. "No bug found yet" is
  exactly what a guardrail test is for, as long as it is cheap and asserts something that could
  really go wrong.
- **Pins a non-obvious contract with Firebot** — e.g. `triggerUiRefresh` must run after
  `registerGame`, and registration must still work on Firebot versions without it.

Do **not** add a test that:

- only restates the code — a guarded passthrough, a settings getter, a one-line wrapper;
- mocks everything around the code, so it can only confirm the mocks — e.g. a mocked test of a
  Firebot effect call cannot show that Firebot accepts the payload; the manual run is the real check;
- would fail loudly anyway the first time the script loads (e.g. a missing manifest field).

**Prove the test is load-bearing.** When a test guards a fix or a specific behavior, break the code
on purpose (revert the fix, remove the guard), confirm the test fails for the expected reason, then
restore the code and confirm it passes. Say in your report that you did this.

**When asked to "add tests" or "suggest tests":** propose only tests that meet the bar above, each
with a one-line reason. List what you considered and deliberately did *not* add, and why ("Not
adding (low value)"). "No new unit tests; here is the manual check instead" is a valid answer.

## Commands

- `npx jest src/path/to/file.test.ts` — run one file while working on it.
- `npm test` — full suite.
- `npm test -- -u` — update snapshots. Only after reading the diff (see "Data profiles").
- `npm run validate` — lint, typecheck, test, build (`package.json`). Run before calling work done.
- `npx jest --coverage` — ad hoc only, to find untested code that *might* deserve a test under the
  bar above. Coverage is not a goal: no coverage thresholds are configured; do not add any.

Report results as they are. Do not say tests pass without having run them; if something fails,
show the output.

## Placement and structure

- Co-locate: `foo.ts` gets `foo.test.ts` in the same folder. Snapshots live in the adjacent
  `__snapshots__/` folder Jest creates; commit them.
- One top-level `describe` per exported function (or per behavior group); `it` names read as a
  sentence describing behavior: `it('does not stack intervals when the cycle is restarted')`.
- Arrange / act / assert. One logical behavior per `it`; several `expect`s are fine if they
  check the same behavior.
- Use `it.each` for boundary tables (see `getUnlockedJobTier` in `src/systems/jobs.test.ts`).
- Once a function is worth testing, cover the edges that could realistically be hit, not just the
  happy path: 0, negatives, exact thresholds, thresholds that collapse to the same value,
  unknown/missing ids, empty lists. Skip cases that cannot occur in practice.
- Test behavior through the public export, not private helpers or internal call order — unless the
  order *is* the behavior (`src/firebot/firebot.test.ts` asserts `registerGame` before
  `triggerUiRefresh` because the UI refresh depends on it).
- Import order is enforced by ESLint (`import-x/order`); run lint instead of hand-ordering.

## Layering: what to mock

The architecture rule carries into tests: only `src/firebot/*` talks to Firebot.

- **`src/systems/*` tests** never touch the real Firebot API. Mock the wrapper module with a
  factory that returns only what the code under test uses:

  ```ts
  jest.mock('../../firebot/firebot', () => ({
      logger: jest.fn(),
  }));
  ```

- Mock at module boundaries (`./settings`, `./world/world-cycle`), not deep internals. Settings
  getters are the seam for tunable numbers: mock the getter (`getWorldCycleTimeSettings: jest.fn(() => 60)`)
  instead of building a full `GameSettings` object.
- **`src/firebot/*` tests** inject fake Firebot modules through `setFirebot({ modules: { ... } })`
  rather than `jest.mock`, so the real wrapper logic runs against the fake.
- Never read from or write to a real Firebot install, user metadata, or `dist/`.

## Determinism

Nothing in a test may depend on unseeded randomness or wall-clock time.

- **Randomness:** spy on `Math.random` and restore it after each test, following
  `src/systems/jobs.test.ts`:

  ```ts
  let randomSpy: jest.SpyInstance<number, []>;
  afterEach(() => randomSpy?.mockRestore());

  it('rolls a spillover job when random is below the threshold', () => {
      randomSpy = jest.spyOn(Math, 'random').mockReturnValueOnce(0.01);
      // ...
  });
  ```

  This also controls dice: `rollDice()` (`src/systems/utils.ts`) uses `@dice-roller/rpg-dice-roller`,
  whose default engine calls `Math.random()`. Mock `rollDice` itself only when the test needs an
  exact roll total rather than a controlled random stream.
- When the exact value is not the point, assert an invariant or range over a loop of calls
  (e.g. "never returns an easy job") instead of pinning one random outcome.
- **Timers:** `jest.useFakeTimers()` in `beforeEach`; in `afterEach` clean up module state the code
  keeps (e.g. `stopGameCycle()`) and call `jest.useRealTimers()`. See `src/systems/cycle.test.ts`.

## Regression tests

A bug fix ships with a test that fails before the fix and passes after. Put a short comment above
it saying why the test exists and citing the issue (`// Regression test for ... (#24)`), especially
when the test looks odd without that context.

## Game data (`src/data/*`)

- Test **invariants** over the lists, not their contents: ids unique within a list (duplicate id 65
  was a real bug, #33), every referenced id resolves via `getItemByID()`, dice strings are bare
  `NdN` (no modifiers stored), required fields present.
- Do not re-list data in tests. A test that copies the table only proves the copy matches.
- Balance guidelines (class/title bonus ladders, job loot ranges from the wiki Developer Handbook)
  are **not** asserted as hard rules — some entries are deliberately off-ladder. They are watched
  by the data-profile snapshots. Turning a guideline into an enforced rule is a balance decision:
  ask, and log it in `docs/decisions/` if made.

## Data profiles and snapshots

`src/systems/data-profiles/` renders a Markdown report per data list (weapons, armor, shields,
spells, classes, titles, monsters, jobs), each backed by a snapshot test. The snapshot exists so a
data change fails the suite instead of the report silently going stale.

- When a data change fails a profile snapshot: read the diff, confirm it matches the change you
  intended (counts, ladders, ranges), then run `npm test -- -u`. If the diff shows something you
  did not intend, the data change is wrong — fix that, not the snapshot.
- Never run `-u` to clear failures you have not read.
- Adding a new data list? Add a matching profile and snapshot test alongside the existing ones.
- Snapshots are for these reports only. Logic tests use explicit assertions.

## Typing

TypeScript best practice applies to tests too.

- Avoid `as any`. Prefer typed stubs: `jest.Mocked<Pick<T, 'method'>>`, or a small typed factory
  (`makeCharacter(overrides: Partial<Character> = {}): Character`) for objects used in several
  tests. Where a cast is unavoidable (e.g. a partial Firebot `RunRequest`), cast as narrowly as
  possible and keep it in one place.
- Use `jest.mocked(fn)` or `jest.MockedFunction<typeof fn>` over `(fn as jest.Mock)` so mock
  return values stay type-checked.
- Tests must pass `npm run typecheck` like any other source.

## Isolation and hygiene

- Tests must not depend on run order. Reset mock state in `beforeEach` (`jest.clearAllMocks()` or
  per-mock `mockClear()`), restore spies in `afterEach`.
- If the module under test keeps state (timers, caches), reset it explicitly between tests; use
  `jest.resetModules()` only when there is no reset function.
- No committed `.only` / `.skip`, no `console.log`, no emojis in code.
- Comments explain *why* (Firebot quirk, issue number, non-obvious setup), not what the line does.

## Before finishing

1. Every new test has a reason to exist under the bar above; bug fixes have a regression test.
   If you added no tests, say why and give the manual check instead.
2. Tests guarding a fix or behavior were shown to be load-bearing (break the code, see red, restore).
3. Snapshot updates, if any, were read and are intended.
4. `npm run validate` passes, and the result is reported faithfully.
