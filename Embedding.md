# Embedding

## Zig

```zig
var agent = try pa.Agent.init(allocator, io, "./package", "entry", .{});
defer agent.deinit();

const output = try agent.call(allocator, input, config, &.{.{
    .name = "peer",
    .agent = &peer,
    .config = peer_config,
}});
defer allocator.free(output);
```

The initialization allocator backs the Image and HTTP client and must be
thread-safe. The call allocator must support concurrent batch Eval. Agents may
be called concurrently, but all calls must finish before `deinit`.

## CLI

```text
agent check <source> <entry>
agent call
```

`check` compiles and resolves an Image. `call` reads one protocol request from
stdin and writes one protocol result to stdout.

## Effect SDK

```ts
const agent = yield* Agent.make({
  sourceDir: "./package",
  entryModule: "entry",
});

const output = yield* agent.call(input, config, [{
  name: "peer",
  agent: peer,
  config: peerConfig,
}]);
```

Each call starts one scoped `agent call` child process. Scope interruption
terminates the process group and forces it down after one second. Choose the
wall-clock timeout in the surrounding Effect program.

## Protocol

The CLI protocol is version 4. It carries source directories, entry modules,
limits, flat Import records, and padded-base64 input/config bytes. The root
Agent executes the request; Import records refer to other Agent records by
index. Results are padded-base64 output bytes or a named error.

## Distribution

The default build links Lua statically. `-Dsystem-lua=true` uses a dynamic ABI-
compatible Lua 5.5 installation. A distributed runtime must include the Lua
modules and native modules required by the package.
