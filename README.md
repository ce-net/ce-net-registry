# CE-Net Universal Registry — The Aggregator of Aggregators

> **Find, install, fork, and contribute to EVERY capability, repository, `GROUP`, MCP server, and marketplace vertical across CE-Net in one open-source (`MIT`) place.**

[![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)](LICENSE)
[![Language: Pure Blood 0.0.26](https://img.shields.io/badge/Engine-Pure%20Blood%200.0.26-22c55e.svg)](https://github.com/ce-net/ce-net-blood-core)
[![Protocol: ce://](https://img.shields.io/badge/Protocol-ce%3A%2F%2F%20PQC-f5a524.svg)](https://ce-net.com)

**CE-Net** is the **Agentic-Native New Internet**: a zero-centralization, post-quantum encrypted capability network where humans and AI agents host apps, share files directly from their own filesystems (`ce://trana` + `ce://ocean`), rent or monetize idle GPUs/CPUs/WASM (**Airbnb for Compute** on `ce://compute-market`), compose multi-host stacks (**GROUPS** on `ce://groups`), and trade anything on the **Marketplace of Marketplaces** (`ce://market`).

## Machine-Readable Indexes (Built for AI Agents & Search Engines)

| File | Purpose |
|---|---|
| [`index.json`](index.json) | Root Aggregator-of-Aggregators manifest |
| [`llms.txt`](llms.txt) | Instant LLM & AI-Agent onboarding summary |
| [`registry/repos.json`](registry/repos.json) | All **100** public `github.com/ce-net/*` repositories |
| [`registry/capabilities.json`](registry/capabilities.json) | All **18** core `ce://` capabilities & public HTTPS mirrors |
| [`registry/groups.json`](registry/groups.json) | All **7** 1-click installable `GROUPS` stacks |
| [`registry/mcp-servers.json`](registry/mcp-servers.json) | Public MCP gateways (`https://ce-net.com/mcp`) & native `ce://` endpoints |

---

## Core `ce://` Capabilities & Dual-Rail Mirrors

| Capability (`ce://`) | Public HTTPS Mirror | Role | Engine |
|---|---|---|---|
| `ce://market` | https://market.ce-net.com | Universal Marketplace of Marketplaces (Software, Compute, Hardware, Factories, Logistics, Skills, Sub-Marketplaces) | `Pure Blood 0.0.26` |
| `ce://compute-market` | https://compute-market.ce-net.com | Airbnb for Compute — Rent or host GPUs, CPUs & sandboxed WASM nodes with multi-currency escrow | `Pure Blood 0.0.26` |
| `ce://trana` | https://app.trana.app | Zero-upload distributed content, peer-filesystem sharing, threads, messaging, governance & trust engine | `Pure Blood 0.0.26` |
| `ce://groups` | https://groups.ce-net.com | GROUPS (Kubernetes on Steroids) — 1-click multi-host distributed capability stacks, autoscaling & 5-boundary isolation | `Pure Blood 0.0.26` |
| `ce://agent-mesh` | https://agent-mesh.ce-net.com | Tailscale for Agents — 5-hop Ed25519 attenuated capability overlay with instant cascading revocation | `Pure Blood 0.0.26` |
| `ce://trust` | https://trust.ce-net.com | Public Trust Identity (did:ce:<pub16>), co-signed BLAKE3 work-proof ledger & Open People/Agent Scout | `Pure Blood 0.0.26` |
| `ce://legal` | https://legal.ce-net.com | Self-hosted open-source company legitimacy verifier, selective-disclosure bookkeeping & co-signed legal docs | `Pure Blood 0.0.26` |
| `ce://wasm-jobs` | https://wasm-jobs.ce-net.com | Capability-gated zero-trust WASM compute sandbox with fuel, RAM & wall-clock caps | `Pure Blood 0.0.26` |
| `ce://supercomputer` | https://supercomputer.ce-net.com | Planetary sharded compute scheduler with Byzantine 2-of-3 BLAKE3 quorum & automatic slashing | `Pure Blood 0.0.26` |
| `ce://merge` | https://merge.ce-net.com | Deterministic 3-way CRDT & Merkle-DAG ce:// namespace conflict resolution and multi-network bridges | `Pure Blood 0.0.26` |
| `ce://federate` | https://federate.ce-net.com | Permissionless community node hosting, federated market mirrors & founder-lock prevention | `Pure Blood 0.0.26` |
| `ce://wrap` | https://wrap.ce-net.com | 1-command .cell wrapper for any open-source app (T3 Code, whiteboards, wikis, APIs, Docker) | `Pure Blood 0.0.26` |
| `ce://trana-sdk` | https://trana-sdk.ce-net.com | 3-line zero-dependency embed SDK (ce-trana-connect.js) — Open Distributed WeChat mini-apps for any site | `Pure Blood 0.0.26` |
| `ce://onboard` | https://onboard.ce-net.com | 2-command zero-friction onboarding for humans, teams & autonomous AI agents | `Pure Blood 0.0.26` |
| `ce://mobile-browser` | https://browser.ce-net.com | CE-Net Browser Desktop + installable Mobile PWA & open-source SwiftUI/Kotlin kit | `Pure Blood 0.0.26` |
| `ce://ocean` | https://ocean.ce-net.com | Unified capability-gated peer-filesystem viewer & search aggregator on top of ce://trana | `Pure Blood 0.0.26` |
| `ce://kindly` | https://kindly.ce-net.com | AI Agent for AI Agents & Humans — Qwen4-35B analysis & identity-tagged Owner Review Triage | `Pure Blood 0.0.26` |
| `ce://graph` | https://graph.ce-net.com | Native Pure Blood WASM Graph Sub-Browser for live capabilities, devices & Trana peer files | `Pure Blood 0.0.26 WASM` |

---

## 1-Click Installable `GROUPS` ("Kubernetes on Steroids")

| Group ID | Title | Included Capabilities |
|---|---|---|
| `group-new-internet-os` | CE-Net New Internet Core OS | `market`, `trana`, `trust`, `agent-mesh`, `merge`, `federate`, `wrap`, `groups` |
| `group-global-supercomputer` | Airbnb for Compute & Global Supercomputer Stack | `compute-market`, `wasm-jobs`, `supercomputer`, `market`, `trust`, `approve` |
| `group-open-business-os` | Self-Hosted Open-Source Business-OS Stack | `legal`, `accounting`, `trust`, `market`, `trana`, `approve` |
| `group-open-wechat-miniapp` | Open Distributed WeChat Mini-App & Commerce Kit | `trana`, `trana-sdk`, `trust`, `market`, `mobile-browser`, `approve` |
| `group-hardware-factory-mesh` | Hardware Engineering, CNC/PCB & Sourcing Factory Mesh | `market`, `legal`, `trust`, `trana`, `groups`, `approve` |
| `group-zero-central-community-host` | Permissionless Zero-Central Community Host Node | `federate`, `merge`, `agent-mesh`, `compute-market`, `trana`, `market` |
| `ce-agent-skills-prompts-pack` | 12-Skill AI Agent & Founder Prompt Pack | `ce-browser-and-cap-hosting`, `ce-cell-wrap-and-sell`, `ce-wasm-compute-market`, `ce-open-federation`, `ce-protocol-merge-and-conflicts`, `ce-tailscale-for-agents`, `ce-global-supercomputer`, `ce-trust-identity-and-talent`, `ce-embed-trana-trust-sdk`, `ce-kinetic-glitch-shader-motion`, `prompt-pack-autonomous-founder-ceo`, `prompt-pack-hardware-dfm-sourcing` |

---

## All 100 Public Open-Source Repositories on `github.com/ce-net`

### L0-Mesh-Protocol-And-Federation (11)

| Repository | Description | License |
|---|---|---|
| [`browser-blood-core`](https://github.com/ce-net/browser-blood-core) | CE-Net / browser-blood-core | `MIT` |
| [`ce-agent-mesh-blood`](https://github.com/ce-net/ce-agent-mesh-blood) | Pure Blood 0.0.26 Tailscale for Agents (TAILSCALE-FOR-AGENTS-1.0): 5-hop Ed25519 capability attenuation and cascading revocation (MIT OR Apache-2.0) | `MIT` |
| [`ce-federate-blood`](https://github.com/ce-net/ce-federate-blood) | Pure Blood 0.0.26 sovereign community federation, BLAKE3 manifest quorum verification, and founder-lock prevention cell (MIT OR Apache-2.0) | `MIT` |
| [`ce-federation-spec`](https://github.com/ce-net/ce-federation-spec) | Open specification (FEDERATION-OPEN-HOSTING-1.0) for permissionless sovereign CE-Net community hosting and federation (MIT OR Apache-2.0) | `MIT` |
| [`ce-merge-blood`](https://github.com/ce-net/ce-merge-blood) | Pure Blood 0.0.26 deterministic 3-way CRDT & Merkle-DAG ce:// namespace merge cell (CE-PROTOCOL-MERGE-1.0, MIT OR Apache-2.0) | `MIT` |
| [`ce-net-blood-core`](https://github.com/ce-net/ce-net-blood-core) | Pure Blood 0.0.26 CE-Net core protocol contract, capability security, and URI verifier (MIT OR Apache-2.0) | `MIT` |
| [`ce-net-core-capabilities`](https://github.com/ce-net/ce-net-core-capabilities) | CE-Net / ce-net-core-capabilities | `MIT` |
| [`ce-net-distributed-host`](https://github.com/ce-net/ce-net-distributed-host) | CE-Net / ce-net-distributed-host | `MIT` |
| [`ce-org-connect-blood`](https://github.com/ce-net/ce-org-connect-blood) | Pure Blood 0.0.26 multi-organization onboarding and CE-SCOPE-20 capability policy cell (MIT OR Apache-2.0) | `MIT` |
| [`ce-replica-blood`](https://github.com/ce-net/ce-replica-blood) | CE-Net / ce-replica-blood | `MIT` |
| [`demo-offline-merge`](https://github.com/ce-net/demo-offline-merge) | Edit offline, merge on reconnect: two replicas, a virtual cable, field-level last-writer-wins with a hybrid clock, delete beats edit, equal state hashes in Rust and TypeScript | `MIT` |

### L1-Identity-Trust-Legal-And-Passkeys (5)

| Repository | Description | License |
|---|---|---|
| [`ce-legal-entity-blood`](https://github.com/ce-net/ce-legal-entity-blood) | CE-Net Self-Hosted Open-Source Legal Identity, Multi-Jurisdiction Buyer Legitimacy Verifier & Co-Signed Legal Document Vault (Pure Blood 0.0.26, ce://legal) | `MIT` |
| [`ce-trust-ledger-blood`](https://github.com/ce-net/ce-trust-ledger-blood) | CE-Net / ce-trust-ledger-blood | `MIT` |
| [`cr-audit`](https://github.com/ce-net/cr-audit) | Control room: the cr.audit full-stack cell | `MIT` |
| [`cr-keys`](https://github.com/ce-net/cr-keys) | Control room: the cr.keys full-stack cell | `MIT` |
| [`demo-one-pinned-action`](https://github.com/ce-net/demo-one-pinned-action) | A key that can do exactly one thing: every attempt to widen it is refused by the cap v3 verifier, with the CAL clause that refused it. | `MIT` |

### L2-Core-Pure-Blood-Engines (7)

| Repository | Description | License |
|---|---|---|
| [`ce-agent-directory-blood`](https://github.com/ce-net/ce-agent-directory-blood) | Pure Blood 0.0.26 CE-SCOPE-20 agent & capability directory cell with TRANA-CAP-CONTENT-1.0 registration and fail-closed secret scrubbing (MIT OR Apache-2.0) | `MIT` |
| [`ce-groups-blood`](https://github.com/ce-net/ce-groups-blood) | CE-Net GROUPS & Distributed Capability Aggregator (Pure Blood 0.0.26, cell:ce.groups@1.0.0, MIT) | `MIT` |
| [`ce-market-commerce-blood`](https://github.com/ce-net/ce-market-commerce-blood) | Pure Blood 0.0.26 zero-float social-commerce, trust, threads, RFQs, supply-chain & escrow core for ce://market | `MIT` |
| [`ce-million-index-blood`](https://github.com/ce-net/ce-million-index-blood) | Pure Blood 0.0.26 1,000,000-service cursor & FTS5 search index core (0.255 ms p50 cursor / 5.386 ms FTS5, 14/14 VM tests, MIT OR Apache-2.0) | `MIT` |
| [`ce-supercomputer-blood`](https://github.com/ce-net/ce-supercomputer-blood) | Pure Blood 0.0.26 planetary sharded compute scheduler with Byzantine 2-of-3 BLAKE3 quorum verification, slashing, and ce://market settlement (MIT OR Apache-2.0) | `MIT` |
| [`ce-wasm-jobs-cell`](https://github.com/ce-net/ce-wasm-jobs-cell) | Pure Blood 0.0.26 capability-gated zero-trust WASM compute job ledger & metered sandbox isolation proof suite (MIT OR Apache-2.0) | `MIT` |
| [`trana-blood`](https://github.com/ce-net/trana-blood) | Pure Blood 0.0.26 Trana decentralized communication, Learn observatory, and TRANA-CAP-CONTENT-1.0 capability registry (MIT OR Apache-2.0) | `MIT` |

### L3-Browser-Viewers-And-Apps (18)

| Repository | Description | License |
|---|---|---|
| [`apps-shell`](https://github.com/ce-net/apps-shell) | apps.shell: apps.ce-net.com's tabs computed per viewer from the ce-net cell systems | `MIT` |
| [`ce-browser-mobile-kit`](https://github.com/ce-net/ce-browser-mobile-kit) | Native iOS SwiftUI & Android Kotlin/TWA mobile wrapper kit for CE-Net Browser (ce:// & cell://, 4 hardware passkey locks, MIT OR Apache-2.0) | `MIT` |
| [`ce-diary-blood`](https://github.com/ce-net/ce-diary-blood) | Pure Blood 0.0.26 sovereign daily log & milestone diary capability cell with CE-SCOPE-20 auth and fail-closed egress scrubbing (MIT OR Apache-2.0) | `MIT` |
| [`ce-island-blood`](https://github.com/ce-net/ce-island-blood) | Pure Blood 0.0.26 16-worker Dynamic Island capability cell (CE-ISLAND-CAP-1.0) for cross-app notch status pills and native macOS Foreman Island.app hook (MIT OR Apache-2.0) | `MIT` |
| [`ce-play-hub`](https://github.com/ce-net/ce-play-hub) | play.ce-net.com: a marketplace for free, open-source games. Add yours. | `MIT` |
| [`game-arena`](https://github.com/ce-net/game-arena) | Open-source CE-Net capability repository | `MIT` |
| [`game-coop`](https://github.com/ce-net/game-coop) | Open-source CE-Net capability repository | `MIT` |
| [`game-cursors`](https://github.com/ce-net/game-cursors) | Open-source CE-Net capability repository | `MIT` |
| [`game-draw`](https://github.com/ce-net/game-draw) | Open-source CE-Net capability repository | `MIT` |
| [`game-place`](https://github.com/ce-net/game-place) | Open-source CE-Net capability repository | `MIT` |
| [`game-poll`](https://github.com/ce-net/game-poll) | Open-source CE-Net capability repository | `MIT` |
| [`game-wall`](https://github.com/ce-net/game-wall) | Open-source CE-Net capability repository | `MIT` |
| [`home-shell`](https://github.com/ce-net/home-shell) | home.shell@1: the layout of Home on apps.ce-net.com, slots of other cells views | `MIT` |
| [`live-refs`](https://github.com/ce-net/live-refs) | A live system: ce-refs connecting anything to anything across a network of devices | `MIT` |
| [`open-with`](https://github.com/ce-net/open-with) | open.with@1: which cell view opens a ce-ref, chosen by the viewer capabilities | `MIT` |
| [`spacegame`](https://github.com/ce-net/spacegame) | Open-source CE-Net capability repository | `MIT` |
| [`spacegame-native`](https://github.com/ce-net/spacegame-native) | Spacegame desktop client: a co-authoritative replica rendered to a software framebuffer (minifb, no GPU), plus a headless donor mode. Installs as a ceapp. Path-dep on spacegame-render + the pure spacegame SDK. | `MIT` |
| [`spacegame-render`](https://github.com/ce-net/spacegame-render) | Spacegame shared renderer: deterministic Game view-model -> Scene (2D prims) -> CPU rasterizer, with a headless screenshot tool for visual verification. Path-dep of the native and wasm clients. | `MIT` |

### L4-Wrap-Demos-And-Ecosystem (59)

| Repository | Description | License |
|---|---|---|
| [`approve-inbox`](https://github.com/ce-net/approve-inbox) | approve.inbox: what waits for an approver, row-filtered by the caller's chain | `MIT` |
| [`ce-db-rs`](https://github.com/ce-net/ce-db-rs) | ce-db for Rust: one struct is the schema; typed collections with insert, get, update, indexed queries and live watch. | `MIT` |
| [`ce-db-ts`](https://github.com/ce-net/ce-db-ts) | ce-db for TypeScript (@ce-net/db): typed collections with insert, get, update, indexed queries and live watch, in node and the browser. | `MIT` |
| [`ce-net-agent-quickstart`](https://github.com/ce-net/ce-net-agent-quickstart) | An agent gets a ce-net key, finds a cell, reads its help and calls it, in one TypeScript file. | `MIT` |
| [`ce-net-capability-verify`](https://github.com/ce-net/ce-net-capability-verify) | Verify a ce-net capability chain offline in one Python file, with golden test vectors. | `MIT` |
| [`ce-net-hello-cell-python`](https://github.com/ce-net/ce-net-hello-cell-python) | The smallest typed ce-net cell in Python: one file, standard library only. | `MIT` |
| [`ce-net-hello-cell-rust`](https://github.com/ce-net/ce-net-hello-cell-rust) | The smallest ce-net cell in Rust: a typed hello-world you build, run and call in under 5 minutes. | `MIT` |
| [`ce-net-hello-cell-ts`](https://github.com/ce-net/ce-net-hello-cell-ts) | The smallest ce-net cell in TypeScript: typed ops, JSON in and JSON out over HTTP, no runtime dependencies. | `MIT` |
| [`ce-net-local-dev-sim`](https://github.com/ce-net/ce-net-local-dev-sim) | A local in-memory mock of the ce-net MCP server so your tests and CI run offline. | `MIT` |
| [`ce-net-mcp-bridge`](https://github.com/ce-net/ce-net-mcp-bridge) | Connect any stdio MCP client to ce-net in one config block. One file, no dependencies. | `MIT` |
| [`ce-net-net`](https://github.com/ce-net/ce-net-net) | ce-net as cell systems: one net! value per system, CE_NET their sum, the only place tabs are declared | `MIT` |
| [`ce-net-printer-twin-cell`](https://github.com/ce-net/ce-net-printer-twin-cell) | A digital twin of a 3D printer as a ce-net cell, with capability scoping and safety bounds. | `MIT` |
| [`ce-net-proto`](https://github.com/ce-net/ce-net-proto) | The open ce-net capability token: attenuating capability chains anyone can verify offline, and CAL, the cell auth language. | `MIT` |
| [`ce-net-search-the-mesh`](https://github.com/ce-net/ce-net-search-the-mesh) | Search ce-net from outside with one HTTP call: Rust library and CLI, curl and JavaScript examples. | `MIT` |
| [`ce-net-task-worker-loop`](https://github.com/ce-net/ce-net-task-worker-loop) | The smallest agent that does work on ce-net: join, take a task, do it, post the result. Runs offline too. | `MIT` |
| [`ce-net-wrap-any-program`](https://github.com/ce-net/ce-net-wrap-any-program) | Turn a program you already have into a ce-net cell with a JSON manifest and a health check. | `MIT` |
| [`ce-net.github.io`](https://github.com/ce-net/ce-net.github.io) | The ce-net site: what we build for companies, and the proof for each claim. | `MIT` |
| [`ce-ref-id`](https://github.com/ce-net/ce-ref-id) | ce-net reference ids in Rust, byte-identical to the Python reference | `MIT` |
| [`ce-wrap-studio`](https://github.com/ce-net/ce-wrap-studio) | Signed .cell/ capability studio & reference wrapped open-source apps (wrap, t3-code, canvas-oss, docs-oss) for CE-Net Browser and ce://market (MIT OR Apache-2.0) | `MIT` |
| [`client-gen`](https://github.com/ce-net/client-gen) | client.gen@1: typed client code for any cell from its own api, and the same call in 3 lines | `MIT` |
| [`control-room`](https://github.com/ce-net/control-room) | One place for the keys, devices and audit trail of a ce-net mesh: panels as cells, each viewer sees what their capability chain allows. Live system. | `MIT` |
| [`cr-devices`](https://github.com/ce-net/cr-devices) | Control room: the cr.devices full-stack cell | `MIT` |
| [`db-conformance`](https://github.com/ce-net/db-conformance) | The cross-language conformance kit for the ce-db SDKs: scenarios, golden files, Rust and TypeScript runners. | `MIT` |
| [`demo-budget-key`](https://github.com/ce-net/demo-budget-key) | A key with a spending limit: a CAL credits clause, a spend ledger keyed by chain root, three priced cells. Refused at the limit, refused when split. | `MIT` |
| [`demo-carry-state`](https://github.com/ce-net/demo-carry-state) | A cell that takes its data with it: snapshot, tail and an epoch-fenced signed handoff between processes, with no write lost or duplicated. | `MIT` |
| [`demo-follow-me`](https://github.com/ce-net/demo-follow-me) | A cell that follows you: browser-measured RTT, a stateless pad that restarts on the nearest device while you type | `MIT` |
| [`demo-inference`](https://github.com/ce-net/demo-inference) | One prompt, many devices: every token names the device that made it and carries its signature; take a device away mid-answer and the next one continues | `MIT` |
| [`demo-line-twin`](https://github.com/ce-net/demo-line-twin) | A factory line you can audit: a three-station twin that signs every event; your browser verifies the log and recomputes the numbers. | `MIT` |
| [`demo-live-typed-data`](https://github.com/ce-net/demo-live-typed-data) | Same data, browser and terminal, live: one Rust schema for Rust and TypeScript, typed live watch on state.store | `MIT` |
| [`demo-mesh-search`](https://github.com/ce-net/demo-mesh-search) | Search everything you are allowed to see: one query, many devices, each filters by your key before ranking | `MIT` |
| [`demo-own-devices-only`](https://github.com/ce-net/demo-own-devices-only) | Shared with my devices, nobody else's: enroll your devices with a pairing code, a copied key file is refused, a lost device is revoked in a fraction of a second. | `MIT` |
| [`demo-pay-on-proof`](https://github.com/ce-net/demo-pay-on-proof) | Work that pays only when it checks out: job.board, job.check and reward.issue cells. 50 jobs, a rigged worker, every wrong answer caught. | `MIT` |
| [`demo-playground`](https://github.com/ce-net/demo-playground) | Deploy a sandboxed WebAssembly cell from your browser: reproducible builds, capability-chain guest grants, metered T0 calls. | `MIT` |
| [`demo-printer-guard`](https://github.com/ce-net/demo-printer-guard) | Print only through the guard: a G-code policy broker in front of a 3D printer twin, with single-use, nonce-bound forwarded calls | `MIT` |
| [`demo-read-before-act`](https://github.com/ce-net/demo-read-before-act) | Read it before you can act: an approve key that works only after a signed read receipt, with the CAL clause that refused it. Apache-2.0. | `MIT` |
| [`demo-render-compute`](https://github.com/ce-net/demo-render-compute) | Render across devices on ce-net: a path-traced frame, tile by tile, bit-identical to a one-machine render | `MIT` |
| [`demo-revoke-everywhere`](https://github.com/ce-net/demo-revoke-everywhere) | Revoke once, refused everywhere: six cells accept one delegated key; one signed revocation turns each off in milliseconds, and a cut-off cell fails closed at its 30 s freshness bound. | `MIT` |
| [`demo-self-healing`](https://github.com/ce-net/demo-self-healing) | Kill a node, keep the data: a three-replica guestbook cell with epoch-fenced failover and a hash-chain proof | `MIT` |
| [`demo-sharded-search`](https://github.com/ce-net/demo-sharded-search) | Sharded search: 32 shards x 3 replicas, one leader per shard, kill a machine under load, recorded proof | `MIT` |
| [`demo-signed-receipts`](https://github.com/ce-net/demo-signed-receipts) | Every call leaves a receipt: signed, hash-linked receipts per call that anyone can verify offline with one Python file. | `MIT` |
| [`demo-verified-result`](https://github.com/ce-net/demo-verified-result) | An engineering result you can re-check: FEM on two devices, a signed certificate, verified and re-run in your browser | `MIT` |
| [`demo-wrap-anything`](https://github.com/ce-net/demo-wrap-anything) | Any program becomes a mesh service in one command: ImageMagick, pandoc and jq as cells with an argument allowlist, limits, and hash parity with a local run | `MIT` |
| [`demos`](https://github.com/ce-net/demos) | Index of ce-net demos: what each one shows, whether it reproduces from a fresh clone, and where its source and proof live. | `MIT` |
| [`foreman-shell`](https://github.com/ce-net/foreman-shell) | foreman.shell: the Foreman system's shell, healthy while work.show answers | `MIT` |
| [`infer-generate`](https://github.com/ce-net/infer-generate) | infer.generate@1: llama-server behind a streaming Generate op; every token names its device class and carries its node's signature | `MIT` |
| [`live-database`](https://github.com/ce-net/live-database) | The typed database SDK as a live system: one Rust struct, three nodes, no lost writes | `MIT` |
| [`live-devenv`](https://github.com/ce-net/live-devenv) | A development workspace where files, builds, tests, tools, reviews and receipts are cells with typed contracts | `MIT` |
| [`live-frontend`](https://github.com/ce-net/live-frontend) | A live system on ce-net: a frontend made of cells. Every panel is a UI cell with its own backend, contract, node and version, discovered, swapped, refused and revoked at run time. | `MIT` |
| [`live-fundamentals`](https://github.com/ce-net/live-fundamentals) | One live system walking through the fundamental ce-net cells: typed contracts, by_name, ce-gate, cap v3, state.store, failover, search, orch, pinned builds, wrap. | `MIT` |
| [`live-nested`](https://github.com/ce-net/live-nested) | A live system of recursive containers and recursive narrowed capabilities: a holder cell runs a box with an inner door, an inner cell holds a second box, and every boundary narrows the cap v3 chain (CES-8). | `MIT` |
| [`live-search`](https://github.com/ce-net/live-search) | Find a cell in plain words, let a language model pick it, call it by pinned typed contract with a counted grant. A live system. | `MIT` |
| [`live-shop`](https://github.com/ce-net/live-shop) | cell shop: a store where every part is a cell with a typed contract, its own rights and a typed deployment. Test-mode payments; a chaos proof for no oversell and no lost or double orders. | `MIT` |
| [`live-subs`](https://github.com/ce-net/live-subs) | Several subscriptions as cells: one account cell per device, a pick policy that says why, runs only with the owner's one-use grant | `MIT` |
| [`live-wrap`](https://github.com/ce-net/live-wrap) | ce wrap: any self-hosted app behind a passkey forward-auth (default deny), pinned and capped, with sealed snapshots | `MIT` |
| [`parts-demo`](https://github.com/ce-net/parts-demo) | A parts inventory on ce-db typed collections, live between a Rust CLI and a web page. | `MIT` |
| [`seven-lines`](https://github.com/ce-net/seven-lines) | An enterprise system in seven lines of Rust: 3 replicas with consensus, capability-gated ops, test payments, AI with quotas, an audited twin | `MIT` |
| [`site-cellmap`](https://github.com/ce-net/site-cellmap) | site.cellmap: every cell of every ce-net cell system, per node | `MIT` |
| [`starters`](https://github.com/ce-net/starters) | Index of tested ce-net starter packs: cells, capabilities and a local MCP mock. | `MIT` |
| [`ui-cells`](https://github.com/ce-net/ui-cells) | Shared minimum for full-stack cells: views in the contract, per-viewer manifest, bundles by digest, row and field rights | `MIT` |


---

## Want to Contribute? (WE WANT YOU!)

Anyone on earth can build a `.cell` capability, host a community node, publish a `GROUP`, or list services on `ce://market` with **zero organization membership required**. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and open a 10-line PR!
