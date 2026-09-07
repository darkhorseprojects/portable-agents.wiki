# Embedding

```zig
var agent = try pa.Agent.init(allocator, io, config);
defer agent.deinit();

const invocation = try agent.invoke(invocation_allocator, input, null);
defer invocation.destroy(invocation_allocator);

while (true) switch (try invocation.@"resume"()) {
    .yielded => |bytes| consume(bytes),
    .returned => |bytes| {
        consume(bytes);
        break;
    },
};
```

`Agent` owns durable configuration, host grants, identity material, and one image reference. The caller supplies the allocation strategy for each invocation and destroys it with the same allocator. A frame remains valid until the next resume or destruction.

## Lua API

Trusted states expose `pa.require`, `pa.run`, named host grants, imported handles, and `pa.self`. Eval states omit `pa.run` and coroutine support, can require only `public.*`, and see only grants configured with `eval = true`.

`pa.run(source, input)` returns bytes. `pa.run({a, b, c}, input)` starts independent `std.Io` tasks, waits for every task, and returns outputs in input order.

## Cancellation

Cancellation belongs to the `std.Io` task executing `Invocation.@"resume"`. Cancel that task's `Future` or `Group`; PA does not own a scheduler or expose a competing partial-cancellation API.

Each Invocation owns one atomic latch that records cancellation observed by its Lua hook or a native filesystem, HTTP, process, Router, or Eval boundary. This preserves `error.Canceled` across Lua unwinding. Cancellation is terminal, and all launched Eval jobs settle before their borrowed memory is released.

## CLI framing

`pa run <dir>` handles one request; `pa serve <dir>` handles requests until EOF. Requests are a little-endian `u32` length followed by bytes. Responses are a one-byte kind (`0` yield, `1` return), a little-endian `u32` length, and bytes. `sdk/mod.ts` implements a one-shot `Uint8Array` call.
