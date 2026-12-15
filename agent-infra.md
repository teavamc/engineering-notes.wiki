# Agent Infra

Notes on how agents discover tools, run tasks, and keep a working environment across requests.

## Engineering notes

- [Snapshot Recovery and Retry Eligibility in OpenSandbox](https://github.com/teavamc/engineering-notes/wiki/opensandbox-snapshot-recovery) — How a failed SQLite write could exclude a snapshot from every later scan, with regression tests for two merged fixes.
- [OpenSandbox Architecture and Internals](https://github.com/teavamc/engineering-notes/wiki/agent-infra-opensandbox) — Tracing a Java request through Kubernetes and execd, then comparing sandbox tools with harness delegation in Spring AI.
- [Building LocalMCP with Java Reflection and Spring AI](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp) — How I exposed Spring beans as tools and what changed when a second harness needed to call them.

[All research notes](https://github.com/teavamc/engineering-notes/wiki/Research-Notes)
