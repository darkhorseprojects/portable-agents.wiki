# Authority and calls

An Agent call resolves a Lua `Target` under a protected call:

```text
value = require(target.module)
value = value[target.path[0]]
value = value[target.path[1]]
```

Ordinary indexing and metamethod behavior are intentional. The final value must have been created by `pa.capability(call, offers?)`.

A capability accepts bytes, returns bytes, and carries the `AgentId` of its actor. Offered values must be functions; `pa.capability` converts them to named capabilities. Arbitrary Lua tables, functions, userdata, registries, metatables, and allocator memory never cross a VM boundary.

Private Lua obtains raw mechanisms through `pa.fs(root)`, `pa.http(origin)`, and `pa.process(executable)`. Private code narrows them with closures and offers only deliberate capabilities. PA does not infer application policy.

Eval authority is exactly:

```text
selected capability offers
+ invocation grants
```

A Grant names a bound Capability. Eval `require(name)` returns its callable proxy, and `agentid(value)` reveals its opaque Agent ID. A granted call returns to the owning Agent or embedder; it does not transfer an Image or private package.

Every Eval source owns an independent restricted Lua VM and an independent trusted package VM containing its selected capability. Batch sources run concurrently. Eval receives no ambient `pa`, private globals, package searchers, filesystem or native loaders, `io`, `os`, `debug`, `load`, `pcall`, `getmetatable`, or coroutine facility. Its own math, string, table, and UTF-8 libraries cannot affect private state; `string.dump` is removed.

Lua instruction limits count VM instructions. Long-running C library calls are not a hard wall-clock sandbox. Process embedding can enforce a wall-clock limit by terminating `agent call`.

`pa.self()` returns a capability pinned to the current Agent, Image, Target, and invocation Grants. Calling it performs another isolated Agent call.

`pa.process(executable)` freezes the absolute path and never invokes a shell, but the operating system resolves that path on every run. It uses the PA process credentials, environment, and working directory.

Filesystem roots, relative path components, executables, and argv elements reject embedded NUL. HTTP origins and request targets reject literal ASCII controls, space, and DEL. Redirects and authority-changing request targets are rejected.
