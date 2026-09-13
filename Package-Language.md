# Package language

Images compile recursive `.lua` and `.md` files into Lua module names:

```text
entries/default.lua -> entries.default
internal/core.lua    -> internal.core
prompts/system.md    -> prompts.system
```

`Image.init` stays beneath the source directory, does not follow file symlinks,
rejects duplicate names, translates Markdown, and compiles every source once.
All modules remain available to trusted Lua; `internal` is only a convention.

## Capabilities and publication

A module eligible as an entry, export, or Import returns a capability:

```lua
return pa.capability(call)
```

That alone does not publish it to Eval. A selected entry publishes capabilities
explicitly:

```lua
local read = require("capabilities.read")
local write = require("capabilities.write")
return pa.capability(main, { read = read, write = write })
```

Every export must already be a capability. Entry modules can share private
factories while exposing different capability sets. Zig interprets none of that
policy.

Caller Imports publish additional capability-returning entries under
caller-selected names in trusted Lua and Eval. Eval `require` sees only selected
exports and caller Imports.

Capabilities exchange Lua strings. `pa.agentid(capability)` returns the
creator's 32-byte ID. Other Lua values and state remain private.

## Eval

`pa.eval(source, input)` evaluates one source. Passing a source table runs
independent trusted/restricted state pairs concurrently and returns results in
source order.

## Markdown

Markdown translation defines a module-local `document()` function. Each call
projects headings, prose, lists, tables, and non-Lua fences into a fresh table.
Lua fences share module scope and may call `document()` explicitly; if none do,
no document table is materialized. A module without Lua fences returns
`document()` automatically.
