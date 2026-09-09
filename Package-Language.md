# Package language

An Agent source directory contains `.lua` and `.md` files recursively. Paths become ordinary Lua module names:

```text
agent.lua          -> agent
internal/core.lua  -> internal.core
prompts/system.md  -> prompts.system
```

Duplicate module names are compile errors. `internal` is only a naming convention.

Every source module is compiled once to Lua bytecode and installed into `package.preload` in each fresh state. Private source uses normal Lua:

```lua
local core = require("internal.core")
local json = require("json")
```

Normal `package.loaded`, searchers, `package.path`, and `package.cpath` remain available to trusted private source. LuaRocks, Lux, and native modules are external Lua ecosystem concerns.

## Interfaces

```lua
return pa.interface(main, {
    files = files,
    search = search,
})
```

An entry module may return nested tables containing multiple interfaces. Entry member paths select them with ordinary table indexing.

## Eval

```lua
local one = pa.eval(source, input)
local many = pa.eval({ source_a, source_b }, input)
```

Each script receives a fresh state pinned to the parent Image. The state first reconstructs the selected private interface, then executes text-only generated Lua under a detached environment. Public `require` sees only interface fields and runtime mounts. Batch eval allocates one private `std.Io.Future` per source. The parent task exclusively owns, settles, and releases those Futures in input order; after cancellation is observed it cancels every remaining Future before releasing storage. PA exposes no Future API.

## Markdown

Markdown projects headings, prose, lists, tables, and non-Lua fences into a local `document` table. Lua fence bodies are emitted afterward in document order and share module lexical scope. Without Lua fences, the module returns `document`.
