# Embedding

## Public model

```zig
var agent = try pa.Agent.init(allocator, io, .{
    .source = "./example",
    .identity = identity,
    .mounts = mounts,
});
defer agent.deinit();

const output = try agent.call(allocator, .{
    .module = "agent",
    .members = &.{ "api", "chat" },
}, input);
defer allocator.free(output);
```

The output allocator is explicit: the caller owns and frees the returned bytes with that allocator. Allocators supplied to concurrently executing calls or batch eval jobs must support concurrent use.

An Identity is opaque stable actor metadata. If omitted, PA generates one; the embedder is responsible for persisting it when continuity matters.

## Mounts

A mount is plain callback data:

```zig
const mount: pa.Mount = .{
    .name = "clock",
    .context = context,
    .load = loadClock,
};
```

The callback runs on first public `require("clock")` in each eval state and must push exactly one Lua value. It receives the detached public environment as a Lua stack index so Lua/Markdown-backed loaders can assign `_ENV` before execution. Its context must outlive the Agent. Mounts are eval-only and are not source modules or Image inputs.

## Reload and cancellation

Every `Agent.call` scans and fingerprints source. A changed package is compiled as a whole and published only after successful compilation. Existing calls remain pinned to their Image.

Cancellation belongs to the `std.Io` task executing `Agent.call`. PA owns no scheduler, public Future, or cancellation source. Native callbacks and Lua hooks preserve `error.Canceled`; batch eval uses parent-owned private Futures and settles every launched task before releasing storage.

`Agent.deinit` requires all concurrent calls to have settled.

## C ABI and Deno

The installed `libportable_agents` exports a byte-oriented ABI:

```text
pa_agent_open
pa_agent_identity
pa_agent_call
pa_result_free
pa_mount_reply
pa_agent_close
```

Agent and request handles are opaque. Inputs are pointer-length pairs. Call output and native error text are explicitly released with `pa_result_free`; the Deno adapter copies those bytes before releasing them.

`sdk/mod.ts` contains runtime-independent contracts. `sdk/deno.ts` opens the native library and runs open, call, and close as nonblocking FFI operations. `Agent.close()` rejects new calls, waits for existing calls, closes the native Agent, then closes callbacks and the dynamic library.

Deno mounts are byte-in/byte-out async callables. Native Lua calls notify a thread-safe `Deno.UnsafeCallback` with an integer request ID and then wait on a cancellation-aware `std.Io.Queue`. JavaScript copies the borrowed input before returning from the callback and later completes the request through `pa_mount_reply`. A stale reply carries no native pointer and is rejected as an unknown request.

The Deno API does not expose `AbortSignal`: abandoning a JavaScript Promise would not cancel the synchronous native ABI call. Effect is therefore not a base SDK dependency or adapter in this version.

## Distribution

Static Lua remains the default. Release artifacts are stripped. With `-Dshared-lua=true`, the build installs `liblua` beside `libportable_agents` and records only origin-relative runtime paths. `-Dsystem-lua=true` instead requires an ABI-compatible system Lua.
