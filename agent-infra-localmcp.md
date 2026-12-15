# SpringAI上构建基于反射的LocalMCP实践与反思

在 SOFAAI 上做 Agent Infra 时，我把 Agent 的生命周期缩短到了一次请求。请求进来，读取 AgentConfig，按需构建 AgentInstance，执行结束后释放实例。这样做省去了为每个 Agent 单独管理服务端进程的成本。

有一部分对象的生命周期没有跟着变短。Agent 和业务代码仍在同一个 JVM 里，共享 Spring 的 ApplicationContext。每次重建 Agent 时，容器里已经有一批可以直接复用的业务 Bean。我的工作是从中选出允许当前 Agent 使用的方法，让模型知道怎么调，再把调用交还给 Spring 容器里的对象执行。

我把这套机制叫作 LocalMCP。回头看，整个实现里最短的一步是反射调用。真正影响后续扩展的是三个决定：工具定义从哪里来，哪些工具能进入本次请求，以及谁代表用户执行方法。

## 从 Bean 方法到工具定义

我用了两个注解。类上的 `@LocalMcp` 定义一组工具的命名空间，方法上的 `@LocalMcpTool` 标记可注册的工具。每个带类级注解的 Bean 对应一个 Server，`serverCode` 取类的全限定名。

同一个方法在这套设计里有两种表示。

![带注解的 Bean 方法对模型表现为名称、描述和输入结构，对执行器表现为容器中的 Bean 和反射调用目标](https://raw.githubusercontent.com/wiki/teavamc/engineering-notes/images/infra-method.png)

模型需要的是 `name`、`description` 和 `inputSchema`。执行器需要知道该调用哪个 Bean 的哪个方法。前一份信息可以序列化、存进数据库，后一份最终要回到运行中的 Spring 容器才能执行。

这里的 Server 只是我借用的命名。按 [MCP 的架构定义](https://modelcontextprotocol.io/specification/latest/architecture)，Server 是协议角色，一个进程可以承载多个 Server。LocalMCP 的本地调用没有 MCP Client 参与，也不经过初始化握手、工具枚举和调用的 JSON-RPC 交互。更准确地说，我做的是一个进程内能力注册表。

这个区别直接影响管理面的语义。停用一个 LocalMCP Server，改变的是数据库中的可用状态。Spring 容器里的 Bean 仍然存在。

## 启动时注册，请求时装配，调用时绑定身份

工具定义、授权范围和调用身份的变化频率不同。我把它们分别放在三个时机处理。

![应用启动时扫描注解并写入目录，请求到达时按授权构建回调，单次直调时注入身份并反射调用](https://raw.githubusercontent.com/wiki/teavamc/engineering-notes/images/infra-local.png)

### 启动时，代码决定工具定义

`LocalMcpScanner` 解析类和方法上的注解，随后由 `LocalMcpRegistry.registerSmart` 把元数据写入数据库。扫描过程还要处理定义迁移和孤儿记录清理，让目录随代码发布更新。

既然能从代码里拿到定义，为什么还要落库？因为管理面要查询和启停工具，请求进来时也要按授权范围查目录。我希望这些操作有统一的查询入口，同时避免同一个方法在代码和页面上各维护一份签名。

| 信息 | 由谁决定 | 什么时候变化 |
| --- | --- | --- |
| 工具定义和方法实现 | 代码与注解 | 代码发布时 |
| 目录中的工具元数据 | 启动扫描生成 | 扫描结果写入时 |
| 启停状态 | 管理面 | 管理操作发生时 |
| 当前 Agent 可用的工具 | 数字人和技能的授权范围 | 请求装配时解析 |

这个选择有代价。多实例启动扫描时，版本号和乐观锁能帮助处理并发写入，却不能保证所有运行实例在同一时刻加载了同一版代码。目录里存在一条记录，也不能单凭这条记录断定每个 JVM 都能执行对应的方法。

### 请求时，只装配授权范围内的回调

`AgentCapabilityCatalog.loadLocal` 先从数据库读取授权范围内的 `serverCode` 和工具，解析出当前请求的 `toolsScope`。接下来，`ToolCallbackLoader` 按类型分发。本地和远端工具各走自己的加载路径，加载失败时不会跨类型回退。

本地路径由 `LocalMcpCallbackLoader` 构建 `LocalMcpToolCallback`。我选的 Spring AI 扩展点是 [ToolCallback](https://docs.spring.io/spring-ai/reference/api/tools.html)。它恰好把前面说的两种表示放在同一个接口里。

| 接口方法 | 在 LocalMCP 里的职责 |
| --- | --- |
| `getToolDefinition()` | 提供工具名、描述和输入结构，供模型选择工具并组织参数 |
| `call(input, toolContext)` | 取得本次调用身份，按执行策略分发，返回工具结果 |

最后，`ReActExecutionPreparer` 通过 `withToolCallbacks(...)` 把回调交给 SOFAAI 的 ReAct 循环。LocalMCP、远端 MCP、知识工具和 Sandbox 工具可以进入同一份回调列表。我不需要为每种工具改一遍 ChatModel。

这里的顺序很重要。我先决定本次请求能用哪些工具，再向模型提供相应的定义。至于方法执行时代表哪个用户，仍要等到实际调用时处理。

### 调用时，反射执行已注册的方法

进入 `call(input, toolContext)` 后，回调从 `ToolContext` 或 `McpRequestContext` 中取得 `AgentInvocationContext`，将本次调用的用户和数字人身份写入线程上下文，再按 `executionPolicy` 选择 `DIRECT` 或 `SANDBOX`。这里沿着我最初做 LocalMCP 的 `DIRECT` 路径往下看。

`LocalMcpExecutor` 在当前 JVM 内反射调用对应的 Bean 方法。模型给出工具调用的输入，能够调用哪些方法已经由注解注册和请求装配限定。执行结束后，回调在 `finally` 中清理本次写入的身份信息。

我把身份放到单次调用里，有一个很实际的理由。Bean 可以在多个请求间复用，调用它的用户却会变化。方法属于哪个 Bean，和这次方法调用代表谁，是两个生命周期不同的问题。线程复用时，异常路径上的清理和正常返回时一样重要。

这条路径省掉的是本地工具分发中的网络往返和 MCP 协议编解码。工具输入仍需解析，业务方法内部也可能发起远程调用。

## 跨进程复用时，反射的边界在哪里

后来部分页面改走 Codex CLI，我开始从另一个 Harness 的角度重新看这套设计。即使把 Skill 说明和工具 Schema 都交给沙箱里的 Harness，它仍然拿不到原来 JVM 中的 Bean 引用。原先让我快速接入业务的条件，恰好也是这套执行方式的边界。

我为 LocalMCP 做了一层 MCP 网关，向外提供 `list`、`discover`、`describe` 和 `invoke`。外部 MCP Client 可以通过这组接口发现和调用本地能力。下图比较的是两条可用的调用路径，不代表所有页面都已接入网关。

![同一 JVM 内由 ToolCallback 进入本地执行器，外部 MCP Client 则通过 MCP 网关访问本地业务能力](https://raw.githubusercontent.com/wiki/teavamc/engineering-notes/images/infra-gateway.png)

网关改变了外部调用者访问能力的方式。工具依然由应用代码定义，目录依然由应用启动扫描生成。它解决了外部 Client 如何访问这个应用的问题，跨应用的能力发现和元数据治理依旧需要单独考虑。

## 回看这次设计

对于已经运行在同一个 Spring 容器里的业务能力，复用 Bean 是这套方案能快速落地的关键。Spring AI 的 `ToolCallback` 也让我可以沿用现有的 Function Calling 循环，把精力放在注册、授权和执行上。

回头看，工具标识的稳定性值得单独考虑。用类全限定名作为 `serverCode`，扫描时很自然，但一次 Java 包名调整也会改变这个标识。既然授权范围要按 `serverCode` 查询，重构类名时就得一起考虑目录迁移和授权关系。工具有了跨进程的消费者以后，对外标识是否还应该跟着实现类名变化？

另一个需要单独验证的问题是身份传递。本地回调能从当前调用上下文取得身份，外部 Harness 却没有这份线程上下文。工具能被发现、参数能被解析，都不足以说明这次执行应该代表谁。对我来说，这正是从进程内反射走向跨进程调用时，最需要重新审视的地方。

[返回 Agent Infra](https://github.com/teavamc/engineering-notes/wiki/agent-infra)
