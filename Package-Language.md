# Package language

An Agent compiles recursive `.lua` and `.md` files from its source directory
into Lua module names:

```text
zinc.md              -> zinc
internal/core.lua    -> internal.core
prompts/system.md    -> prompts.system
```

Compilation stays beneath the source directory, does not follow file symlinks,
rejects duplicate names, translates Markdown, and compiles every source once.
The Agent fixes one entry from those modules. The name `pa` is reserved.

Image and Import modules are registered in `package.preload`. Trusted code may
also load third-party Lua and native modules through the normal package
searchers. Those dependencies are trusted code, not part of the Image or the
Eval sandbox.

## Entries and modules

Private modules may return any Lua value. The configured entry returns a table
with a function-valued `__call` metamethod. Every direct entry key must be a
string and every direct value must be a function:

```lua
local operations = {
  read = function(input, config)
    return read(input, config)
  end,
  write = function(input, config)
    return write(input, config)
  end,
}

return setmetatable(operations, {
  __call = function(self, input, config)
    return run(self, input, config)
  end,
  __metatable = false,
})
```

The entry and its members exchange Lua strings. The root call receives config as
its second explicit argument. Eval proxies pass the same config to entry
members. PA does not interpret config.

## Host operations

Trusted code loads host operations with `local pa = require("pa")`.

A filesystem root owns an open directory handle:

```lua
local files = pa.fs("/srv/package-data")
local bytes = files.read("input.bin")
files.write("output.bin", bytes)
```

HTTP and process calls are stateless:

```lua
local status, body = pa.http("https://example.com", "GET", "/data")
local code, stdout, stderr = pa.process("/usr/bin/tool", { "--flag" }, body)
```

HTTP rejects redirects, authority changes in request paths, and connection-level
headers. Process executables must be absolute paths. These operations are for
trusted code only.

## Eval

Trusted entry code selects a name-preserving view of its direct members:

```lua
local pa = require("pa")
local view = config == "readonly" and { read = self.read } or self
return pa.eval(view, source, input)
```

Each view value must be exactly `self[name]`; arbitrary closures, aliases,
nested paths, and imported functions are rejected. Passing `self` selects every
direct member. An Eval source receives the selected view and input:

```lua
local self, input = ...
return self.read(input)
```

A source table runs independent trusted/restricted state pairs concurrently and
returns results in source order.

## Imports

An Import names another configured Agent and carries config for that Agent.
Trusted Lua and Eval use ordinary module access:

```lua
local peer = require("peer")
return peer.transform(peer(input))
```

The imported entry retains its root call and direct members. An Agent cannot
import itself; its own Image modules already use normal trusted `require`.

## Markdown

Markdown translation materializes headings, prose, lists, tables, and non-Lua
fences into one module-local document table. Lua fences share module scope but
receive no bare `document` helper. They obtain the table explicitly from PA:

```lua
local document = require("pa").document()
```

The table and its nested tables are read-only. Repeated calls in the same module
return the same table. The binding belongs to that Markdown module, including
functions that call its local `require` after module initialization; unrelated
Lua modules cannot retrieve it from the base `pa` module.

A Markdown module without Lua fences returns the table itself. Lua fences
control a mixed module's return value. To share its document with other modules,
return the table explicitly rather than a getter function:

```lua
return require("pa").document()
```

Trusted code can deliberately bypass Lua read-only table conventions with
`rawset`, the debug library, or native code. Document immutability is an API
invariant, not a sandbox boundary.
