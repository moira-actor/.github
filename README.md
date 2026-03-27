# Moira

**A distributed actor system for MoonBit, built from composable, general-purpose components.**

Moira (摩伊拉) is named after the three Fates of Greek mythology — the goddesses who spin, measure, and cut the thread of life. In Moira, actors follow the same cycle: spawn is the spinning, supervision is the measuring, stop is the cutting.

## Philosophy

Moira is not a monolithic framework. It is a collection of small, focused libraries that can be used independently or composed together into a full actor system.

- **Components first, actor system second.** We build general-purpose async primitives (queues, timers, codecs, transports, metrics) that are useful on their own. The actor runtime consumes them via explicit dependency injection.
- **No magic, no globals.** Every dependency is injected at construction time. You choose the mailbox strategy, the timer implementation, the serialization format. Swap any layer without touching the rest.
- **Incremental adoption.** Use `moira-mailbox` as a standalone async queue. Use `moira-transport` as a standalone TCP framing library. You don't need the actor system to get value from these components.

## Architecture

```
moira-common         Shared types + trait definitions (the contract layer)
     ↑
     │ implement traits
     │
┌────┴──────────────────────────────────┐
│  Generic components (actor-agnostic)  │
│  mailbox · timer · codec              │
│  transport · metrics                  │
└────┬──────────────────────────────────┘
     │ injected via traits
     ↓
┌───────────────────────────────────────┐
│  Actor system                         │
│  core · testkit · ask · registry      │
│  remote · membership · sharding · ... │
└───────────────────────────────────────┘
```

## Repositories

### Foundation

| Repo | Description |
|------|-------------|
| **moira-common** | Value types, error types, and trait definitions shared across all libraries |

### Generic Components

These libraries are actor-agnostic. Each is independently useful.

| Repo | Description |
|------|-------------|
| **moira-mailbox** | Async message queue with backpressure strategies (FIFO, bounded, drop-oldest, drop-newest) |
| **moira-timer** | Timer and scheduler (single-shot, periodic, cancellable) |
| **moira-codec** | Message envelope and serialization framework |
| **moira-transport** | TCP framing, heartbeat, reconnection, and backpressure |
| **moira-metrics** | Counters, gauges, and histograms for application observability |

### Actor System

These libraries compose the generic components into an actor runtime via dependency injection.

| Repo | Description |
|------|-------------|
| **moira-core** | Local actor runtime with spawn, tell, stop, watch, supervision |
| **moira-testkit** | TestProbe, mock components, and deterministic testing utilities |
| **moira-ask** | Request-reply pattern with timeout and cancellation |
| **moira-registry** | Local actor name registration and lookup |
| **moira-remote** | Cross-node actor communication |
| **moira-membership** | Cluster node membership and failure detection |
| **moira-router** | Message routing strategies (round-robin, random, consistent hash) |
| **moira-sharding** | Entity sharding, placement, and rebalancing |
| **moira-persistence** | Event sourcing and snapshot storage |
| **moira-delivery** | At-least-once delivery guarantees |

## Quick Start

```moonbit
// Pick your components
let system = ActorSystem::new({
  mailbox_factory: fn() { FifoMailbox::new(1024) },
  timer: HashedWheelTimer::new(),
  metrics: Some(InMemoryMetrics::new()),
})

// Define behavior
let greeter = system.spawn(name="greeter", fn(ctx, msg : String) {
  println("Hello, \{msg}!")
  ctx.same()  // keep current behavior
})

// Send messages
system.tell(greeter, "Moira")
```

## Status

Moira is in early development. We are building from the bottom up:

1. **moira-common** and **moira-mailbox** — in progress
2. **moira-timer** and **moira-core** — next
3. Everything else — later

## Language

Moira is written in [MoonBit](https://www.moonbitlang.com/), a language designed for WebAssembly and cloud-native applications. All libraries target both Wasm and native backends.

## License

MIT
