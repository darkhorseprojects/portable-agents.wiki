# Embedding

## Zig

```zig
var image = try pa.Image.init(allocator, io, "./example");
defer image.deinit();

var agent = pa.Agent.init(allocator, io, .{ .agent_id = agent_id });
defer agent.deinit();

const output = try agent.call(
    allocator,
    &image,
    .{ .module = "agent", .path = &.{ "api", "chat" } },
    input,
    grants,
);
defer allocator.free(output);
```

The output allocator is explicit and must support concurrent use when calls or batch Eval run concurrently. Lua byte and instruction limits apply to each independent VM.

An Image is immutable and must outlive every call or bound capability borrowing it. An Agent may be called concurrently. `Agent.deinit` requires all calls to have settled.

An `AgentId` is opaque stable actor metadata. If omitted, PA generates one; persist it when continuity matters.

## Bound capabilities and grants

`Agent.bind` snapshots a Target and its Grants into Agent-owned storage and returns a Capability:

```zig
const peer = try other.bind(
    &other_image,
    .{ .module = "agent" },
    other_grants,
);
const grant: pa.Grant = .{ .name = "peer", .capability = peer };
```

The returned Capability remains valid until `Agent.deinit`. Its borrowed Image must remain alive. Calling it performs an isolated call against the pinned Agent, Image, Target, and Grants.

Grants are Eval-only and never enter the trusted package's `package.preload`. Passing them per call lets the embedder construct authority in either direction between Agents.

## Hotswapping and cancellation

PA does not reload or publish code. Initialize a new immutable Image and select it for subsequent calls. Calls already in flight continue borrowing their selected Image. The embedder owns watcher, publication, generation, and retirement policy.

`pa.self()` remains pinned to the current Agent, Image, Target, and Grants.

Cancellation belongs to the `std.Io` task executing `Agent.call`. PA owns no scheduler or public Future. Batch Eval settles every internal Future before borrowed storage is released.

## Effect 4 SDK

```ts
const peer = other.bind({ module: "agent" });
const output = yield* agent.call(
  { module: "agent" },
  input,
  [{ name: "peer", capability: peer }],
);
```

`make` uses Effect `Crypto` when `agentId` is omitted. Calls require Effect's `ChildProcessSpawner`; platform packages provide it. The SDK imports no Deno, Node, Bun, FFI, or pointer APIs.

Each call runs one scoped `agent call <source>` process. Effect interruption terminates that process and granted calls in its scope. Calls have no persistent native handle or `close()` method.

The protocol is bounded duplex newline-delimited JSON. Arbitrary bytes and Agent IDs use padded base64. Grant requests carry IDs, so concurrent requests may complete out of order. stdin and stdout are exclusively protocol streams; package diagnostics belong on stderr.

## Distribution

The default build links vendored Lua statically. `-Dsystem-lua=true` instead links an ABI-compatible dynamic Lua 5.5 installation.
