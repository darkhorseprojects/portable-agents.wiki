# Authority and calls

An Agent call resolves an ordinary Lua path under a protected Lua call:

```text
value = require(entry.module)
value = value[entry.members[0]]
value = value[entry.members[1]]
```

The final value must have been created by `pa.interface(call, modules?)`.
Interfaces are ordinary callable tables. Their string fields are the exact
modules offered to generated Eval code; hidden PA metadata carries the
represented Agent Identity.

Private Lua obtains raw machine primitives with:

```lua
pa.fs(root)
pa.http(origin)
pa.process(executable)
```

Private code narrows these primitives with closures and publishes only
deliberate wrappers. PA does not infer application policy.

Eval authority is exactly:

```text
selected interface string fields
+ invocation mounts
```

A mount names a bound Interface. Public `require` returns a callable proxy
marked with the target Interface's Identity. `identity(value)` reveals that
opaque Identity without granting another operation. Mounting an Interface
transfers neither its Image nor its private package; calls return to the owning
embedder or Agent.

Eval receives no ambient `pa`, private `_G`, private `package`, filesystem
searchers, native loader, `io`, `os`, `debug`, `load`, `pcall`, `getmetatable`,
or coroutine facility. Its `math`, `string`, `table`, and `utf8` libraries are
detached copies; `string.dump` is omitted. A published value may intentionally
close over private authority; that reachable closure is the grant.

`pa.self()` returns a callable interface for the current Agent, Entry, Image,
and invocation mounts. Calling it performs another isolated call pinned to those
values.

`pa.process(executable)` freezes the absolute executable path and never invokes
a shell, but it does not pin the executable object: the operating system
resolves the path on every run. The executable runs with the PA process
credentials, inherited environment, and working directory; private Lua must
treat that behavior as granted authority.

Native representation transitions are validated before use. Filesystem roots,
relative path components, process executables, and argv elements cannot contain
embedded NUL. HTTP origins and relative request targets cannot contain literal
ASCII controls, space, or DEL; correctly percent-encoded URI data remains valid.

PA core contains no routing, service discovery, remote identity verification,
reload publication, or source watcher. The Effect SDK mediates mounted Interface
calls over its local scoped process protocol; network transport remains an
application concern.
