# Open Source Contributions

How the bug showed up, what changed, and how I checked the fix.

[Source repository](https://github.com/teavamc/bugfix-reports)

## [DeerFlow](https://github.com/teavamc/engineering-notes/wiki/deer-flow)

[Upstream repository](https://github.com/bytedance/deer-flow)

- 2026-12-15 · [#9348 — Why a completed batch ran the status tool twice](https://github.com/teavamc/engineering-notes/wiki/deer-flow-PR-9348)
- 2026-12-15 · [#9346 — A worker poll decided which subagents a manual retry restarted](https://github.com/teavamc/engineering-notes/wiki/deer-flow-PR-9342)
- 2026-12-15 · [#9345 — An old assistant reply kept a goal loop running](https://github.com/teavamc/engineering-notes/wiki/deer-flow-PR-9341)

## [Deep Agents](https://github.com/teavamc/bugfix-reports/wiki/deepagents)

An agent SDK with tools for searching, reading and editing files across storage backends.

[Upstream repository](https://github.com/langchain-ai/deepagents)

- 2026-12-15 · [How a failed read erased earlier conversation history](https://github.com/teavamc/bugfix-reports/wiki/deepagents-history-read-failure) · Local verification
- 2026-12-15 · [A one-digit edit breaks a UTF-16LE upload](https://github.com/teavamc/bugfix-reports/wiki/deepagents-state-nul-upload) · Local verification

## [Apache Dubbo](https://github.com/teavamc/bugfix-reports/wiki/dubbo)

An RPC framework for building and running Java microservices.

[Upstream repository](https://github.com/apache/dubbo)

- 2026-12-15 · [#16721 — When a successful Triple request lost its trace](https://github.com/teavamc/bugfix-reports/wiki/dubbo-PR-16721)
- 2026-12-15 · [#16716 — When one failed registry export breaks another registry's listener](https://github.com/teavamc/bugfix-reports/wiki/dubbo-PR-16716)

## [OpenSandbox](https://github.com/teavamc/bugfix-reports/wiki/opensandbox)

A runtime for running AI agent code in isolated environments.

[Upstream repository](https://github.com/opensandbox-group/OpenSandbox)

- 2026-12-15 · [#3758 — Graceful shutdown could leave a sandbox running after shrink](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3758)
- 2026-12-15 · [#3753 — A cancelled cleanup left an empty pool and a live record](https://github.com/teavamc/bugfix-reports/wiki/opensandbox-PR-3753)
- 2026-12-15 · [#3752 — A sandbox state the CLI could display but could not filter](https://github.com/teavamc/bugfix-reports/wiki/opensandbox-PR-3752)
- 2026-12-15 · [#3751 — A metrics warning broke JSON lines and quietly changed a YAML sample](https://github.com/teavamc/bugfix-reports/wiki/opensandbox-PR-3751)
- 2026-12-15 · [#3730 — Why the snapshot repository only imported in a warm interpreter · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3730)
- 2026-12-15 · [#3729 — A third request after the wake deadline · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3729)
- 2026-12-15 · [#3728 — A committed snapshot that stayed in Creating · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3728)
- 2026-12-15 · [#3726 — When a database lock turns a ready snapshot into a failed one · Merged](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3726)

## [Spring AI](https://github.com/teavamc/engineering-notes/wiki/spring-ai)

A Java framework for building applications with AI models and tools.

[Upstream repository](https://github.com/spring-projects/spring-ai)

- 2026-12-15 · [#7628 — Two subscribers saw the right chunks and the wrong final answers](https://github.com/teavamc/engineering-notes/wiki/spring-ai-PR-7628)
- 2026-12-15 · [#7627 — A denied booking used up the weather lookup budget](https://github.com/teavamc/engineering-notes/wiki/spring-ai-PR-7627)
- 2026-12-15 · [#7626 — A paused tool call lost its payload on the way to memory](https://github.com/teavamc/engineering-notes/wiki/spring-ai-PR-7626)
- 2026-12-15 · [#7625 — Why the model never saw a tool call limit error](https://github.com/teavamc/engineering-notes/wiki/spring-ai-PR-7625)
- 2026-12-15 · [#7624 — How adding a request tag erased a tool error flag and its image](https://github.com/teavamc/engineering-notes/wiki/spring-ai-PR-7624)
