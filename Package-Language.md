# Package language

An Image source directory contains `.lua` and `.md` files recursively. Paths become ordinary Lua module names:

```text
agent.lua          -> agent
internal/core.lua  -> internal.core
prompts/system.md  -> prompts.system
```

`Image.init` walks the directory, translates Markdown, rejects duplicate module names, and compiles every source module once to Lua bytecode. The resulting Image is immutable. `internal` is only a naming convention.

Each fresh call state installs Image modules into `package.preload`. Private source is trusted and receives all standard Lua libraries:

```lua
local core = require("internal.core")
local json = require("json")
```

Normal `package.loaded`, searchers, `package.path`, and `package.cpath` remain available. LuaRocks, Lux, pure Lua libraries, and ABI-compatible native modules are external Lua ecosystem concerns.

Private source may enumerate compiled Image modules with `pairs(package.preload)` and loaded modules with `pairs(package.loaded)`. Filesystem and native searchers are not enumerable catalogues; `package.searchpath` tests a known name.

## Interfaces

```lua
return pa.interface(main, {
    files = files,
    search = search,
})
```

An entry module may return nested tables containing multiple interfaces. A protected Lua resolver selects member paths with ordinary indexing and preserves Lua metamethod behavior. `pa.identity(interface)` returns the interface's opaque 32-byte Identity.

## Eval

```lua
local one = pa.eval(source, input)
local many = pa.eval({ source_a, source_b }, input)
```

Each script receives a fresh state pinned to the parent Image. It reconstructs the selected private interface, then executes text-only generated Lua under a detached environment. Public `require` sees only interface fields and invocation mounts.

A mount is a bound PA interface supplied by the embedder. It does not participate in Image compilation and is not visible to private source. Eval can call `identity(interface)` and can enumerate its complete require authority with `pairs(package.preload)`.

Batch Eval allocates one private `std.Io.Future` per source. The parent task owns, settles, and releases those Futures in input order; after cancellation it cancels every remaining Future before releasing storage. PA exposes no Future API.

## Markdown

Markdown projects headings, prose, lists, tables, and non-Lua fences into a local `document` table in one cursor pass. Lua fence bodies are collected separately, appended afterward in document order, and share module lexical scope. Without Lua fences, the module returns `document`.
