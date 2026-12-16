# Distributed Systems

I trace how services share resources and recover from partial failures.

## Engineering notes

- [Five Dubbo approvals in seventeen seconds, and two releases I nearly skipped](https://github.com/teavamc/engineering-notes/wiki/dubbo-earthchen-diary) — Five reviews led me back to two untested Micrometer versions and an exception hidden by cleanup.
- [Why Dubbo reported a connection failure after both invokers were ready](https://github.com/teavamc/engineering-notes/wiki/dubbo-xds-fixture) — I kept two cold JVMs running past the timeout and compared discovery state with the connection errors that followed cleanup.
- [Why two unrelated Dubbo PRs failed at line 141](https://github.com/teavamc/engineering-notes/wiki/dubbo-xds-line-141) — Two JDKs failed at the same assertion. I paused the metadata worker to see exactly what the test could observe.
- [Why two Dubbo registrations held three exporter references](https://github.com/teavamc/engineering-notes/wiki/dubbo-exporter-lifetime) — I used a barrier and a latch to separate a lost release on JDK 8 from a retiring exporter that both JDKs could still acquire.

[All research notes](https://github.com/teavamc/engineering-notes/wiki/Research-Notes)
