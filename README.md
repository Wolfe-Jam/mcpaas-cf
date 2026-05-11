<!-- faf: mcpaas-cf-about | markdown | doc | Public About Repo for MCPaaS — the post-MCP platform on Cloudflare Workers. Source code is private (faf-mcpaas). -->
<!-- faf: doc=readme | canonical=project.faf | family=FAF | private_source=Wolfe-Jam/faf-mcpaas -->

# MCPaaS

[![FAF](https://mcpaas.live/badge/Wolfe-Jam/mcpaas-cf.svg)](https://builder.faf.one)
[![IANA Registered](https://img.shields.io/badge/IANA-application%2Fvnd.faf%2Byaml-blue)](https://www.iana.org/assignments/media-types/application/vnd.faf+yaml)
[![MCP Registry](https://img.shields.io/badge/MCP-%232759-green)](https://github.com/modelcontextprotocol/servers/pull/2759)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-orange)](LICENSE)

**The Endpoint for Context.**

MCP as a Service — persistent AI context served from 300+ Cloudflare edges. No install. No API keys. Just connect.

```
https://mcpaas.live/mcp
```

---

## Public About Repo

This repository is the **public About Repo** for MCPaaS — the post-MCP platform built by [@wolfejam](https://github.com/Wolfe-Jam).

**The source code is intentionally private** (at `Wolfe-Jam/faf-mcpaas`). What lives here:

| What's here | What's not |
|---|---|
| `README.md` — public-facing description | Source code |
| `project.faf` — IANA-registered AI context (scored at [builder.faf.one](https://builder.faf.one)) | Worker code |
| `LICENSE` — terms for public-facing artifacts | KV bindings / secrets |
| Architecture overview + integration docs | Authentication internals |
| Live endpoint references | Implementation details |

This follows the **private source / public about** pattern that Claude Code, many production SaaS platforms, and FAF's own infrastructure use: ship a public-facing surface so the world can describe, integrate with, and earn FAF badges for the project — without exposing the engine room.

---

## What MCPaaS does

- **MCP at the edge** — `mcpaas.live/mcp` is a JSON-RPC MCP endpoint that responds in <50ms from any of Cloudflare's 300+ edge locations.
- **Zig-WASM scoring** — 2.7 KB WASM module scores FAF context at line-of-sight speed.
- **Namepoints** — claim a handle at `mcpaas.live/<handle>` and host your FAF context there.
- **Souls (FAFMemory)** — durable AI context, addressable by URL, served via KV at edge.
- **Badge + OG endpoints** — `mcpaas.live/badge/<owner>/<repo>` and `mcpaas.live/og/<owner>/<repo>` for any GitHub repo's FAF score (this badge above scores THIS repo).
- **The Endpoint for Context** — every AI tool can ask MCPaaS for the right context, in the right shape, in the right place.

---

## Try it

```bash
# Score any GitHub repo via the badge endpoint
curl https://mcpaas.live/badge/Wolfe-Jam/faf-cli.svg

# Or score your own repo at the builder
open https://builder.faf.one
```

---

## Links

- **Live:** [mcpaas.live](https://mcpaas.live)
- **Builder:** [builder.faf.one](https://builder.faf.one) — score your repo's AI-readiness
- **Brand:** [faf.one](https://faf.one) — the FAF Family
- **Standard:** [IANA application/vnd.faf+yaml](https://www.iana.org/assignments/media-types/application/vnd.faf+yaml)
- **MCP Registry:** [#2759](https://github.com/modelcontextprotocol/servers/pull/2759)

---

## License

Apache 2.0 — for the public-facing artifacts in this repo. Source code (private) is separately licensed.

**FAF defines. MD instructs. AI codes.**

*format | driven 🏎️⚡️*
