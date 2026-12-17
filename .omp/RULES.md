Never commit, push, or publish without the user asking.
Do not edit generated artifacts under `dist/` or the backend-owned specs in `spec/`.
Public API changes must update `src/index.ts` exports and the matching `docs/*.md` guide.
Keep JWTs, client secrets, and event-trigger secrets out of logs, printouts, and error messages.
Use npm scripts only. There is no Python virtual environment in this repo.
Write documentation without em dashes.
