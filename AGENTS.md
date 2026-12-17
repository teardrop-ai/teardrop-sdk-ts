# Project instructions

`teardrop-sdk-ts` is a published TypeScript client library for the Teardrop API. Live code in `src/` and the contracts in `spec/` are the source of truth; `docs/` explains SDK usage.

## Build and test

- Install dependencies with `npm install`.
- Type-check with `npm run lint` (`tsc --noEmit`), build with `npm run build`, and run unit tests with `npm test`.
- Run one test file with `npm test -- tests/<module>.test.ts`.
- `npm run test:integration` needs `TEARDROP_TEST_URL` and credentials; without them those tests skip.
- Node 18+ and npm are the only toolchain. There is no Python environment here.

## Layout and invariants

- `src/` holds one module per resource. `src/types.ts` is one flat file of request, response, and event interfaces. `src/index.ts` is the public barrel and must export every new public name.
- `getAgentCard()` is an unauthenticated GET. There are no client-side TTL caches.
- `agent.run()` is an async generator; all other public methods return promises.
- USDC amounts are atomic integers with 6 decimals. Use `formatUsdc()` and `parseUsdc()`.
- `HttpTransport.throwForStatus()` maps HTTP status codes to exceptions in `src/errors.ts`.
- `notes/` and `dist/` are gitignored. `spec/openapi.json` and `spec/events.schema.json` come from the backend, so do not edit them locally.

## Agent workflow (OMP)

- Skills load on demand. Invoke one with `/skill:<name>` or let its description match the task.
  - `/skill:dev-cycle`: scoped research, plan, implement, verify loop for SDK changes.
  - `/skill:deep-researcher`: read-only research against code, specs, and tests.
  - `/skill:speedy-coder`: implementation and refactoring.
  - `/skill:ruthless-critic-verifier`: strict review of code, plans, and research.
  - `/skill:heal-from-spec-diffs`: align the SDK with a changed backend spec. Hidden from automatic use, so call it by name.
- Phase state lives in `.memories/session/` (`session.md`, `plan.md`). Keep it short.
- Hard rules that must reach subagents live in `.omp/RULES.md`.

## Writing docs

- Docs use plain punctuation. Do not use em dashes.
- Update the matching `docs/*.md` guide when public behavior changes, and add a row to the README Documentation table for new guides.
