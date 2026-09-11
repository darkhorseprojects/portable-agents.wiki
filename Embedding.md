# Embedding

## Zig

```zig
var image = try pa.Image.init(allocator, io, "./example");
defer image.deinit();

var agent = pa.Agent.init(allocator, io, .{ .identity = identity });
defer agent.deinit();

const output = try agent.call(allocator, &image, .{
    .module = "agent",
    .members = &.{ "api", "chat" },
}, input, mounts);
defer allocator.free(output);
```

The output allocator is explicit. Allocators supplied to calls or concurrent
batch Eval jobs must support concurrent use. Lua byte and step limits apply to
each fresh state; a batch multiplies those limits and its possible concurrent
mount calls.

An Image is immutable and must outlive every call borrowing it. An Agent may
call the same Image concurrently. `Agent.deinit` requires all calls to have
settled.

An Identity is opaque stable actor metadata. If omitted, PA generates one; the
embedder persists it when continuity matters.

## Bound interfaces and mounts

A Binding selects one Agent, Image, Entry, and mount set:

```zig
var peer = other.bind(&other_image, .{ .module = "agent" }, other_mounts);
const mount: pa.Mount = .{
    .name = "peer",
    .interface = peer.interface(),
};
```

A Binding owns nothing and must remain stable while its Interface is reachable.
Its Agent, Image, Entry member slices, and mount slices must outlive every call
through it.

A mount is a named bound Interface selected for one invocation.
`require("peer")` in Eval returns a genuine callable PA interface proxy. The
target package remains isolated in its own Agent call; only bytes and the target
Identity cross the boundary. Additional target entries are mounted explicitly
under additional names.

A capability provider can be a small Image whose entry file returns
`pa.interface`. Binding that provider is identical to binding another Agent.

Mounts are Eval-only and never enter private `package.preload`. Passing mounts
per call lets the embedder choose authority and construct calls in either
direction between independently owned Agents.

## Hotswapping and cancellation

PA does not reload or publish code. The embedder initializes a new immutable
Image and selects it for subsequent calls. Calls already in flight continue
borrowing the Image selected at entry. The embedder owns any watcher, atomic
pointer, generation map, or retirement policy it needs.

`pa.self()` remains pinned to the current Agent, Image, Entry, and invocation
mounts.

Cancellation belongs to the `std.Io` task executing `Agent.call`. PA owns no
scheduler, public Future, or cancellation source. Native calls and Lua hooks
preserve `error.Canceled`; batch Eval owns and settles every private Future
before borrowed storage is released.

## Effect 4 SDK

```ts
const peer = other.interface({ module: "agent" });
const output = yield * agent.call(
  { module: "agent" },
  input,
  [{ name: "peer", interface: peer }],
);
```

`make` uses Effect `Crypto` when Identity is omitted. Calls require Effect's
`ChildProcessSpawner`; platform packages provide it. The SDK imports no Deno,
Node, Bun, FFI, or pointer APIs.

Each call runs one scoped `agent call <source>` process. Effect interruption
terminates that process and any mounted Agent calls running in its scope. Calls
have no persistent native handle and require no `close()` method.

The process protocol is duplex newline-delimited JSON. Arbitrary bytes and
Identities use standard padded base64. Mount requests carry IDs, so concurrent
Eval mounts remain concurrent and replies may arrive in any order. In
`agent call`, stdin and stdout are exclusively protocol streams: private Lua and
its dependencies must not read stdin or write stdout; diagnostic output uses
stderr. This restriction does not apply to direct Zig embedding.

The checked-in Deno import map pins the Effect 4 release candidate used by this
repository. Other runtimes provide their own compatible Effect platform layer.

## Distribution

The default build links vendored Lua statically. `-Dsystem-lua=true` instead
links an ABI-compatible dynamic system Lua 5.5 installation for native Lua
modules resolving against the same library.
