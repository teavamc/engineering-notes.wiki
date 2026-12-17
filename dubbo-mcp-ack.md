# How a 43-byte Dubbo reply broke initialize() in the MCP Java SDK

Engineering diary · 17 December 2026 · [Dubbo #16748](https://github.com/apache/dubbo/pull/16748) · [Issue #16749](https://github.com/apache/dubbo/issues/16749)

I got the Java client working with the wrong HTTP status. When I fixed the status, the client hung for twenty seconds.

I want to remember the version in the middle. The final diff has a small helper called `acknowledgePost`. The name gives very little away.

## I wanted to see two tool names

In [my first Dubbo experiment](https://teavamc.github.io/notes/dubbo-agent-tools/), I called a Spring bean and checked which JVM had actually done the work. This time I wanted to see the other end of that arrangement. If I exported a perfectly ordinary Dubbo service, what would a Java MCP client discover?

My local Triple service had two tools, `get_order` and `count_orders`. One took an order ID and one took no arguments. Calling the provider through Dubbo’s generic caller returned `found-42`. I picked the MCP Java SDK version Dubbo itself used, 0.11.2. That seemed like a particularly boring choice. Good.

I didn’t get as far as the list. Here’s the exception, wrapped for a small screen.

```
IllegalArgumentException
Cannot deserialize
JSONRPCMessage:
{"status":"accepted"}
```

The word that bothered me was `accepted`. I could see the server accepting something. I couldn’t tell from the exception which message it had accepted.

## One Java call, two HTTP requests

I split the exchange up and sent the POSTs myself. The first one, `initialize`, came back with a session ID and the negotiated capabilities. I could take that session ID, ask for the tool list and get both names back. Yet the SDK threw inside `initialize()`.

There was a second POST inside that method. Once the client had the server’s capabilities, it sent `notifications/initialized` to say it was ready. That notification has no JSON-RPC request ID. The server still owes the HTTP client a response. The SDK has no outstanding JSON-RPC question for that response to answer.

![Within a single initialize call the first POST creates the session. The second POST returns a 43-byte event that prevents the SDK from listing tools.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-mcp-two-posts-760x468.svg)

*Figure 1. I could use the session with a raw client. The Java SDK stopped at the second reply, before my code ever called listTools().*

Here’s the entire body of that second reply, including the blank line at the end. Each line ends in a single LF.

```
event:response
data:{"status":"accepted"}
```

Forty-three bytes. Perfectly readable. The HTTP response was `200 OK` with `Content-Type: text/event-stream`. The SDK handed the event data to its JSON-RPC decoder, which had good reason to object. There’s no JSON-RPC message in there.

The [Streamable HTTP transport specification](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#sending-messages-to-the-server) gives a very precise answer for an accepted notification or an accepted JSON-RPC response. Return HTTP 202 with an empty body.

Then I opened [the provider on the 3.3 branch](https://github.com/apache/dubbo/blob/c65865be42caae21e5e69d696c28853afa7e6486/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/transport/DubboMcpStreamableTransportProvider.java#L397-L432). It already set 202.

## The fix I would have shipped with one less check

After setting the status, the provider called `onNext` with a server-sent event. Triple sent the streaming response as HTTP 200. A test watching only the call to `setStatus` could have congratulated me on the original code.

I took out the event and completed the observer. I got my two names. I even called `get_order` and got `found-42` back. Had I stopped at the Java output, this would have been a very short afternoon.

The raw response was an empty **200**. I’d made one client happy and still missed the status required by the spec.

I tried carrying 202 through Triple’s HTTP result path and completing the observer. The response now had the right status and zero bytes. The SDK waited 20,000 milliseconds. I had spent all that effort sending the client nothing. Now it was waiting for something.

![Four versions of the same acknowledgement. Empty 200 let the SDK proceed, empty 202 with an event stream timed out, and empty 202 without that header worked.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-mcp-ack-trials-760x490.svg)

*Figure 2. These are four selected local runs of the notification POST. Each row keeps the provider method and Java client the same. The middle two rows are experiments.*

The remaining header was `text/event-stream`. I’d left the client expecting an event. I cleared the encoder’s content type for this acknowledgement, kept the 202 and the empty body, and ran the same Java client again. Both names came back.

## Why a successful acknowledgement calls onError

That line would make me stop in code review too. In [the patch](https://github.com/apache/dubbo/pull/16748/files), the session has already accepted the message by the time it enters the helper. The transport uses the observer’s `onError` path to pass an `HttpResult` payload to Triple. The payload carries HTTP 202 and clears the content type. The helper then completes the observer. Sending an ordinary event here would put us right back on the streaming path.

I wanted the tests to make the limit of that decision obvious. An accepted client response takes the same path as an accepted notification. A rejected response must never get the 202. A request such as `tools/list` still needs its event stream. Clearing the header globally would have broken the very call I’d spent the afternoon trying to reach.

On both JDK 17 and 21, the two acknowledgement tests failed against [c65865be](https://github.com/apache/dubbo/commit/c65865be42caae21e5e69d696c28853afa7e6486). The other 91 passed. With [c38038b](https://github.com/teavamc/incubator-dubbo/commit/c38038b1e02c0cd7fb55ff3763cc461938dcbd2e), all 93 passed on each JDK.

I also ran the SDK in fresh JVMs with the default settings and with `openConnectionOnStartup(false)` on each JDK. Before the change, all four stopped at the decoder. Afterward all four listed both tools and returned the text `found-42`. I’m being picky about “the text” here. The result also contained `isError=true`, which [#16723](https://github.com/apache/dubbo/pull/16723) handles separately.

## A qualification I nearly lost in the test summary

I measured an empty 202 over HTTP/1.1 and HTTP/2. That sentence is accurate for the notification POST. I had to use HTTP/1.1 to get the session ID in the first place. When I asked curl to do the whole thing over HTTP/2, it objected to an uppercase letter in a header on the very first response.

I kept the session ID. If I could use it to get past initialization, I could send a tool call over HTTP/2 and check the provider log independently. That’s how I ended up with [an order ID on the server and no result on the client](https://teavamc.github.io/notes/dubbo-mcp-http2/).

I’ve kept the empty 200 in my notes. It’s the version I’m most likely to write again.
