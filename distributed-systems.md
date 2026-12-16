# Distributed Systems

I trace how services share resources and recover from partial failures.

## Engineering notes

- [Why two Dubbo registrations held three exporter references](https://github.com/teavamc/engineering-notes/wiki/dubbo-exporter-lifetime) — I used a barrier and a latch to separate a lost release on JDK 8 from a retiring exporter that both JDKs could still acquire.

[All research notes](https://github.com/teavamc/engineering-notes/wiki/Research-Notes)
