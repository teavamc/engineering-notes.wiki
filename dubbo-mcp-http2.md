# Dubbo finished 20 tool calls. My HTTP/2 client got zero results.

Engineering diary · 17 December 2026 · [Dubbo #16750](https://github.com/apache/dubbo/pull/16750) · [Issue #16751](https://github.com/apache/dubbo/issues/16751)

```
COMPLETED h2-731 found-h2-731
```

I added that line to a little wrapper around my provider. It prints **after** the lookup returns. I wanted to be very sure of the tense of that verb.

Here’s what curl had to say about the same order. I’ve wrapped the output here.

```
curl: (92) Invalid HTTP
header field was received:
frame type: 1, stream: 1,
name: [Content-Type],
value: [text/event-stream]
```

It’s a lookup. I could run it again all afternoon. What bothered me was how reasonable “try again” would look to an agent with access to just the second log.

## I’d already seen this error once

While [working on the Java SDK handshake](https://teavamc.github.io/notes/dubbo-mcp-ack/), I tried to initialize an MCP session over cleartext HTTP/2. curl rejected `Content-Type` on the first reply. Node’s HTTP/2 client reported `NGHTTP2_PROTOCOL_ERROR`.

That failure is inconvenient for an experiment about tool execution. No usable session ID, no tool call, nothing to count. I could fix the first header and move on, but then I’d be measuring code I’d already changed.

I went back to the unmodified [3.3 checkout](https://github.com/apache/dubbo/commit/c65865be42caae21e5e69d696c28853afa7e6486). I sent `initialize` and `notifications/initialized` over HTTP/1.1, took the session ID and switched to HTTP/2 for `tools/call`. Same local Triple server, same endpoint, one POST. No retries. That let me reach the tool on the original code.

![HTTP/1.1 establishes the session. With that session, one HTTP/2 request reaches the provider. The lookup returns and curl rejects the response headers.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-mcp-order-760x492.svg)

*Figure 1. The protocol switch is part of my test setup. A client starting on HTTP/2 alone failed earlier, at initialization.*

I saved curl’s partial output for `h2-731`. This is all of it.

```
HTTP/2 200
te: trailers
cache-control: no-cache
```

I love that little 200. A log counting HTTP statuses could put this call in the success column. A log counting provider returns would agree. I still couldn’t tell you the value of the order from anything the client received.

## The second error was better than the first

[The transport provider](https://github.com/apache/dubbo/blob/c65865be42caae21e5e69d696c28853afa7e6486/dubbo-plugin/dubbo-mcp/src/main/java/org/apache/dubbo/mcp/transport/DubboMcpStreamableTransportProvider.java#L422-L433) sets a handful of headers before streaming a JSON-RPC result. I lowercased the names. Node initialized. Then I asked it for the tool list.

Another protocol error. curl was more talkative.

```
name: [connection],
value: [keep-alive]
```

That was a good failure. It told me precisely what my first edit had bought me. The initial reply used `Content-Type`. The streaming branch added `Connection` as well. I’d spelled a forbidden header correctly.

[RFC 9113 §8.2.1](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2.1) requires lowercase field names. [Section 8.2.2](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2.2) forbids connection-specific fields including `Connection`. Dubbo’s HTTP/1.1 codec already handles keep-alive. I removed that line in the MCP provider, used Dubbo’s lowercase constants for content type and cache control, and lowercased the CORS field. I left the tool alone.

![The baseline and lowercase-only versions deliver none of the twenty completed lookups. With Connection removed as well, all twenty matching results arrive.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-mcp-delivery-760x452.svg)

*Figure 2. Each row is a separate set of twenty calls. In each run I used the same ten order IDs on JDK 17 and again on JDK 21. The dots count results I could match to their requests.*

## What I counted as a result

I sent `h2-731` through `h2-740` once each per JVM. For every order ID I checked the provider entry and the value returned by the lookup. On the client I read the SSE data, matched the JSON-RPC ID and checked the returned text against that order. For the first call, those are three different values.

| What I looked up | What I recorded |
| --- | --- |
| Business argument | `order_id = h2-731` |
| JSON-RPC request and response ID | `2` |
| Text expected from the provider | `found-h2-731` |

With [the header patch](https://github.com/apache/dubbo/pull/16750/files), curl exited cleanly. I could account for every order on both JDKs. Node also made it through initialization, discovery and a call on HTTP/2. Over HTTP/1.1 the stream still carried `keep-alive`, `no-cache` and the CORS header.

Then I read the rest of the first result.

```
{
  "content": [{
    "type": "text",
    "text": "found-h2-731"
  }],
  "isError": true
}
```

There are days when a boolean feels quite personal.

## I borrowed another contributor’s fix for one experiment

[#16723](https://github.com/apache/dubbo/pull/16723) corrects an inverted flag in the generic tool adapter. I wanted to know exactly how much of my result it explained. I ran ten more lookups per configuration on JDK 17 with that change applied locally.

With the flag corrected and the original headers, the provider completed ten calls. curl received zero results. With both changes, ten arrived and all ten carried `isError=false`. I kept the flag change out of my PR.

![The HTTP/2 transport determines whether a result arrives. Once it arrives, the generic adapter determines whether the result says the tool failed.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/dubbo-mcp-flag-760x430.svg)

*Figure 3. These are the JDK 17 runs only. The rows using the original adapter reuse the JDK 17 measurements from Figure 2. A missing payload gives me no flag to inspect.*

That distinction matters to the title of this note. “Twenty delivered” is a statement about the bytes and their contents. A client that respects `isError` still has a reason to report a failure with my patch alone.

## What went into the PR

Three new tests exercise the MCP SDK against Dubbo’s transport. They cover the session headers, the tool list and a counting tool that returns `call-1`. For that last case I check the call count and the generated result before checking the headers. If the headers regress, I want to know the tool already ran. curl and Node were separate local checks against a running Triple server.

On each of JDK 17 and 21, the original code passed 89 of 92 tests. The lowercase experiment on JDK 17 passed 90. Initialization had recovered. The two streaming tests still failed. [c3df201](https://github.com/teavamc/incubator-dubbo/commit/c3df2012ce3c4225a7dc30491460b37f8ea7c60d) passed all 92 on each JDK.

I also tried this with my [earlier acknowledgement patch](https://github.com/apache/dubbo/pull/16748). The client got its empty 202 and the tool result, but one of my own tests insisted on the literal spelling `Content-Type`. Making that check case-insensitive locally brought the combined suite from 95 to 96 passes out of 96. I still want the HTTP/2 tests to insist on lowercase. The earlier test only needs to know that a normal request keeps streaming.

## What I’d let the agent do next

In [LocalMCP](https://teavamc.github.io/notes/localmcp-java-reflection-spring-ai/) I liked how little code it took to turn a method into a tool. I still do. What I can’t get from a method signature is permission to repeat the business operation.

For this lookup I’d let the loop retry. For a write I’d first want a way to ask the service what happened to the original operation. If the service supports an idempotency key, I’d keep that key across attempts. If it offers neither a status lookup nor a safe replay contract, I’d leave the outcome unknown and ask for a decision. Reusing the JSON-RPC ID `2` on its own buys me no such guarantee.

I didn’t issue a write or see a duplicate in this experiment. I had the luxury of reading both logs. If I gave the agent only curl’s output and asked how many times my provider ran, I’d want it to say “I don’t know.” That answer would have been more useful to me than a confident zero.
