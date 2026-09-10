# Embedding

## Zig

```zig
var image = try pa.Image.init(allocator, io, "./example");
defer image.deinit();

var agent = try pa.Agent.init(allocator, io, .{
    .identity = identity,
    .mounts = mounts,
});
defer agent.deinit();

const output = try agent.call(allocator, &image, .{
    .module = "agent",
    .members = &.{ "api", "chat" },
}, input);
defer allocator.free(output);
```

The output allocator is explicit: the caller owns and frees returned bytes with that allocator. Allocators supplied to calls or batch eval jobs that execute concurrently must support concurrent use.

An Image is immutable after initialization and must outlive every call borrowing it. An Agent may call the same Image concurrently. `Agent.deinit` requires all calls to have settled.

An Identity is opaque stable actor metadata. If omitted, PA generates one; the embedder persists it when continuity matters.

## Mounts

A mount is callback data:

```zig
const mount: pa.Mount = .{
    .name = "clock",
    .context = context,
    .load = loadClock,
};
```

The callback runs on first public `require("clock")` in each eval state and must push exactly one Lua value. It receives the detached public environment as a Lua stack index so a loader can assign `_ENV` before executing Lua. Its context must outlive the Agent.

Mounts are eval-only non-source modules. Source `.lua` and `.md` files belong to Images; mounts never become Image inputs or private package modules.

## Hotswapping and cancellation

PA does not reload or publish code. The embedder initializes a new immutable Image and selects it for subsequent calls. Calls already in flight continue borrowing the Image selected at entry. The embedder owns any watcher, atomic pointer, generation map, or retirement policy it needs.

`pa.self()` remains pinned to the current call's Image.

Cancellation belongs to the `std.Io` task executing `Agent.call`. PA owns no scheduler, public Future, or cancellation source. Native callbacks and Lua hooks preserve `error.Canceled`; batch eval owns and settles every private Future before borrowed storage is released.

## Effect 4 SDK

```ts
const agent = yield* make({
  binary: "./zig-out/bin/agent",
  source: "./example",
  mounts,
})

const output = yield* agent.call({ module: "agent" }, input)
```

`make` uses Effect `Crypto` to generate an Identity when one is not supplied. Calls require Effect's `ChildProcessSpawner` service. Platform packages provide that service; SDK code imports no Deno, Node, Bun, FFI, or pointer APIs.

Each SDK call runs one scoped `agent call <source>` process. Effect interruption closes the scope and terminates the process. Calls have no persistent native handle and require no `close()` method.

The process protocol uses little-endian length-prefixed binary frames. Its initial request carries the Identity, limits, mount names, entry path, and input. Result and mount messages are tagged. Mount requests carry IDs, so concurrent eval mounts remain concurrent and replies may arrive in any order.

The checked-in Deno import map pins the Effect 4 release candidate used by this repository. Deno can provide a compatible process service through its Node compatibility support; other runtimes provide their own Effect platform layer.

## Distribution

The default build links the vendored Lua statically. `-Dsystem-lua=true` instead links an ABI-compatible dynamic system Lua 5.5 installation, which is appropriate when native Lua modules must resolve against the same Lua library.
