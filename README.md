<p align="center"><img src="assets/banner.webp" alt="Tactord — Operations Agent Desk" width="100%"></p>
<h1 align="center">TACTORD</h1>
<p align="center">Order in Every Action.</p>
<p align="center"><a href="https://tactord.com">Website</a> &nbsp;·&nbsp; <a href="https://x.com/TactordAgents">X</a> &nbsp;·&nbsp; <a href="https://github.com/tactordagents/spec">Specifications</a></p>

---

## Token information

| Field | Value |
| --- | --- |
| Ticker | **$TACTORD** |
| Token contract address (project-supplied) | `0x1d0c2ed0b02d2e6660b3ca6dd5f983e98d2681f4` |

The token identifier is separate from the CRE reference contracts. It does not imply deployment of the coordination engine or onchain settlement.

## Autonomous Resource Coordination Infrastructure

Tactord is an open-source development project exploring how independent financial agents can coordinate their requests against a finite shared resource budget.

The current reference implementation introduces **Coordinated Resource Execution (CRE)**: a deterministic allocation model that validates requests, evaluates available capacity, orders competing intents and computes allocations before any execution is considered.

**Current milestone:** local working prototype · CRE Core v0.1.0 · SDK v0.1.0 · MCP v0.1.0

### Why Tactord?

As more software agents participate in financial workflows, independently valid requests may collectively exceed the capital available to them. A treasury agent, liquidity agent and payment agent can all request resources from the same budget without knowing the full demand.

Tactord explores a coordination layer between intent formation and eventual execution. The goal is to make competing requests inspectable and resource allocation predictable.

The present implementation addresses capacity conflicts. Authentication, persistent reservations and transaction settlement are separate engineering milestones.

## System architecture

```mermaid
flowchart TD
    Agent[AI agent host] --> MCP[MCP server / stdio]
    Developer[Developer application] --> SDK[Developer SDK]
    Web[Interactive web workspace] --> SDK
    MCP --> SDK
    SDK --> Core[CRE Core]
    Core --> Validation[Intent validation]
    Core --> Capacity[Capacity analysis]
    Core --> Allocation[Deterministic allocation]
    Allocation --> Plan[Allocation plan]
    Spec[CRE-001 specification] -. defines .-> Core
    Spec -. defines allocation rule .-> Solidity[Solidity reference model]
```

| Layer | Responsibility |
| --- | --- |
| Application | Browser workspace and external developer applications |
| Agent interface | Local MCP tools for compatible AI hosts |
| Developer interface | Stateless SDK with TypeScript declarations |
| Coordination | Input validation, ordering, capacity analysis and allocation |
| Reference model | Pure Solidity implementation of the ordered allocation rule |
| Specification | Shared semantics, invariants and future protocol proposals |

The website and MCP server use the same core through pinned SDK dependencies. The Solidity model is a separate reference implementation; it is not connected to the website or deployed onchain.

## Coordinated Resource Execution

### Intent model

Each proposed request describes an agent, a unique intent identifier and a requested amount. Priority and permission for partial allocation are optional.

```json
{
  "id": "treasury-001",
  "agent": "Treasury",
  "amount": 4000,
  "priority": 2,
  "allowPartial": false
}
```

### Coordination lifecycle

1. **Validate** — reject malformed inputs, duplicate intent IDs and unsafe integer totals.
2. **Assess capacity** — compare the combined demand with the supplied resource budget.
3. **Order intents** — process higher priorities first; retain input order when priorities tie.
4. **Allocate** — satisfy requests that fit; allocate a remainder only where partial allocation is permitted.
5. **Return the plan** — report each allocation, deferred amount and remaining capacity without mutating the input or moving funds.

### Allocation guarantees

For the implemented single-resource model:

- Every allocation is non-negative and does not exceed its request.
- Total allocated units plus remaining capacity equals the supplied capacity.
- Total allocated units plus deferred units equals total requested units.
- Identical inputs produce identical results.
- Non-partial requests receive either their full requested amount or zero.

Amounts are non-negative safe integers. The model does not promise optimal packing, fairness, multi-asset coordination or general dependency resolution.

### Example: four agents, one budget

| Agent | Requested | Allocated | Deferred |
| --- | ---: | ---: | ---: |
| Treasury | 4,000 | 4,000 | 0 |
| Liquidity | 3,500 | 3,500 | 0 |
| Payment | 2,000 | 2,000 | 0 |
| Rebalance | 3,000 | 500 | 2,500 |
| **Total** | **12,500** | **10,000** | **2,500** |

Available capacity: **10,000 units** · Remaining: **0 units**.

The first three requests fit. Rebalance permits partial allocation and receives the remaining 500 units. This is a reproducible local computation, not a record of live financial activity.

Read the full [CRE-001 specification](https://github.com/tactordagents/spec/blob/main/specs/CRE-001.md) and [intent schema](https://github.com/tactordagents/spec/blob/main/schemas/intent.schema.json).

## Repository ecosystem

| Repository | Responsibility | Verification |
| --- | --- | --- |
| [Tactord](https://github.com/tactordagents/Tactord) | Website and interactive workspace | [![CI](https://github.com/tactordagents/Tactord/actions/workflows/deploy-pages.yml/badge.svg?branch=main)](https://github.com/tactordagents/Tactord/actions/workflows/deploy-pages.yml) |
| [core](https://github.com/tactordagents/core) | Deterministic allocation primitives | [![CI](https://github.com/tactordagents/core/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/core/actions/workflows/test.yml) |
| [sdk](https://github.com/tactordagents/sdk) | Developer API and TypeScript declarations | [![CI](https://github.com/tactordagents/sdk/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/sdk/actions/workflows/test.yml) |
| [mcp](https://github.com/tactordagents/mcp) | Five local tools for agent hosts | [![CI](https://github.com/tactordagents/mcp/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/mcp/actions/workflows/test.yml) |
| [contracts](https://github.com/tactordagents/contracts) | Pure Solidity allocation reference | [![CI](https://github.com/tactordagents/contracts/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/contracts/actions/workflows/test.yml) |
| [spec](https://github.com/tactordagents/spec) | CRE semantics and future design proposals | [Read specification](https://github.com/tactordagents/spec/blob/main/specs/CRE-001.md) |
| [examples](https://github.com/tactordagents/examples) | Runnable SDK examples | [![CI](https://github.com/tactordagents/examples/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/examples/actions/workflows/test.yml) |

## Developer quickstart

### 01 / Run the example

Requirements: Node.js 22+, npm and Git. No API keys or wallets are required.

```sh
git clone https://github.com/tactordagents/examples.git
cd examples
npm install
npm run demo
npm test
```

### 02 / Use the SDK

```sh
git clone https://github.com/tactordagents/sdk.git
cd sdk
npm install
npm test
```

The following ESM example can be run from the cloned SDK repository:

```js
import { createClient } from "./src/index.js";

const client = createClient({ capacity: 100 });

const intents = [
  { id: "a", agent: "Treasury", amount: 80, priority: 1 },
  { id: "b", agent: "Liquidity", amount: 50, allowPartial: true }
];

const plan = client.simulateAllocation(intents);

console.log(plan.allocated); // 100
console.log(plan.deferred);  // 30
```

| SDK client method | Purpose |
| --- | --- |
| `validateIntent(intent)` | Return validation errors |
| `checkCapacity(intents)` | Compare demand and capacity |
| `simulateAllocation(intents)` | Produce a deterministic allocation plan |
| `detectConflicts(intents)` | Report capacity constraints |
| `planExecution(intents)` | Return an illustrative ordered plan |

All calls are stateless. Packages are currently consumed from source and pinned Git dependencies, not a public npm release.

### 03 / Connect an AI agent with MCP

```sh
git clone https://github.com/tactordagents/mcp.git
cd mcp
npm install
npm test
```

For a compatible host that supports local stdio MCP servers, configure the absolute path to the cloned server:

```json
{
  "mcpServers": {
    "tactord": {
      "command": "node",
      "args": ["/absolute/path/to/mcp/src/server.js"]
    }
  }
}
```

| MCP tool | Capability |
| --- | --- |
| `validate_intent` | Validate an individual request |
| `check_capacity` | Inspect a proposed budget |
| `simulate_allocation` | Calculate allocations and deferrals |
| `detect_conflicts` | Identify capacity constraints |
| `plan_execution` | Compute a hypothetical ordered plan |

Except for validation, tools receive a capacity and an array of intents. The server exposes read-only local computations and does not request wallet permissions or submit transactions.

See [MCP documentation](https://github.com/tactordagents/mcp) for setup and integration testing.

### 04 / Explore the website

Visit [tactord.com](https://tactord.com) to interact with the CRE workspace, adjust available capacity and compare treasury-first, payments-first or smallest-request-first ordering.

For local development, clone the [website repository](https://github.com/tactordagents/Tactord), install dependencies and run `npm run dev`.

### 05 / Test the Solidity model

With Foundry installed:

```sh
git clone https://github.com/tactordagents/contracts.git
cd contracts
forge build
forge test
```

The pure Solidity reference expects preordered requests and per-request partial allocation flags. It does not authenticate intents, manage balances, hold funds or perform external calls.

## Technology stack

| Component | Technology |
| --- | --- |
| Core | JavaScript ESM, Node.js native test runner |
| SDK | JavaScript ESM, TypeScript declarations |
| Agent interface | Model Context Protocol, stdio, Zod |
| Web | React, TypeScript, Vite, Tailwind CSS |
| Solidity reference | Solidity 0.8.28, Foundry |
| Specification | Markdown, JSON Schema |
| CI and hosting | GitHub Actions, GitHub Pages |

## Testing and reproducibility

The ecosystem includes core unit and invariant tests, SDK integration tests, an MCP stdio round trip, example smoke tests, Solidity unit and fuzz tests, and website regression tests plus type checking and build checks.

The core test suite exercises conservation, determinism and input immutability across 200 generated cases. The CI badges above link to actual workflow results. Passing these tests verifies the scoped prototype behaviour; it does not constitute a security audit.

## Development roadmap

| Milestone | Status |
| --- | --- |
| Deterministic single-resource allocation | Implemented |
| SDK and local MCP integration | Implemented |
| Interactive workspace using shared core | Implemented |
| Pure Solidity allocation reference | Implemented locally |
| CRE-001 and portable intent schema | Documented |
| CRE-002 reservation lifecycle | Design proposal |
| Persistent resource ledger and atomic reservations | Planned |
| Authenticated intents and execution policies | Planned |
| Multi-resource coordination | Research |
| Robinhood Chain settlement integration | Planned; not deployed |

The next engineering priority is the reservation lifecycle: idempotency, expiry, cancellation and concurrency-safe accounting. See [CRE-002](https://github.com/tactordagents/spec/blob/main/specs/CRE-002.md) for proposed semantics and open questions.

## Security and implementation boundaries

Tactord is a development-stage prototype. Robinhood Chain is the intended settlement environment. There is no deployed financial protocol, hosted MCP service, live transaction execution, custody, or audited smart contract in the current implementation.

Do not use the reference model as a production financial execution service. Report potential security issues privately in accordance with the [security policy](https://github.com/tactordagents/Tactord/blob/main/SECURITY.md). Never include private keys or credentials in public issues.

## Contributing

Contributions to reproducible examples, allocation edge cases, technical specifications and documentation are welcome. Open a focused issue or pull request in the relevant repository, run its test suite, and describe the scope and limitations of changes.

See the [contribution guide](https://github.com/tactordagents/Tactord/blob/main/CONTRIBUTING.md) and repository changelogs for development history. The code repositories use MIT licensing; the original frontend template attribution is retained in the [website repository](https://github.com/tactordagents/Tactord#credits-and-license).

---

<p align="center"><strong>Order in Every Action.</strong></p>
<p align="center"><a href="https://tactord.com">tactord.com</a> &nbsp;·&nbsp; <a href="https://x.com/TactordAgents">@TactordAgents</a></p>
