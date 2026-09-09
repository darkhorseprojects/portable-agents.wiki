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

Cancellation belongs to the `std.Io` task executing `Agent.call`. PA owns no scheduler, Future, or cancellation source. Native callbacks and Lua hooks preserve `error.Canceled`; batch eval settles every launched task before releasing storage.

`Agent.deinit` requires all concurrent calls to have settled.
