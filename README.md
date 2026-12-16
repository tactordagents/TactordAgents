<p align="center"><img src="https://raw.githubusercontent.com/tactordagents/Tactord/main/public/tactord.svg" width="72" alt="Tactord"></p>
<h1 align="center">TACTORD</h1>
<p align="center">Order in Every Action.</p>
<p align="center"><a href="https://tactord.com">Website</a> &nbsp;·&nbsp; <a href="https://x.com/TactordAgents">X</a> &nbsp;·&nbsp; <a href="https://github.com/tactordagents/spec">Specifications</a></p>

---

### Coordinated Resource Execution

Tactord explores coordination infrastructure for autonomous financial agents. Its reference CRE engine computes deterministic resource allocations, capacity constraints and deferred requests from a finite shared budget.

```mermaid
flowchart TD
    Agent[AI agent host] --> MCP[MCP server]
    Developer[Developer application] --> SDK[SDK]
    Web[Web workspace] --> SDK
    MCP --> SDK
    SDK --> Core[CRE core]
```

### Repositories

| Repository | Responsibility | Verification |
| --- | --- | --- |
| [Tactord](https://github.com/tactordagents/Tactord) | Website and interactive workspace | [![CI](https://github.com/tactordagents/Tactord/actions/workflows/deploy-pages.yml/badge.svg?branch=main)](https://github.com/tactordagents/Tactord/actions/workflows/deploy-pages.yml) |
| [core](https://github.com/tactordagents/core) | Deterministic allocation primitives | [![CI](https://github.com/tactordagents/core/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/core/actions/workflows/test.yml) |
| [sdk](https://github.com/tactordagents/sdk) | Developer API and TypeScript declarations | [![CI](https://github.com/tactordagents/sdk/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/sdk/actions/workflows/test.yml) |
| [mcp](https://github.com/tactordagents/mcp) | Five local tools for agent hosts | [![CI](https://github.com/tactordagents/mcp/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/mcp/actions/workflows/test.yml) |
| [contracts](https://github.com/tactordagents/contracts) | Pure Solidity allocation reference | [![CI](https://github.com/tactordagents/contracts/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/contracts/actions/workflows/test.yml) |
| [spec](https://github.com/tactordagents/spec) | CRE semantics and future design proposals | [Read specification](https://github.com/tactordagents/spec/blob/main/specs/CRE-001.md) |
| [examples](https://github.com/tactordagents/examples) | Runnable SDK examples | [![CI](https://github.com/tactordagents/examples/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tactordagents/examples/actions/workflows/test.yml) |

### Start building

- Explore the interactive workspace at [tactord.com](https://tactord.com).
- Run the [local SDK example](https://github.com/tactordagents/examples).
- Connect a compatible agent host using the [MCP stdio server](https://github.com/tactordagents/mcp).
- Read the [allocation semantics](https://github.com/tactordagents/spec/blob/main/specs/CRE-001.md).

### Implementation boundaries

The website, SDK and MCP use the shared local CRE model. The Solidity repository contains a separate pure reference calculation. Robinhood Chain is the intended settlement environment, not a deployed integration. Persistent reservations, authenticated intents and real transaction execution remain future work. No packages are published to npm and no hosted MCP endpoint or audited contracts are claimed.

Open development. Reproducible examples. Explicit implementation boundaries.
