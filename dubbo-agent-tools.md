# From LocalMCP to Dubbo: Can a local tool call a remote service?

I went looking for signs of AI agents in an old RPC framework. Halfway through reading Dubbo’s MCP plugin, I recognized something I had already built.

In [LocalMCP](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp), I took a function call from a model and invoked a method on a Spring bean. Dubbo takes a tool call and invokes an RPC method. My first instinct was to add a Dubbo executor next to my local one.

Then I wondered what would happen if the Spring bean **was already a Dubbo consumer proxy**.

I tried it. My Java process was 690711. The answer came back from 690676.

![A reflective call on a Spring-injected proxy reaches another JVM. The concrete provider method rejects the same receiver.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-receiver-760x476.svg)

*Figure 1. The provider put its process ID in the reply. The consumer could tell where the method body ran.*

That little suffix changed the question I wanted to ask about enterprise AI.

> How do we make existing enterprise software agent-ready with minimal changes?

For me, “minimal” has a very practical meaning. When an inventory service changes, how many teams have to describe the same method again? How many copies of the parameter mapping can drift? Which parts of the integration can I delete and still know who called the service and what happened?

## The experiment I wanted before drawing another box

I started with the narrowest part of my old design. My direct executor has a Java `Method`, an object supplied by Spring and arguments decoded from the model’s request. Could that last step stay exactly the same across a process boundary?

I started a Dubbo provider in one JVM. I gave its inventory method a deliberately uninteresting job. Echo the SKU with the provider’s process ID. In a second JVM I created a typed Dubbo reference using a direct URL, registered its proxy as a Spring bean and let Spring inject it into a constructor.

```java
Method method = InventoryService.class.getMethod("queryStock", String.class);
String reply = (String) method.invoke(inventory, "sku");
```

The call went through. I kept the receiver and argument fixed and changed only where I obtained the method.

```java
Provider.class.getMethod("queryStock", String.class).invoke(inventory, "sku");
```

Java rejected the receiver with `IllegalArgumentException`. The proxy implements the service interface. It is not an instance of my concrete provider class. The matching method name and parameter list were insufficient.

Then I tried a smaller experiment that matters more to my scanner. I put a runtime-visible marker on the interface method and looked for it in two places.

| Observation in this run | Result |
|---|---|
| Read the marker on the service interface method | Present |
| Read it directly on the generated proxy method | Absent |
| Invoke the interface method on the injected proxy | Returned `sku@690676` |
| Invoke the implementation method on that proxy | Receiver rejected |

I used JDK 8, Spring Context 5.3.31 and Dubbo 3.3.6. [The two-process probe and replay instructions](https://github.com/teavamc/engineering-notes/tree/c695c7c13a89395722dc035e7fff5a8b12ff8552/experiments/dubbo-localmcp) include the marker and the negative control. The proxy path worked on a release that predates the Dubbo MCP integration discussed below.

I used a stand-in annotation and a direct Java call. I did not run the internal LocalMCP scanner, Spring AI, a model or an MCP server. A different proxy generator could expose different metadata. The result gives me one working execution path and a specific discovery test to bring back to LocalMCP.

## The two halves of a tool

The shorthand I wrote down while reading Dubbo was wonderfully short.

```text
LocalMCP    Function calling → local method
Dubbo MCP   Function calling → RPC method
```

It hid the interesting part. A method can be local to the dispatcher and remote in its effects. I now draw the tool definition and its execution binding separately.

![A selected tool can dispatch through Method.invoke on a bean or through GenericService.$invoke on a Dubbo reference.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-dispatch-760x462.svg)

*Figure 2. The model supplies a requested operation and arguments. The application owns the target binding.*

On my local path, the central line looks like this.

```java
Object result = method.invoke(bean, args);
```

The [generic caller in Dubbo MCP](https://github.com/apache/dubbo/blob/28953c476b905f175ccd25b633a00b0a0091207c/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/tool/DubboMcpGenericCaller.java#L119) ends up here.

```java
return genericService.$invoke(methodName, invokeParameterTypes, invokeArgs);
```

That second call is useful when the adapter resolves the method dynamically. The first call already worked with a typed Dubbo reference. Those are two ways to reach an RPC provider. I would choose between them based on what the application knows when it binds a tool.

### Three moments in LocalMCP

I originally built LocalMCP for SOFAAI, an internal framework on Spring AI. An agent could live for a request while the Spring application kept running. I borrowed the words “server” and “tool” from MCP. On the direct path I used an in-process registry. There was no MCP handshake on each call.

Returning to [the original design](https://github.com/teavamc/engineering-notes/wiki/agent-infra-localmcp), I would check the proxy at three different times.

**At startup**, `LocalMcpScanner` looks for `@LocalMcp` and `@LocalMcpTool`. The registry uses a fully qualified class name as `serverCode`. I would look for the intended declaration on a stable service interface or an explicitly registered adapter. A generated proxy class name would make a poor durable identity. My marker experiment shows exactly what a scan of only the runtime method could miss.

**For each request**, `AgentCapabilityCatalog.loadLocal` chooses the available tools. `LocalMcpCallbackLoader` binds a Spring AI [ToolCallback](https://docs.spring.io/spring-ai/reference/api/tools.html). Its `getToolDefinition()` can describe a stable operation even when the receiver changes. I would verify that the same caller still sees the intended tool after moving its implementation out of process.

**For each invocation**, `call(input, toolContext)` resolves the caller and execution policy. A local thread context stops at the JVM boundary. I would check which identity the provider actually receives and whether the trace connects the decision to the RPC. I would keep the injected object in the call path so its interceptors still run.

This is the first place I would look before adding an executor. Can I discover the right declaration, bind it to the proxy and keep the existing callback?

## What I mean by less work

Imagine maintaining an inventory query twice. A service team adds a field to a DTO. Someone else has to find the tool wrapper, update its schema, change its mapping and release the adapter. The first implementation may be cheap. The second edit tells me what I signed up to maintain.

![A handwritten wrapper repeats a method definition and mapping. An adapter can derive both from a selected declaration.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-cost-760x500.svg)

*Figure 3. Two possible designs for one service. I would measure the number of independently maintained definitions after an interface change.*

This is my starting inventory for a Java application. The last column is where I would spend the engineering time I saved.

| Existing asset | What the agent runtime can reuse | What I would still verify |
|---|---|---|
| Java interface and method | Candidate tool definition | Stable public name and purpose |
| Parameters and DTOs | Input and output schemas | Required fields, units, enum meanings |
| Annotations and documentation | Descriptions and examples | Whether metadata survives the build and proxy |
| Spring IoC | Receiver and lifecycle | The method is invocable with advice intact |
| Dubbo registry | Provider discovery | Correct service group and version |
| Typed consumer or generic reference | RPC execution | Deadline, retry owner and side effects |
| Micrometer or OpenTelemetry | Trace and timing signals | A decision can be tied to its attempts |
| Service governance | Routing, quotas and limits | Effective caller and allowed operation |

There is a trap in the documentation row. Python docstrings are available at runtime. Ordinary Java reflection cannot recover JavaDoc from a compiled interface. If I want those descriptions in a schema, I need annotations, generated metadata or a separate source of descriptions.

## Three routes I would actually consider

Function calling describes how a model requests an operation. MCP gives a client and a server a shared protocol to discover and call tools. RPC carries an invocation to a service. I can use all three in one request, or leave out a layer the deployment does not need.

![The same agent runtime can bind a local method, a typed RPC consumer or an MCP client connected to a Dubbo-backed server.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-routes-760x513.svg)

*Figure 4. The first two columns can share exactly the same reflective dispatcher. The difference is the object it receives.*

**Local method.** If the logic already lives in the application, I can bind a few Spring methods to this request. The agent can disappear when the request ends. The beans stay alive.

**Direct RPC.** If the application already consumes Dubbo services, I would try the injected reference first. In my experiment that required no standalone MCP deployment. A direct reference also means the runtime takes responsibility for selecting the right interface and carrying the call context.

**MCP backed by RPC.** Once another harness needs discovery across a process boundary, the protocol earns its place. I had already run into this when moving some pages to Codex CLI. My gateway exposed `list`, `discover`, `describe` and `invoke`. An external client could reach a local capability. A trace that only says `invoke` still leaves me asking which business method ran.

### What Dubbo ships

The [3.3.7 release](https://github.com/apache/dubbo/releases/tag/3.3.7) lists the [MCP integration](https://github.com/apache/dubbo/pull/15406) and an [SSE endpoint fix](https://github.com/apache/dubbo/pull/15763). The [original proposal](https://github.com/apache/dubbo/issues/15332) describes exposing services as tools. The [Java demo](https://github.com/apache/dubbo/blob/28953c476b905f175ccd25b633a00b0a0091207c/dubbo-demo/dubbo-demo-mcp-server/src/main/java/org/apache/dubbo/mcp/server/demo/demo/HelloService.java) marks selected methods with `@McpTool`.

![Service export and protocol requests meet at the Dubbo tool registry. Unexport removes tool names and invocation reaches a generic RPC caller.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-plugin-760x506.svg)

*Figure 5. I traced the Java plugin at 28953c4. The registration path and the call path answer different questions.*

I found the [export listener](https://github.com/apache/dubbo/blob/28953c476b905f175ccd25b633a00b0a0091207c/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/core/McpServiceExportListener.java) particularly interesting after [working on exporter lifetimes](https://github.com/teavamc/engineering-notes/wiki/dubbo-exporter-lifetime). The [tool registry](https://github.com/apache/dubbo/blob/28953c476b905f175ccd25b633a00b0a0091207c/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/tool/DubboServiceToolRegistry.java#L139-L168) removes tool names when a service is unexported. A client may have planned a call before that removal. What happens when it submits the old arguments after a new version appears? That is a lifecycle experiment I still want to run.

### The Python route makes the idea especially clear

Dubbo’s [Python SDK guide for AI agents](https://github.com/apache/dubbo-website/blob/master/content/en/overview/mannual/python-sdk/integrations/ai-agents.md) uses an inventory example. The service method supplies a name, a typed warehouse argument and a docstring explaining what counts as low stock. A Python agent can bind the consumer method directly.

![A Python agent chooses low_stock, calls the consumer, reaches a provider and interprets either a reply or RpcError.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-consumer-760x504.svg)

*Figure 6. The service can be written in another language. The callable presented to the Python framework is still a Python method.*

The guide covers Pydantic AI, OpenAI Agents SDK and LangChain. I especially like that it goes on to discuss `RpcError` and human confirmation. Returning an expected failure to the model, stopping a run and asking a person to approve a write are agent-side decisions. The RPC client cannot infer them from the return type.

There are two adjacent projects I would keep distinct. [Pixiu’s MCP gateway](https://github.com/apache/dubbo-website/blob/master/content/en/overview/reference/pixiu/ai/mcp.md) exposes HTTP APIs as tools. [Dubbo AI’s Java example](https://github.com/apache/dubbo-ai/blob/main/java/README.md) uses `@DubboAiService` and snapshot dependencies for AI services. My question here concerns making an existing business service callable by an agent. I can investigate that today using the consumer and plugin paths above.

## Would I still build a Dubbo executor?

Sometimes. If the consumer already has a typed proxy, my first choice is to try the existing binding. If the runtime only knows a service, group, version and parameter types at runtime, a generic executor may be worth maintaining. If a different application owns discovery, I would look at an MCP client.

The design I sketched before the experiment still has a use. I would make the route a property of the approved binding. I would keep the model’s arguments separate from that choice.

```java
interface ToolExecutor {
    ToolResult execute(
        ToolDefinition definition,
        ToolArguments arguments,
        ExecutionContext context
    );
}
```

![A dispatcher routes an approved binding to a local bean, Dubbo generic call, MCP client or HTTP API and returns evidence.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-executors-760x498.svg)

*Figure 7. A design sketch. The first box on the left already covers the typed Dubbo proxy I tested.*

I would introduce `LocalMethodExecutor`, `DubboRpcExecutor`, `McpToolExecutor` or `HttpToolExecutor` only as I acquired a distinct binding requirement. A local lookup failure should stay visible. Silently trying a remote target could change who executes an operation and which data it affects.

The migration test I care about is simple to state. Move the inventory method out of the JVM. Can I leave the prompt, skill and task plan alone? I would compare the tool definition seen by the same caller, the arguments received by the provider and the meaning of the result. Then I would disconnect the provider. That last check is where the abstraction gets expensive.

## One order, two very different observations

Consider a hypothetical `createOrder(CreateOrderRequest request)`. The provider commits the order. Its response disappears on the way back. The consumer times out.

![The provider commits an order before the reply is lost. The agent receives a timeout and must check the outcome before retrying.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-timeout-760x530.svg)

*Figure 8. A thought experiment about a lost reply. I did not submit an order in the proxy test.*

“The consumer timed out” is a perfectly accurate observation. “The order was never created” is a much stronger claim. If my adapter turns the first into the second, a diligent agent can do exactly the wrong thing. It can try harder.

I also want to know who has already retried. Suppose Dubbo has a retry policy and the agent has its own loop. One model decision can already represent several attempts at the provider. If the agent issues another call with a fresh business identifier, a trace of the original request may be the only place I notice the duplication.

I would start with these outcomes for the **business operation**. This is a proposal for my adapter, independent of Dubbo’s wire format.

| Outcome | Evidence I would require | Next action |
|---|---|---|
| `SUCCESS` | A receipt or confirmed final state | Continue with the recorded result |
| `FAILED` | A definitive rejection or verified failure | Use the reason to choose a recovery |
| `UNKNOWN` | An attempt with no conclusive outcome | Look up the operation by its stable identifier |
| `PENDING` | An acknowledged operation still in progress | Wait or poll the existing operation |
| `CANCELLED` | Confirmation of cancellation and its effects | Reconcile any work already completed |

A timeout can be final for a transport attempt while the business outcome remains unknown. Cancelling a wait also says very little about a provider that has already committed. For a write I would want one stable operation ID, a defined place to check it and a provider that specifies what repeating it means. Where those guarantees are unavailable, I would stop and ask for review.

### One boolean can change the next turn

There is a concrete reason I care about the last few lines of an adapter. In [Dubbo’s generic tool handler at 28953c4](https://github.com/apache/dubbo/blob/28953c476b905f175ccd25b633a00b0a0091207c/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/tool/DubboServiceToolRegistry.java#L287-L311), the normal return constructs `CallToolResult(resultJson, true)`. The exception branch passes `false`. The second argument is `isError`.

![A normal RPC return carries isError true and an exception carries false in the inspected revision. A client might retry or continue incorrectly.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-flag-760x446.svg)

*Figure 9. The first two rows come from source. The last row depends on the client’s policy.*

[Issue #16722](https://github.com/apache/dubbo/issues/16722) and [PR #16723](https://github.com/apache/dubbo/pull/16723) already cover the inverted flag. I read the code and the proposed correction. I have not reproduced a duplicate order or an end-to-end agent retry. The narrower lesson is enough for me. A tool result is an input to the next decision, and a test that only checks the returned text can miss a contradictory signal.

Even a perfectly accurate `isError` cannot tell me whether the order exists after a lost response. That requires evidence from the business system.

## Which methods deserve to become tools?

If I can turn a thousand methods into a thousand tools, I still have to decide which ones the agent should see. Consider the example that kept bothering me.

```java
void updateStatus(Long id, Integer status);
```

Reflection can give me two types. Even with perfect parameter names, I still need to know what the ID identifies, what each status means, which transitions are legal and what else happens when a transition succeeds. I want to know who may request it, whether a person must confirm it and what a repeated request does.

![Five review questions cover task fit, meaning, constraints, execution binding and proof of completion.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-selection-760x540.svg)

*Figure 10. The method is a candidate. I would expose it only after I could explain a valid use and verify the outcome.*

This is where I would gladly write a small business adapter. I want to avoid maintaining a second copy of every DTO. I am happy to spend time making a consequential operation unambiguous. Both choices serve the same goal.

**Reuse the mechanics of a call. Be explicit about what the call means.**

## The line back to the agent loop

I used to think of the path from a Java method to a microservice in terms of reuse. Spring manages the object. Dubbo lets another process call it. The moment the caller becomes a model, I have to explain when to choose it. The moment the caller can keep going on its own, I have to explain when to stop.

![A Java method gains object management, remote invocation, service governance, a tool description and eventually a role in an agent workflow.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-layers-760x506.svg)

*Figure 11. My way of separating responsibilities. An application can adopt only the layers it needs.*

The connection to my work on [agent loops](https://github.com/teavamc/engineering-notes/wiki/agent-loop-evidence) and [skill evaluation](https://github.com/teavamc/engineering-notes/wiki/hermes-skill-evidence) is surprisingly direct. Suppose an agent retries after a timeout and sees a valid order on the next turn. What should it learn? The retry might have created the order. The original call might have created it. A lookup might have been sufficient.

If I record only the last successful response, I can teach the agent that retrying works while losing the evidence that would have told me whether it was necessary.

![A proposed agent loop takes a goal through tool execution and a Dubbo provider, then checks business evidence before evaluating and retaining a lesson.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-agent-evidence-760x541.svg)

*Figure 12. A proposed architecture inspired by Hermes, DeerFlow and Dubbo. I have tested the proxy boundary in this note. The full loop remains a design to evaluate.*

I would take six questions back to the code.

1. **Tool lifetime.** If I unexport and re-export a service while a client holds an old tool list, which provider and schema receive the next invocation?
2. **Result semantics.** Can the client distinguish a rejected request from a completed action whose receipt never arrived?
3. **Retries.** Can I count every provider attempt caused by one agent decision, including retries below the tool layer?
4. **Multiple applications.** When two applications share a framework, can shutting down one disrupt the other’s tools? [PR #16654](https://github.com/apache/dubbo/pull/16654) is a useful starting point.
5. **Tracing.** Can I follow one tool selection through the consumer and provider to a business outcome? This is why I care about [observation filters](https://github.com/apache/dubbo/pull/16721).
6. **Schema evolution.** If an enum changes while a conversation is running, when does the agent learn which values the provider accepts? [PR #16660](https://github.com/apache/dubbo/pull/16660) connects the advertised enum names to the accepted arguments.

I came into this wondering how much code I would have to write to give an agent access to a remote method. For the typed proxy I tested, the most satisfying line of code was the one I could leave alone.

```java
method.invoke(bean, args);
```

The work I want to do next starts after that line returns, or fails to return.

**The agent loop chooses what to try next. The business system holds the evidence of what actually happened. I want the two to stay connected.**
