# teardrop-sdk-ts

TypeScript SDK for the [Teardrop](https://teardrop.dev) AI agent API, with fully typed streaming agent runs, automatic token refresh, x402 payment support, and namespaced resource modules.

## Requirements

- Node.js ≥ 18
- TypeScript ≥ 5 (optional; the package ships `.d.ts` declarations)

## Install

```bash
npm install teardrop-sdk
```

## Quick Start

```typescript
import { TeardropClient } from "teardrop-sdk";

const client = new TeardropClient({
  baseUrl: "https://api.teardrop.dev",
  email: "you@example.com",
  secret: "your-password",
});

for await (const event of client.agent.run({ message: "What is 2 + 2?" })) {
  if (event.event === "TEXT_MESSAGE_CONTENT") {
    process.stdout.write(event.data.delta);
  }
}
```

## Documentation

Full usage guides live in [docs/](docs/), one file per feature area:

| Topic | Module | Covers |
|-------|--------|--------|
| [Authentication](docs/authentication.md) | `client.auth`, `client.credentials` | Login methods, SIWE, registration, invites, token refresh, M2M credentials |
| [Agent Runs](docs/agent-runs.md) | `client.agent` | SSE streaming, tool policy, event types, `collectText`, agent card |
| [Memory](docs/memory.md) | `client.memory` | Org-scoped persistent memory read during runs |
| [Tools & MCP Servers](docs/tools-and-mcp.md) | `client.tools`, `client.mcp` | Org-private webhook tools and external MCP server registration |
| [Billing & Usage](docs/billing-and-usage.md) | `client.billing`, `client.usage` | Balance, pricing, invoices, Stripe/USDC top-ups, usage summaries |
| [LLM Configuration & Models](docs/llm-and-models.md) | `client.llm`, `client.models` | Provider/model routing, BYOK, benchmark-driven model selection |
| [Automation](docs/automation.md) | `client.schedules`, `client.eventTriggers` | Interval-based scheduled runs and inbound event triggers |
| [Labeling](docs/labeling.md) | `client.labeling` | Query definitions, submit predictions and proofs, review results, bind schedules, override scored labels |
| [Scorecards](docs/scorecards.md) | `client.scorecards` | Discover prediction tasks, leaderboards, per-subject scores |
| [Wallets & Delegation](docs/wallets-and-delegation.md) | `client.wallets`, `client.agentWallets`, `client.a2a` | SIWE wallets, CDP agent wallets, cross-org A2A delegation |
| Administration | `client.admin` | Organization, user, billing, settlement, and platform administration |
| [Error Handling](docs/error-handling.md) | cross-cutting | `TeardropError` hierarchy and retry patterns |
| [Type Reference](docs/type-reference.md) | `teardrop-sdk` | Exported TypeScript types indexed by method |

The canonical API contracts are [spec/openapi.json](spec/openapi.json) (REST schema) and [spec/events.schema.json](spec/events.schema.json) (SSE event payloads). Treat them as the source of truth if a guide and a spec disagree.

## Development

```bash
npm install       # install dependencies
npm run lint      # type-check (tsc --noEmit)
npm run build     # build
npm test          # unit tests
```

Integration tests make real HTTP requests against the Teardrop API and skip automatically unless `TEARDROP_TEST_URL` is set. Set the following to enable them:

```bash
export TEARDROP_TEST_URL="https://api.teardrop.dev"
export TEARDROP_TEST_EMAIL="you@example.com"
export TEARDROP_TEST_SECRET="your-password"
# Optional: use a pre-authenticated JWT and avoid login rate limits.
# export TEARDROP_TEST_TOKEN="eyJ..."

npm run test:integration
```

Additional opt-in variables cover billable agent runs, credential rotation, A2A trusted-agent mutation, agent-wallet mutation, and MCP endpoints. See the test suite for details.

## License

MIT
