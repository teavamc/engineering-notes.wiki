# OpenSandbox Architecture and Internals

I wanted to give an agent a working directory and a shell. We already had a way to start containers, mount storage, run commands, and set resource limits. What would I be buying, in engineering terms, by putting OpenSandbox between my application and Kubernetes?

The question became more interesting when I started using Codex CLI alongside a Java agent. In one path, the Java application needs the result of a single command so the model can decide what to do next. In the other, that command starts a second harness that can spend an entire run deciding what to do next. Both paths can begin with the same call to `sandbox.commands().run(...)`.

I followed that call back to the Java builder, through the Python lifecycle server and Kubernetes controller, and down to the Go execution daemon. The distinction I kept coming back to was **who owns the next decision, and which state has to survive it**.

This is a source reading of [OpenSandbox at a709558](https://github.com/opensandbox-group/OpenSandbox/tree/a70955806d24d374754e7d2cd3f0d431775630bf) and [Spring AI 1.1.8](https://github.com/spring-projects/spring-ai/tree/eb3992ca27a9931ca79d7e2a817badfbb0fa6867). I traced the image-based Kubernetes BatchSandbox path without a warm pool. The Spring AI integrations and resource model below are designs I would evaluate. I have not benchmarked the runtimes or run this integration on a cluster.

## What a Pod already gives me

For a controlled workload with one image and a known lifetime, I would start with a Pod and a persistent volume claim (PVC). The Pod gives me a place to run processes. The claim lets a replacement Pod mount the same files. Kubernetes also gives me a way to execute a command in a running container.

The work starts when I want the following operations to have consistent meanings across requests.

- **Connect.** Given an environment ID, find its current execution endpoint and establish whether it can accept work.
- **Execute.** Separate output, completion, and failure. Keep track of a background process after the client that started it disconnects.
- **Resume.** Tell the caller whether it will recover files, a shell session, a running process, or only the configuration needed to start again.
- **Release.** Close a client, end a run, give up compute, and delete storage at different times.

A team can implement all four with its existing cluster. I would compare that engineering work with adopting OpenSandbox. Counting how many lines it takes to create a Pod misses most of the cost.

## The control plane and the execution endpoint

![The Java SDK calls the lifecycle server for provisioning and resolves a separate execd endpoint for commands and files.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-architecture-960x741.svg)

*Figure 1. The application has two logical destinations. The arrow to execd can pass through an ingress gateway or a server proxy.*

My first reading mistake would have been to follow every request through the Python server. The SDK needs that server to create a sandbox and locate its services. Once it has the endpoint, the command adapter speaks the execution protocol. The Go daemon inside the sandbox handles the command.

| Component | What it owns | Where I started reading |
| --- | --- | --- |
| JVM SDK | A local handle and clients for remote services | [Sandbox.kt](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L211-L310) |
| Lifecycle server | Create, inspect, renew, pause, resume, and delete | [FastAPI routes](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/api/lifecycle.py#L69-L110) |
| Runtime selection | Choose a configured backend and route requests | [Service factory](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/factory.py#L33-L65) |
| Kubernetes provider | Translate a create request into a workload | [BatchSandboxProvider](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/k8s/batchsandbox_provider.py#L427) |
| Controller | Reconcile a BatchSandbox resource with Pods | [BatchSandboxReconciler](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/kubernetes/internal/controller/batchsandbox_controller.go#L109) |
| Execution daemon | Commands, files, and sessions inside the environment | [execd routes](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/components/execd/pkg/web/router.go#L65-L145) |

The [service factory](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/factory.py#L33) makes one decision at initialization. A Docker deployment uses the Docker service. A Kubernetes deployment constructs a composite service. That composite makes a second decision [on each create request](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/composite_service.py#L82-L93). A template ID or a snapshot resolved to the Fast Sandbox backend selects the microVM path. Other creates go to the Kubernetes workload service.

That detail changes how I read the API. The same client can request a sandbox and later call `pause()` on it. I still need to know how it was provisioned to predict what will survive that pause.

## From the Java builder to a usable environment

The [JVM quick start](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/README.md#L36-L69) fits on one screen. The part I care about is the gap between the builder returning a Java object and the server creating a remote resource.

```java
try (Sandbox sandbox = Sandbox.builder()
        .connectionConfig(config)
        .image(image)
        .build()) {
    String sandboxId = sandbox.getId();
    // Record the binding before handing work to the sandbox.
    Execution result = sandbox.commands().run(request);
    // Inspect the terminal result before completing the run.
}
```

This is an abbreviated call path. The application supplies the connection, image, and command request. I deliberately leave remote deletion out of the block. The lifecycle owner must arrange cleanup or expiration separately.

![The SDK creates a workload, receives its ID, resolves the execution endpoint, checks health, and runs a command. A later client can reconnect.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-sequence-960x1195.svg)

*Figure 2. The normal foreground path. Dashed arrows show responses. The lower branches illustrate later decisions using a live client.*

### What the server waits for

[Builder.build()](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L1579) enters the SDK’s [create path](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L379-L445). The request carries the image, entrypoint, environment, resource settings, volumes, and lifecycle options. The server exposes the lifecycle routes [at the root and under `/v1`](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/main.py#L357-L376).

In [create_sandbox](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/api/lifecycle.py#L94-L110), the route validates the request and resolves a snapshot source when necessary. The [Kubernetes service](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/k8s/kubernetes_service.py#L1159-L1354) generates an ID, prepares the workload and volumes, and calls the provider. The provider submits a BatchSandbox custom resource. The controller reconciles it, and Kubernetes schedules the Pod.

The HTTP status is `202 Accepted`. I would have underestimated the latency behind that response if I had read only the route declaration. This path actually calls [`_wait_for_sandbox_ready`](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/k8s/kubernetes_service.py#L1305-L1322) before constructing the response. Other backends can have different acknowledgment semantics.

### What the SDK waits for

The client takes the ID and asks for [`GET /sandboxes/{id}/endpoints/{port}`](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/api/lifecycle.py#L479-L571). It builds the command, filesystem, metrics, session, and health clients from the resolved endpoint. The default [readiness check](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L812-L846) pings execd unless the caller overrides or skips it.

There are at least three useful timestamps here. When did the create API respond? When did the SDK return a healthy handle? When did the first useful command complete? I would put all three in a benchmark. Comparing one backend’s acknowledgment time with another backend’s first successful command would tell me very little.

The SDK also distinguishes failure during creation from failure while reconnecting. In its [initialization cleanup](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L297-L338), it attempts to terminate a newly created sandbox if initialization fails after acquiring its ID. A failed connection to an existing environment does not give the new caller the same ownership. That distinction is worth carrying into an application-level retry policy.

### What actually ends at the closing brace

| JVM operation | Remote effect | What I keep |
| --- | --- | --- |
| `builder().build()` | Creates an environment | Its ID and the new handle |
| `connector().sandboxId(id).connect()` | Attaches to an existing environment | A fresh handle |
| `resumer().sandboxId(id).resume()` | Requests resume and reattaches | The returned handle, since endpoints can change |
| `renew(duration)` | Updates expiration | The revised deadline |
| `close()` | Releases local client resources | The remote environment can remain available |
| `kill()` | Requests remote deletion | A cleanup record until deletion is confirmed |

The [implementation of `close()` and `kill()`](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/Sandbox.kt#L764-L805) is why I can keep the Java agent request-scoped. I can let go of its handle and reconnect on another application instance. Conversely, closing every Java object correctly does not prevent a remote resource leak.

## Following a command into execd

[CommandsAdapter.runCommand](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/infrastructure/adapters/service/CommandsAdapter.kt#L137-L182) builds a request against the resolved execd base URL, appends `/command`, and passes the response to a streaming handler. The [Go router](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/components/execd/pkg/web/router.go#L126-L132) dispatches that POST to [RunCommand](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/components/execd/pkg/web/controller/command.go#L72-L132).

![The process emits output through runner hooks and execd sends SSE events. A foreground execution needs a terminal event.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-events-960x726.svg)

*Figure 3. Output can reach the caller before the process exits. A transport ending and a command finishing are separate observations.*

The controller installs event hooks, calls the runner, and waits for completion. It delays committing the server-sent event (SSE) headers until the first event. A synchronous startup failure can therefore still come back as a structured HTTP error. Once streaming begins, the application has to interpret the events.

The most useful lines in the JVM adapter are the few lines after the streaming request returns. For a foreground command, [`requireTerminalEvent`](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/infrastructure/adapters/service/CommandsAdapter.kt#L137-L152) checks for either completion or an execution error. A stream that ends normally with neither produces `COMMAND_STREAM_INCOMPLETE`.

That gives me three distinct outcomes to account for.

1. The command completed. Inspect the result and exit information.
2. The command reported an error. Preserve the error and any output already delivered.
3. The client cannot establish the outcome. Record that uncertainty before deciding whether to retry. Repeating a command that has already changed the workspace can change it again.

The [Commands interface](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/domain/services/Commands.kt#L34-L145) also separates background execution from a stateful shell. A background command has an execution ID for status, logs, and interruption. A shell session has a session ID that lets successive commands share shell state such as the working directory. Neither ID tells me which user owns the files or which agent conversation produced them.

## Two ways to use OpenSandbox with Spring AI

The decision I would make before writing an adapter is the size of the unit I want to hand off. Does the caller want the result of **one operation**, or the outcome of **a task that may require many operations**?

![In the first design Spring AI chooses each action. In the second it delegates a task to Codex CLI and receives progress and a final outcome.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-harness-960x744.svg)

*Figure 4. Two integration designs using the same execution environment. The location of the decision loop changes.*

### A. Expose sandbox operations as Spring AI tools

Here I keep the model and the tool loop in the Spring application. The model can request an operation, observe the result, and decide whether to call another tool. The sandbox supplies execution and storage.

Spring AI already has the two inputs I need. [`ChatClient.tools(...)` and `toolContext(...)`](https://github.com/spring-projects/spring-ai/blob/eb3992ca27a9931ca79d7e2a817badfbb0fa6867/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/ChatClient.java#L215-L230) let me register a tool and supply invocation context separately. The [schema generator](https://github.com/spring-projects/spring-ai/blob/eb3992ca27a9931ca79d7e2a817badfbb0fa6867/spring-ai-model/src/main/java/org/springframework/ai/util/json/schema/JsonSchemaGenerator.java#L129-L136) excludes the `ToolContext` parameter from the model-facing JSON schema.

I would start with a run-bound tool. This Java sketch shows the boundary. The application supplies the already authorized sandbox and the set of prepared OpenSandbox requests for this run. It is not a packaged integration.

```java
record RunScope(Sandbox sandbox,
                Map<String, RunCommandRequest> operations) {}

class SandboxTools {
    @Tool(description = "Execute a named operation available to this run")
    public String execute(String operation, ToolContext context) {
        RunScope run = (RunScope) context.getContext().get("run");
        RunCommandRequest request = run.operations().get(operation);
        if (request == null) {
            return "Operation unavailable for this run";
        }
        Execution result = run.sandbox().commands().run(request);
        return summarize(result);
    }
}
```

```java
String answer = chatClient.prompt()
    .user(task)
    .tools(sandboxTools)
    .toolContext(Map.of("run", scope))
    .call()
    .content();
```

The application must also tell the model which operation names are available, through the task context or a per-run tool definition. The map lookup enforces the actual selection. The model supplies an operation name. It never needs to pick a tenant, a sandbox ID, or a volume. The [method callback](https://github.com/spring-projects/spring-ai/blob/eb3992ca27a9931ca79d7e2a817badfbb0fa6867/spring-ai-model/src/main/java/org/springframework/ai/tool/method/MethodToolCallback.java#L100-L143) supplies the context when invoking the Java method.

I left `summarize` application-specific. I would include terminal status, a bounded amount of output, and references to any larger artifacts. An incomplete stream has to reach the run owner as an uncertain outcome. If the application supports general shell commands, it also needs a policy for what the agent may execute. A map of prepared operations deliberately offers less freedom than a shell.

I would keep the handle open across the entire tool loop. Opening a fresh sandbox inside every tool method would break continuity between calls. Killing it in a method’s `finally` block would give a single operation ownership of the entire run. With a streaming Spring response, the resource owner also has to follow completion, cancellation, and error signals beyond the method that returned the stream.

### B. Use Spring AI as the application layer and delegate the loop

Here the Spring application accepts the task, resolves identity and workspace, selects a harness, and records the run. It can use Spring AI for routing or interpreting the final answer. Once it hands off a task to Codex CLI, the CLI owns the inner model calls, tool selection, file edits, and decisions about what to try next.

The [upstream Codex CLI example](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/examples/codex-cli/main.py#L80-L122) is a useful starting point. It creates one sandbox, installs the CLI, runs `codex exec --json`, extracts `thread_id` from the `thread.started` event, and passes that ID to `codex exec resume`. It finally kills the sandbox.

For a Spring application, I would put the handoff in a run service. A fixed route can call it directly. If a model needs to choose whether to delegate, I would expose one task-level tool and let that tool call the same service. In both cases I would record the handoff before launching the process, so a client retry can find the existing run.

The following argument lists show the boundary I would use in Java. The application resolves the executable, working directory, and task inputs. The SDK’s [request builder](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/sdks/sandbox/kotlin/sandbox/src/main/kotlin/com/alibaba/opensandbox/sandbox/domain/models/execd/executions/RunCommandRequest.kt#L61-L102) accepts an argument vector, so the task text can stay a single argument.

```java
List<String> argv = threadId == null
    ? List.of("codex", "exec", "--json", task)
    : List.of("codex", "exec", "--json", "resume", threadId, task);

RunCommandRequest request = RunCommandRequest.builder()
    .argv(argv)
    .workingDirectory(workspacePath)
    .timeout(commandTimeout)
    .build();

Execution execution = sandbox.commands().run(request);
```

This sketch assumes the selected image already provides a configured CLI. In an application I would pin the CLI version in the runtime specification, verify its flags, and keep the task worker independent of the lifetime of the browser connection.

Two protocols are nested here. The outer execd stream describes the command process. Inside its stdout, Codex writes JSON Lines describing the task. I would buffer stdout until I have complete JSONL records, keep stderr separate, and store the Codex thread ID beside the run. The upstream example parses collected output. Live forwarding would be additional application work.

There are also two different meanings of *resume*. OpenSandbox resumes an execution environment. Codex resumes a conversation using its thread state. The example demonstrates the latter within one sandbox. It does not demonstrate that a thread ID alone can recover a conversation in a replacement sandbox. I would verify which harness files must persist before relying on that behavior.

| Decision | Sandbox tools | Delegated harness |
| --- | --- | --- |
| What crosses the boundary? | One operation and its result | A task, progress events, and artifacts |
| Who chooses the next action? | The Spring AI tool loop | Codex CLI inside the environment |
| What does Java retain? | Tool history, run scope, and the sandbox binding | Business run, sandbox binding, and harness thread reference |
| What does cancellation mean? | Interrupt the active operation and stop the loop | Ask the harness to end the task and reconcile the process outcome |

I would choose A when the application needs to govern each decision. I would choose B when I want an existing harness to manage a long sequence of edits and checks. Wrapping the entire CLI in a Spring AI tool is possible too. It still belongs in B if the CLI makes the intermediate decisions.

## What pause actually preserves

The reason I started comparing sandbox products was the cost of waiting. An agent can wait for model inference, an external service, or human approval while the environment sits unused. Rebuilding on every turn wastes startup work. Keeping every environment live reserves capacity even when there is nothing to execute.

I used to ask whether a service supported pause. Now I ask what I get back on the next request and which resources I paid to keep during the gap.

| Product and operation | State on return | What happens while idle |
| --- | --- | --- |
| [E2B, full-state pause](https://docs.e2b.dev/sandbox/persistence) | In the normal memory-preserving path, files, memory, and running processes survive. | [Compute billing stops](https://docs.e2b.dev/billing). A configured [auto-resume](https://docs.e2b.dev/sandbox/auto-resume) can wake it on access. |
| [Daytona, Linux VM pause](https://www.daytona.io/docs/en/linux-sandboxes/) | The VM continues from its frozen process and memory state. | Once paused, [reserved disk remains billable](https://www.daytona.io/docs/en/billing/). CPU and RAM charges stop. |
| Daytona, stop on a persistent Linux sandbox | The filesystem survives. Processes start afresh. Container sandboxes use stop rather than VM pause. | Stopped instances retain disk charges. The transition itself can still incur compute charges. |
| [Modal, Persistent Sandboxes](https://modal.com/docs/guide/sandbox-persistence) | The same identity and filesystem can return in a new container. The entrypoint runs again. | Pausing ends a compute session. This feature was marked private alpha in the documentation I read. |
| [Modal, memory snapshot](https://modal.com/docs/guide/sandbox-snapshots) | A new sandbox can start from saved process, memory, and filesystem state. | The caller manages the original instance separately. Snapshot retention limits apply. |

The product comparison reflects the linked documentation, not a performance ranking. Daytona exposes more states to the caller. That increases the number of transitions I have to reason about, but says little about command latency. Modal gives me several ways to combine storage and compute. E2B makes a continuing machine a convenient default mental model. Each offers ways to move beyond that starting point.

OpenSandbox makes the difference especially visible because its [pause contract](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/docs/guides/pause-resume.md) spans several backends.

| OpenSandbox backend | What happens to compute | What I can expect after resume |
| --- | --- | --- |
| Docker | Processes freeze in place. Host resources remain allocated. | The same process and memory state. |
| Kubernetes BatchSandbox, default path | The root filesystem is committed to an OCI image and the Pod is removed. | The entrypoint runs again. External volumes have their own lifecycle. Optional QEMU VMState support is a separate path. |
| Fast Sandbox | A microVM checkpoint allows compute to be released. | Disk, memory, and device state can be restored. |

A stable sandbox ID can span all three behaviors. I would attach the required recovery semantics to the runtime configuration instead of inferring them from the ID. On my own cluster, freeing a Pod also does not automatically reduce the cloud bill. The capacity has to be reused or the node pool has to shrink.

### Idle is a workload policy

E2B documents that ordinary activity on a running sandbox does not reset its configured [timeout](https://docs.e2b.dev/sandbox/auto-resume). Modal’s [idle timeout](https://modal.com/docs/guide/sandboxes#idle-timeouts) considers active commands, stdin writes, and open tunnel connections. Daytona exposes an explicit [last-activity update](https://www.daytona.io/docs/en/sandboxes/#update-sandbox-last-activity) for work driven elsewhere.

OpenSandbox’s [automatic pause and wake path](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/docs/guides/auto-pause-wake.md) applies to configured Fast Sandbox instances behind the ingress gateway. A new request can trigger resume and wait within a bounded window. An already open SSE or WebSocket connection poses a subtler problem. Frames can keep arriving without generating new HTTP requests at ingress. A long-running command may also be completely silent.

This directly affects the delegated Codex design. One HTTP request can start a long task. Measuring only the time since that request can classify the environment as idle while the harness is still working. An `activeProbe` can let the workload veto a pause. I would track active runs independently and treat the sandbox expiration deadline as a separate clock. Pausing does not freeze that deadline.

### A warm pool solves a different problem

The experimental [SDK client pool](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/docs/guides/client-pool.md) keeps a buffer of ready remote sandbox IDs. Acquiring one transfers ownership to the caller. There is no corresponding release operation that puts the used sandbox back in the idle pool. The maximum idle count limits the buffer, not the total number of active environments.

That pool can improve time to first use. My `uid + agentId` lookup answers a different question. Where is this user’s working state? A fresh environment from a pool is useful only if I can also attach or reconstruct the right state.

## A persistent workspace with replaceable compute

My first design was one sandbox per `uid + agentId`. I still like that pair as a way to locate a working environment within a tenant. I am less convinced that it should permanently identify a machine.

I want the resources to persist. I also want to retain as much of the runtime configuration as I can reproduce. Preserving every process by default would make a stronger promise than I need for many tasks.

![Two runs have different records, handles, and compute leases while the workspace and runtime specification persist.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-continuity-960x593.svg)

*Figure 5. A proposed replacement path. A later run can mount the same workspace even when the first sandbox has expired.*

I would keep four records separate.

| Record | What it identifies | When it changes |
| --- | --- | --- |
| Workspace binding | Tenant, user, agent, workspace ID, and storage reference | Ownership or storage changes |
| Runtime specification | Versioned image, dependency manifest, mounts, resource requirements, and initialization policy | A new environment revision is published |
| Sandbox binding | Current sandbox ID, runtime revision, expiration, and binding generation | Compute is created, replaced, or retired |
| Run record | Run ID, session, harness type, execution or thread IDs, progress, and artifact references | Work advances, finishes, or is interrupted |

A shell can mutate its own environment. Saving an image reference will not capture dependencies installed later in the writable layer. I would preserve user work in the workspace, promote repeatable runtime changes into a versioned build, and use a filesystem snapshot when reproducing the precise working state matters. I would pay for memory recovery only where restarting a process would lose work I cannot reconstruct.

### The PVC flag that changes the ownership model

The [volume schema](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/api/schema.py#L874-L914) defaults `createIfNotExists` to true and `deleteOnSandboxTermination` to false. The deletion option applies to volumes created by the server for that request. It does not adopt an existing volume for deletion.

For workspaces that my application owns, I would provision the claim independently and consider setting `createIfNotExists` to false. If a binding points at a missing claim, I want a visible error. Silently creating an empty workspace would look like a successful recovery until the agent tried to find its files.

The inverse case is interesting too. When the server owns a newly created claim and deletion was requested, the [Kubernetes service attaches owner references](https://github.com/opensandbox-group/OpenSandbox/blob/a70955806d24d374754e7d2cd3f0d431775630bf/server/opensandbox_server/services/k8s/kubernetes_service.py#L1293-L1303). Expiration can remove the custom resource through the controller without ever calling the server’s delete endpoint. Cleanup has to work on both paths.

### How I would acquire and release a run

1. Resolve the authorized workspace and desired runtime revision. Create a separate run record even when two runs share a workspace.
2. Check the current binding. Connect to a compatible running instance. Resume a paused one and use the new handle. If the old instance is gone, provision a replacement against the existing storage.
3. Serialize competing allocations for the same binding or publish the winner with a version check. A losing allocator still owns cleanup of the extra resource it created.
4. Execute through the selected harness. Persist enough progress to distinguish a disconnected client from a completed task. Close the local SDK handle when that client is done.
5. Before retiring compute, check active runs and the binding generation again. A delayed cleanup operation must not delete a replacement created by a newer request.

This still leaves file concurrency. A single allocation lock prevents duplicate provisioning. It does nothing to stop two live runs from overwriting the same file. For that I would choose explicitly between a single writer, run-specific working directories, and shared writes. The choice depends on which edits must be visible across runs.

## Where I would draw the product boundary

Three issues I worked on in OpenSandbox keep me cautious about treating a database record as the final word on resource state.

- [#3726](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3726) separated failure to record a successful snapshot from failure to create the snapshot.
- [#3728](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3728) showed how a completed snapshot could remain visible as `Creating` until the catalog caught up.
- [#3753](https://github.com/teavamc/engineering-notes/wiki/opensandbox-PR-3753) exposed the gap between removing an idle ID from a pool and deleting the remote resource.

All three gaps matter when a Java request can end before the remote work does. If I own the control plane, I also own reconciliation when the record and the actual resource disagree.

For a team with a mature scheduler, I would evaluate a narrower integration first. Could we retain our provisioning system and reuse the [OpenSandbox execution protocol](https://github.com/opensandbox-group/OpenSandbox/tree/a70955806d24d374754e7d2cd3f0d431775630bf/specs) and [execd](https://github.com/opensandbox-group/OpenSandbox/tree/a70955806d24d374754e7d2cd3f0d431775630bf/components/execd)? That would still require us to supply the execution endpoint, initialize the daemon, track readiness, and reconcile cleanup. The standard JVM builder expects lifecycle services, so an execution-only adapter would need its own integration work. I have not tested that deployment.

I would adopt more of the platform when the requirements extend to several runtimes, warm capacity, checkpoint recovery, or automatic wake-up. I would keep the user-to-workspace mapping and the meaning of a completed business run in the application either way.

My answer to the original Pod question is now more precise. A Pod can give the agent a place to work. The part I need to design first is **what the next request is entitled to find there**. That decision tells me whether I need a volume, a reproducible image, a process checkpoint, or a harness that can resume its own task.

[Back to Agent Infra](https://github.com/teavamc/engineering-notes/wiki/agent-infra)
