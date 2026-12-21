# Agent Infra

Notes on how agents discover tools, run tasks, and keep a working environment across requests.

## Engineering notes

- [AgentTeams and AgentScope in practice](https://github.com/teavamc/engineering-notes/wiki/agentteams-agentscope-harness)
- [The joy of getting one Multica comment down to six buffers](https://github.com/teavamc/engineering-notes/wiki/multica-six-buffers)
- [Why PostgreSQL filtered 995,000 rows to read 10,000 Multica messages](https://github.com/teavamc/engineering-notes/wiki/multica-cursor-and-unread) — I followed a chat cursor through a generic plan and counted how often the unread sidebar searched for a comment that could never match.
- [Why a 55,602-byte Multica timeline allocated 15 MB](https://github.com/teavamc/engineering-notes/wiki/multica-timeline) — I doubled the output of 100 agent runs and checked which bytes reached Go before the issue timeline dropped them.
- [How a 43-byte Dubbo reply broke initialize() in the MCP Java SDK](https://github.com/teavamc/engineering-notes/wiki/dubbo-mcp-ack)
- [Dubbo finished 20 tool calls. My HTTP/2 client got zero results.](https://github.com/teavamc/engineering-notes/wiki/dubbo-mcp-http2)
- [Redis had already removed the sandbox ID. My Python code was still waiting.](https://github.com/teavamc/engineering-notes/wiki/opensandbox-redis-cancellation)
- [From LocalMCP to Dubbo: Can a local tool call a remote service?](https://github.com/teavamc/engineering-notes/wiki/dubbo-agent-tools) — I invoke a Spring-injected proxy across two JVMs and ask how much of an existing service an agent can reuse.
- [How one blank line changed a Hermes lesson probe verdict](https://github.com/teavamc/engineering-notes/wiki/hermes-redundant-lessons) — I trace two missing calls and test how a repeated lesson can hide a regression.
- [How a winning Hermes skill broke the next evaluation](https://github.com/teavamc/engineering-notes/wiki/hermes-lesson-probe-writeback) — I replay a winning rewrite and count what two lesson probes actually remove.
- [How does Hermes know a skill got better?](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-evidence) — I save an unchanged skill, watch it escape archival and follow the evidence into a paired evaluation.
- [Hermes changed the skill. Who tells the next turn?](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-visibility) — I follow a saved lesson into a running conversation and test when the model needs a correction.
- [What earns an agent another turn?](https://github.com/teavamc/engineering-notes/wiki/agent-loop-evidence) — How I use open source reviews and experiments to decide when an agent should retry, wait or finish.
- [Why a second batch could not wake the same DeerFlow goal](https://github.com/teavamc/engineering-notes/wiki/deer-flow-second-wake) — I traced a passing assertion to a stranded goal, varied seven checkpoint states and tested how replay differs from a new batch.
- [Why DeerFlow ran the same tool twice after one wake-up](https://github.com/teavamc/engineering-notes/wiki/deer-flow-goal-wakeups) — How a reply from before a batch wait consumed another turn, and how I tested the fix on SQLite and PostgreSQL.
- [Snapshot Recovery and Retry Eligibility in OpenSandbox](https://github.com/teavamc/engineering-notes/wiki/opensandbox-snapshot-recovery) — How a failed SQLite write could exclude a snapshot from every later scan, with regression tests for two merged fixes.
- [OpenSandbox Architecture and Internals](https://github.com/teavamc/engineering-notes/wiki/agent-infra-opensandbox) — Tracing a Java request through Kubernetes and execd, then comparing sandbox tools with harness delegation in Spring AI.
- [Building LocalMCP with Java Reflection and Spring AI](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp) — How I exposed Spring beans as tools and what changed when a second harness needed to call them.

[All research notes](https://github.com/teavamc/engineering-notes/wiki/Research-Notes)
