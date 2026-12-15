[All reports](https://github.com/teavamc/bugfix-reports/wiki) · [Apache Dubbo](https://github.com/teavamc/bugfix-reports/wiki/dubbo)

# When a successful Triple request lost its trace

By [teavamc](https://github.com/teavamc)

Apache Dubbo · 2026-12-15 · [PR #16721](https://github.com/apache/dubbo/pull/16721) · **Open for review**

The same Triple request returned a correct response on Spring Boot 3 and 4. On Boot 4, however, the Zipkin receiver saw no server span. The app could still export a span created manually, so the next step was to check whether Dubbo ever started an observation for the request.

## Before the fix

With the separate Boot 4 startup guard held constant, the HTTP/JSON call reached the provider and returned successfully. On Boot 4.0.6 with Micrometer 1.16.5, the business method had no current span, the observation witness recorded zero starts and stops, and the local receiver saw no RPC span. Boot 3.5.16 with Micrometer 1.15.12 produced a server span for the same call.

## Root cause

Both observation filters used an internal Micrometer class, `NoopObservationRegistry`, as their default activation condition. Micrometer 1.16 no longer ships that class. Dubbo's SPI loader skipped the filters silently even though the public `ObservationRegistry` API was still available. On the server, the span was never created.

## After the fix

[The patch](https://github.com/apache/dubbo/commit/d877d45f49424a522daae04e075cff3b3bca07e9) changes both activation checks to use the public `ObservationRegistry` type. No exporter, sampling, or dependency versions changed. On Boot 4 the server observation started and stopped once. The local Zipkin receiver captured exactly one `SERVER` span whose trace ID matched the one seen inside the provider.

## Verification and limits

| Check | Before | After |
| --- | --- | --- |
| Micrometer 1.16.5, default SPI activation | Neither filter activated (0/2) | Provider and consumer both activated (2/2) |
| Boot 4.0.6, Triple HTTP/JSON with Brave | Valid response, no server span | Valid response, one matching server span |
| Boot 3.5.16 / Micrometer 1.15.12 | Server span delivered | Server span delivered; activation tests passed (2/2) |

The targeted Maven reactor also passed the two tests on JDK 21. The span check used a local Zipkin-compatible receiver and the relevant servlet auto-configuration from [#16360](https://github.com/apache/dubbo/pull/16360), not that PR's full build. I verified consumer filter activation, not native client span delivery. The PR targets Dubbo `3.3` independently. The separate Boot 4 Zipkin startup issue remains tracked in [#16680](https://github.com/apache/dubbo/issues/16680).
