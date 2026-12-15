# Building LocalMCP with Java Reflection and Spring AI

I could throw away an agent after every request because almost everything it needed was already running.

I was working on SOFAAI, an internal framework built on Spring AI. Our original design treated an agent as a service with a process to manage. I wanted a cheaper way to create one. When a request came in, I loaded its `AgentConfig`, assembled an `AgentInstance`, ran it, and let the instance go.

The Spring application stayed up. Its `ApplicationContext` already held the beans that implemented our business logic. I needed a way to select a few methods for the current agent, tell the model how to call them, and run each call under the right identity.

I called the result **LocalMCP**. Invoking a method through reflection turned out to be the shortest part of the design. The harder decisions concerned what to register at startup, what to bind per request, and what to resolve only when the model actually called a tool.

Later, I moved some pages to Codex CLI. That gave me a useful test of the design. How much of LocalMCP could another harness reuse once it no longer shared my JVM?

## One method, two representations

I used two annotations. A bean marked with `@LocalMcp` defines a namespace. Within that namespace, `@LocalMcpTool` marks the methods available for registration. I used the fully qualified class name as the namespace identifier, `serverCode`.

![A callback exposes a serializable schema to the model and binds execution to a Spring bean in the JVM.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/localmcp-binding-960x530.svg)

The model needs a name, a description, and an input schema. The executor needs a method it can invoke on an actual Spring bean. I can serialize the first representation and put it in a catalog. Resolving the second requires a running application.

The name LocalMCP has caused some confusion. I borrowed the terms *server* and *tool* from MCP. In the [MCP architecture](https://modelcontextprotocol.io/specification/latest/architecture), a server is a protocol role. A single process can host several servers. My local path has no MCP client, initialization handshake, or JSON-RPC exchange for listing and calling tools.

That distinction matters operationally. Disabling a LocalMCP “server” changes an availability flag in the database. The bean stays in the application context. What I built was an in-process tool registry.

## Three decisions at three different times

Tool definitions change with a release. The set of available tools depends on the request. The identity used to execute a method belongs to an individual call. Keeping these decisions separate let me reuse the same beans across short-lived agents.

![Startup scans beans and updates the catalog. Each request binds authorized tools. Each direct call sets and clears the caller identity.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/localmcp-sequence-960x986.svg)

### Startup determines what exists

`LocalMcpScanner` reads class and method annotations. Then `LocalMcpRegistry.registerSmart` updates the database catalog. Startup reconciliation also handles definition migrations and removes orphaned entries.

Why persist definitions I can already read from code? The administration UI needs to find and enable or disable tools. Request handling needs to look up tools within an authorized scope. Both can query the catalog without giving anyone a second place to edit a method signature.

| Information | Owner | When it changes |
| --- | --- | --- |
| Tool contract and implementation | Java code and annotations | A release |
| Searchable metadata | Startup scanner | Catalog reconciliation |
| Enabled status | Administration UI | An operator changes it |
| Tools available to an agent | Grants for the agent persona and its skills | Resolved per request |

Optimistic locking helps with concurrent catalog updates. It cannot make every JVM load the same release at the same instant. A catalog entry alone gives me no guarantee that every running instance can execute the corresponding method.

Using the class name as `serverCode` also made a Java refactor visible to the authorization system. A package rename can look like one tool namespace disappearing and another appearing. A diff can tell me which entries changed. It cannot tell me whether the grants attached to the old name should follow the new one.

That puts a limit on what I mean by *code is the source of truth*. Code tells me what a release declares. Operators and authorization policies still decide which capabilities remain available and to whom.

### A request determines what the model sees

`AgentCapabilityCatalog.loadLocal` reads the authorized server codes and tools for the request. Once the scope is resolved, `ToolCallbackLoader` dispatches by tool type. A failed local lookup does not silently fall back to a remote tool, or vice versa.

On the local path, `LocalMcpCallbackLoader` builds a `LocalMcpToolCallback`. Spring AI’s [ToolCallback](https://docs.spring.io/spring-ai/reference/api/tools.html) interface gave me a place to bring the two representations of a method together.

| Method | Responsibility in LocalMCP |
| --- | --- |
| `getToolDefinition()` | Describe the operation and its inputs to the model. |
| `call(input, toolContext)` | Resolve the caller, dispatch according to the execution policy, and return the result. |

`ReActExecutionPreparer` passes the callbacks to SOFAAI’s ReAct loop through `withToolCallbacks(...)`. Local methods, remote MCP tools, knowledge retrieval, and sandbox tools can all appear in the same list. I could add a new tool provider without changing the chat model.

The order matters. I resolve the scope before I build the callbacks. The model gets definitions for the tools selected for this request. I still need to establish who is calling when one of those tools actually runs.

### A call determines whose identity to use

The callback obtains an `AgentInvocationContext` from `ToolContext` or `McpRequestContext`. It puts the user and persona identities into thread-local context and dispatches according to `executionPolicy`, which distinguishes `DIRECT` and `SANDBOX`.

On the direct path, `LocalMcpExecutor` invokes the registered bean method through reflection. The model supplies arguments. The registry and callback binding determine the target. A `finally` block clears the identity even if the method throws. The next request to use that thread could belong to a different user.

This avoids a network round trip and MCP message encoding for local dispatch. There is still input parsing, and the business method itself may make remote calls.

### Reflection and Spring proxies

One detail worth checking is which object actually receives the call. The class carrying the annotation, the declaring class of the reflected `Method`, and the runtime type of the bean may differ.

A JDK dynamic proxy exposes interfaces. A method declared on the implementation class cannot be invoked directly on a proxy that only implements the interface. Unwrapping the target to make reflection work can bypass transaction advice or other interceptors.

I would verify two things independently. Can the scanner find the declaration on the target class? Can the executor invoke the corresponding method on the object Spring supplies while preserving the expected advice?

Spring’s [AopUtils.selectInvocableMethod](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/aop/support/AopUtils.html#selectInvocableMethod(java.lang.reflect.Method,java.lang.Class)) addresses the method matching part. I have not verified each proxy type here.

## Calling LocalMCP from another process

When I started using Codex CLI for some pages, I could carry over the skill instructions and tool schemas. I could not hand a harness in a sandbox a reference to a bean inside the original JVM.

I built an MCP gateway exposing `list`, `discover`, `describe`, and `invoke`. An external MCP client can use those operations to find and call local tools. The diagram shows the two available paths. It makes no assumption about which pages have adopted the gateway.

![A local callback reaches a bean in process. An external harness uses an MCP gateway that resolves the requested target in the Java application.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/localmcp-gateway-960x573.svg)

Business methods still live in the application. Annotations still define them, and startup scanning still maintains the catalog. The gateway gives another process an entry point into this application. Discovery across applications and ownership of metadata remain separate problems.

### What an invocation log can hide

With direct binding, the callback already points to a business operation. With a gateway, the model selects `invoke` and identifies the business operation in its arguments. A log full of successful and failed calls to `invoke` tells me very little about the underlying methods.

That changes what I would check at each boundary.

| Question | Direct binding | Gateway |
| --- | --- | --- |
| What can the caller discover? | Inspect the bound callbacks. | Check what discovery and description return. |
| What can the caller execute? | Check the bound target and its authorization. | Resolve the target and check it against the caller’s current grants. |
| What failed? | Map the callback to its method. | Record the resolved target and the stage that failed. |

Permission to use the gateway and permission to execute a particular business method are separate decisions. Thread-local state carries an identity inside the JVM. An external client needs a way to establish who delegated the call and what that delegation covers. These are review criteria, not a claim that every gateway check is complete.

If I expose the same capabilities through a CLI, I would reuse this invocation path. A skill could describe the business procedure, the CLI could translate commands into calls, and the Java application would retain ownership of execution. That CLI adapter is still a design option.

## Tool discovery as context engineering

The gateway also gave me a choice about **when to put tool definitions into the model’s context**.

![Direct binding supplies scoped schemas before inference. Discovery defers the target schema until the model requests it.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/localmcp-discovery-960x522.svg)

With direct binding, the authorization scope influences how much the model reads on its first turn. For a small set of tools, seeing all their descriptions and argument constraints together can make selection easier. Searching and fetching descriptions would add work.

For a large set where each run uses only a few tools, progressive disclosure looks more attractive. There is a catch. The model has to know what to search for *before* it reads the full descriptions. If two tools differ mainly in their parameter constraints, a list of names may hide precisely the information needed to choose between them.

I would compare the strategies using the same model, tasks, and grants. I would measure three things.

- **Context cost.** Count the initial tool definitions and cumulative input across the run, including discovery results and descriptions.
- **Time to the first correct business call.** Count model turns separately from gateway requests.
- **Task outcome.** Distinguish failure to find a tool, choosing the wrong one, invalid arguments, and execution errors.

I do not have comparative measurements yet. A third option is to bind frequently used tools directly and let the model discover the rest. The important distinction is between the tools a user **may use** and the tools the model **needs to see on this turn**. I can optimize the latter without expanding the former.

## Business tools and a working environment

Even with all those beans available, my agent still felt constrained. I wanted it to have a working directory, run commands, and decide how to organize scripts and intermediate results.

When I register a Java method, I decide what the operation means and what arguments it accepts before I ship it. With a shell and a workspace, the agent can compose commands at runtime, save a script, inspect its output, and use that output to choose the next step. Both can fit behind a `ToolCallback`. The interface tells me little about how much freedom the agent has to combine operations.

A workspace also changes how I manage context. A tool can return a path and a summary, leaving the model to read only the relevant parts of the file. That saves context only if a later step can locate the same file, identify the run that produced it, and decide whether it is still valid.

This is why much of my work with Spring AI felt like context engineering. I was deciding what the model could see and how observations came back. SOFAAI’s ReAct loop could drive multiple turns. I still needed a harness to manage working state, observe processes, and decide how to resume interrupted work.

## Where the agent loop runs

My first idea was to keep the loop in Java and call Runtime Cloud Sandbox on demand. LocalMCP would keep its existing access to beans and caller context. The Java side would also have to decide when to allocate an environment, how long to keep it, and how a later request could reconnect to a running process.

There are two independent decisions here. The callback’s `executionPolicy` routes one tool invocation. The harness owns the loop that decides what happens next. Seeing `SANDBOX` in the first decision tells me very little about the second.

I eventually moved some pages to [Codex CLI](https://github.com/openai/codex) and kept others on SOFAAI. That left the product with more than one harness.

| Approach | What I could reuse | What I still had to decide |
| --- | --- | --- |
| Direct calls in SOFAAI | Spring beans and caller context | Which task owns files and processes? |
| Cloud sandbox called from Java, my initial proposal | Local tools and the ReAct loop | How should Java schedule environments and recover working state? |
| Codex CLI on selected pages | Its execution loop, shell, and file operations | How should it reach business tools, carry identity, and return artifacts? |

If I add a common interface across harnesses, I would start with what callers need to know. Which harness accepted the run? Where are its results? Can I cancel it? What can I resume? I see less value in forcing both loops to make identical decisions about context compaction, file reads, or the number of model turns.

## What should a user and agent ID identify?

My preference was one sandbox per `uid + agentId`. That gave me a natural unit of continuity when the same user returned to the same agent. It also avoided making every request the unit of environment allocation.

But the pair answers “Whose workspace is this?” It cannot answer “Which run is this?” Concurrent runs may share a workspace owner without sharing cancellation, cleanup, or completion state.

Another design I want to explore is to key a persistent workspace by that pair and lease compute separately.

![Proposed design with independent run state and sandbox leases sharing a persistent workspace. Files can survive lease release but process memory cannot.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/localmcp-workspace-960x550.svg)

| State to preserve | Is a persistent directory enough? |
| --- | --- |
| Files, scripts, and completed artifacts | Yes, if later runs can locate them. |
| Dependencies and environment settings | Only for what was persisted or can be reconstructed. |
| Running processes and memory | No. They need a live environment or another recovery mechanism. |
| Agent progress | Files alone do not define a resume point. The run needs a recoverable record. |

Separating storage from compute helps only when compute can actually be released. If processes need to stay alive, a lack of incoming requests is a poor signal for idleness. Keeping a sandbox alive indefinitely still leaves concurrent writes unresolved. Whether to isolate temporary files by run, serialize work, or allow shared writes depends on which intermediate results should be visible across runs. I have left that decision open.

## Two kinds of reuse

LocalMCP let me build a short-lived agent around long-lived business objects. Reflection resolved the call inside the JVM. Spring AI callbacks let me assemble a different set of operations for each request.

The contrast with a workspace is what stayed with me. **I can reuse a bean across requests because I can supply a fresh identity on every call. I want to reuse a workspace precisely because the previous run changed it.**

For the bean, I have to clear the state that must never leak into the next call. For the workspace, I have to keep the state the next run will need. Both can sit behind a tool interface. Deciding what survives, who owns it, and when to release it is the part the interface leaves to me.

[Back to Agent Infra](https://github.com/teavamc/engineering-notes/wiki/agent-infra)
