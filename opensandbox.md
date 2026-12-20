# OpenSandbox

[All reports](https://github.com/teavamc/engineering-notes/wiki)

OpenSandbox is an Apache-2.0, self-hostable execution layer for AI agents. The harness decides what to do; OpenSandbox provides an isolated environment where the agent can run commands, work with files, or operate a browser. It exposes a shared lifecycle API across Docker, Kubernetes, and its Fast Sandbox microVM backend. [Architecture](https://open-sandbox.ai/architecture/)

[Upstream repository](https://github.com/opensandbox-group/OpenSandbox) · [Project docs](https://open-sandbox.ai/)

## Origins and maintenance

Alibaba created and open-sourced OpenSandbox, then contributed it to the Linux Foundation’s Agentic AI Foundation (AAIF) in October 2026. The project publishes its governance rules, names a technical steering committee and component maintainers, and tracks larger changes through public enhancement proposals. A recent release, 1.3.1, shipped on December 14, 2026. [Foundation announcement](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) · [Maintainers](https://github.com/opensandbox-group/OpenSandbox/blob/main/MAINTAINERS.md) · [Releases](https://github.com/opensandbox-group/OpenSandbox/releases)

## Where it fits

OpenSandbox is a sandbox backend, not an agent framework or a hosted service. Its case for self-hosting is straightforward: teams can run the execution layer on their own infrastructure and integrate it with the harness they already use. That also means taking on the work of operating it. [ByteDance’s DeerFlow](https://github.com/bytedance/deer-flow/blob/main/docs/guide/sandbox.md) documents OpenSandbox as an optional backend alongside alternatives such as E2B. [LangChain’s provider directory](https://github.com/langchain-ai/docs/blob/main/src/oss/python/integrations/providers/all_providers.mdx) also lists a community adapter for Deep Agents. AAIF hosting and downstream integrations are concrete signs of recognition; neither establishes production adoption at scale or market leadership.

## What I’m watching

As agents run longer tasks, the interesting question is less whether a sandbox can start and more whether it can recover, resume, and clean up reliably. OpenSandbox looks like a credible self-hosted option, not a settled industry standard. The evidence I’d watch next is independent production deployments, predictable recovery under load, and lower operational cost. The reports below focus on the lifecycle, snapshot recovery, and CLI behavior behind those questions. [Project roadmap](https://github.com/opensandbox-group/OpenSandbox/blob/main/ROADMAP.md)

## Contribution reports

- 2026-12-18 · [#3928 — A snapshot stayed in Creating after the operation finished](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3928)
- 2026-12-18 · [#3927 — Where an exact Pod annotation disappears in BatchSandbox](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3927)
- 2026-12-18 · [#3926 — Resume finished while the console still disabled Shell](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3926)
- 2026-12-18 · [#3903 — An invalid readiness timeout still sent the resume request](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3903)
- 2026-12-18 · [#3886 — A full update queue gave callers no retry delay](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3886)
- 2026-12-18 · [#3885 — An invalid readiness timeout still sent a resume request](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3885)
- 2026-12-18 · [#3884 — An empty chunked acknowledgement stopped JavaScript resume](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3884)
- 2026-12-18 · [#3883 — A sub-millisecond endpoint lookup waited behind unrelated work](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3883)
- 2026-12-18 · [#3882 — Interrupting a Kotlin drain removed two IDs without a DELETE](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3882)
- 2026-12-18 · [#3881 — Graceful shutdown dropped a reaped sandbox before deletion](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3881)
- 2026-12-18 · [#3880 — A Kotlin retry outlived its wake deadline](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3880)
- 2026-12-18 · [#3879 — A valid Resuming filter failed to compile in Kotlin and Java](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3879)
- 2026-12-15 · [#3758 — Graceful shutdown could leave a sandbox running after shrink](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3758)
- 2026-12-15 · [#3753 — A cancelled cleanup left an empty pool and a live record](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3753)
- 2026-12-15 · [#3752 — A sandbox state the CLI could display but could not filter](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3752)
- 2026-12-15 · [#3751 — A metrics warning broke JSON lines and quietly changed a YAML sample](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3751)
- 2026-12-15 · [#3730 — Why the snapshot repository only imported in a warm interpreter · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3730)
- 2026-12-15 · [#3729 — A third request after the wake deadline · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3729)
- 2026-12-15 · [#3728 — A committed snapshot that stayed in Creating · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3728)
- 2026-12-15 · [#3726 — When a database lock turns a ready snapshot into a failed one · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3726)
