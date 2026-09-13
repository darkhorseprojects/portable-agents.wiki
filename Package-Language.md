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
The module name `pa` is reserved for runtime mechanisms. Trusted Lua loads it
with `local pa = require("pa")`; no global `pa` exists.

## Capabilities and publication

A module eligible as an entry, export, or Import returns a capability:

```lua
local pa = require("pa")
return pa.capability(call)
```

That alone does not publish it to Eval. A selected entry publishes capabilities
explicitly:

```lua
local pa = require("pa")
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

Markdown translation passes its generated projector to
`require("pa").document(projector)`. The result is a module-local callable
function, not a table, so it cannot double as an extensible module namespace.
Each call projects headings, prose, lists, tables, and non-Lua fences into a
fresh table. Lua fences share module scope and may call `document()`; if none
do, no table is materialized. A module without Lua fences returns the document
function itself.

A mixed private module exposes the complete document as an explicit member,
such as `{ document = document, transform = transform }`, or consumes only a
needed portion such as `document().System`. Mutating a projected table affects
only that disposable result.
