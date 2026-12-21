# Research Notes

I write about the systems I work on, the source code I read, and the questions I still have.

## [Distributed Systems](https://github.com/teavamc/engineering-notes/wiki/distributed-systems)

- [Five Dubbo approvals in seventeen seconds, and two releases I nearly skipped](https://github.com/teavamc/engineering-notes/wiki/dubbo-earthchen-diary)
- [Why Dubbo reported a connection failure after both invokers were ready](https://github.com/teavamc/engineering-notes/wiki/dubbo-xds-fixture)
- [Why two unrelated Dubbo PRs failed at line 141](https://github.com/teavamc/engineering-notes/wiki/dubbo-xds-line-141)
- [Why two Dubbo registrations held three exporter references](https://github.com/teavamc/engineering-notes/wiki/dubbo-exporter-lifetime)

## [Agent Infra](https://github.com/teavamc/engineering-notes/wiki/agent-infra)

- [AgentTeams and AgentScope in practice](https://github.com/teavamc/engineering-notes/wiki/agentteams-agentscope-harness)
- [The joy of getting one Multica comment down to six buffers](https://github.com/teavamc/engineering-notes/wiki/multica-six-buffers)
- [Why PostgreSQL filtered 995,000 rows to read 10,000 Multica messages](https://github.com/teavamc/engineering-notes/wiki/multica-cursor-and-unread)
- [Why a 55,602-byte Multica timeline allocated 15 MB](https://github.com/teavamc/engineering-notes/wiki/multica-timeline)
- [How a 43-byte Dubbo reply broke initialize() in the MCP Java SDK](https://github.com/teavamc/engineering-notes/wiki/dubbo-mcp-ack)
- [Dubbo finished 20 tool calls. My HTTP/2 client got zero results.](https://github.com/teavamc/engineering-notes/wiki/dubbo-mcp-http2)
- [Redis had already removed the sandbox ID. My Python code was still waiting.](https://github.com/teavamc/engineering-notes/wiki/opensandbox-redis-cancellation)
- [From LocalMCP to Dubbo: Can a local tool call a remote service?](https://github.com/teavamc/engineering-notes/wiki/dubbo-agent-tools)
- [How one blank line changed a Hermes lesson probe verdict](https://github.com/teavamc/engineering-notes/wiki/hermes-redundant-lessons)
- [How a winning Hermes skill broke the next evaluation](https://github.com/teavamc/engineering-notes/wiki/hermes-lesson-probe-writeback)
- [How does Hermes know a skill got better?](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-evidence)
- [Hermes changed the skill. Who tells the next turn?](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-visibility)
- [What earns an agent another turn?](https://github.com/teavamc/engineering-notes/wiki/agent-loop-evidence)
- [Why a second batch could not wake the same DeerFlow goal](https://github.com/teavamc/engineering-notes/wiki/deer-flow-second-wake)
- [Why DeerFlow ran the same tool twice after one wake-up](https://github.com/teavamc/engineering-notes/wiki/deer-flow-goal-wakeups)
- [Snapshot Recovery and Retry Eligibility in OpenSandbox](https://github.com/teavamc/engineering-notes/wiki/opensandbox-snapshot-recovery)
- [OpenSandbox Architecture and Internals](https://github.com/teavamc/engineering-notes/wiki/agent-infra-opensandbox)
- [Building LocalMCP with Java Reflection and Spring AI](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp)
