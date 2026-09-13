# Embedding

## Zig

```zig
var agent = try pa.Agent.init(allocator, io, "./example", "entry", .{});
defer agent.deinit();

const output = try agent.call(allocator, input, config, &.{.{
    .name = "peer",
    .agent = &peer,
    .config = peer_config,
}});
defer allocator.free(output);
```

The initialization allocator backs the compiled Image and `std.http.Client`; it
must be thread-safe. The call allocator must also support concurrent batch Eval.

An Agent owns its Image, configured entry, HTTP client, and limits. Config and
Imports are borrowed until the call's Futures settle. Agents may be called
concurrently. All calls must finish before `Agent.deinit`.

Trusted `require` uses standard Lua package searchers after Image and Import
preloads. The embedder's working directory, environment, `package.path`, and
`package.cpath` therefore affect third-party dependency loading. Replacing an
Image means constructing and retiring an Agent.

## Effect 4 SDK

```ts
const agent = yield * make({
  sourceDir: "./example",
  entryModule: "entry",
});
const output = yield * agent.call(input, config, [{
  name: "peer",
  agent: peer,
  config: peerConfig,
}]);
```

Calls require `ChildProcessSpawner`; the SDK imports no runtime-specific or FFI
API. The executable defaults to `portable-agent`. Each call starts one scoped
`portable-agent call` process, writes one JSON request, closes stdin, and reads
one JSON result. Scope interruption terminates the process group and escalates
to a forced kill after one second. Callers choose any wall-clock timeout.

Input, config, and result bytes use padded base64. Protocol version 4 stores the
source directory, entry module, and limits on each distinct Agent record. Flat
Imports refer to those records by index. The root Agent's executable runs the
call. Omitted limits use binary defaults.

## Distribution

The default build produces `portable-agent` with vendored Lua linked statically.
`-Dsystem-lua=true` links an ABI-compatible dynamic Lua 5.5 installation.
