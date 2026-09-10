# Authority and calls

An Agent call resolves an ordinary Lua path under a protected Lua call:

```text
value = require(entry.module)
value = value[entry.members[0]]
value = value[entry.members[1]]
```

The final value must have been created by `pa.interface(call, modules?)`. Interfaces are ordinary callable tables. Their string fields are the exact modules offered to generated eval code; hidden PA metadata carries the Agent Identity.

Private Lua obtains raw machine primitives with:

```lua
pa.fs(root)
pa.http(origin)
pa.process(executable)
```

Private code narrows these primitives with closures and publishes only deliberate wrappers. PA does not infer application policy.

Eval authority is exactly:

```text
selected interface string fields
+ runtime mounts
```

Eval receives no ambient `pa`, private `_G`, private `package`, filesystem searchers, native loader, `io`, `os`, `debug`, `load`, `pcall`, or coroutine facility. A published value may intentionally close over private authority; that reachable closure is the grant.

`pa.self()` returns a callable interface for the current Agent, Entry, and Image. Calling it performs another isolated call pinned to that same immutable Image.

`pa.process(executable)` freezes command selection and never invokes a shell, but it is not an operating-system sandbox. The selected executable runs with the PA process credentials, inherited environment, and inherited working directory; private Lua must treat that entire behavior as granted authority.

Native representation transitions are validated before use. Filesystem roots, relative path components, process executables, and argv elements cannot contain embedded NUL. HTTP origins and relative request targets cannot contain literal ASCII controls, space, or DEL; correctly percent-encoded URI data remains valid. These checks protect the operation selected by Lua rather than treating byte quotas as authority controls.

PA core contains no routing, RPC, signed handles, service discovery, remote identity verification, reload publication, or source watcher. External agent proxies are ordinary mount values supplied by the embedder.
