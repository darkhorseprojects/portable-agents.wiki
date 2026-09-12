# Package language

An Image source directory contains `.lua` and `.md` files recursively. Paths become ordinary Lua module names:

```text
agent.lua          -> agent
internal/core.lua  -> internal.core
prompts/system.md  -> prompts.system
```

`Image.init` walks beneath the directory without following source-file symlinks, translates Markdown, rejects duplicate module names, and compiles each source module once. The resulting Image is immutable. `internal` is only a naming convention.

Each trusted package VM installs Image modules into `package.preload`. Package source receives normal Lua libraries, `package`, and `require`. Filesystem and native module searchers remain available.

## Capabilities

```lua
return pa.capability(main, {
    files = files,
    search = search,
})
```

The call and every offered value must be functions. PA converts each offer into a callable capability carrying the current Agent ID. A `Target` selects a capability through its module and path. `pa.agentid(capability)` returns its opaque 32-byte Agent ID.

Capabilities accept and return Lua strings. Only those bytes and Agent IDs cross state boundaries. Lua tables, closures, userdata, metatables, registries, and package state remain inside their owning VM.

## Eval

```lua
local one = pa.eval(source, input)
local many = pa.eval({ source_a, source_b }, input)
```

Each source receives a fresh restricted Eval VM and a fresh trusted package VM containing the selected capability. Eval `require` sees only the selected capability's named offers and invocation Grants. Batch jobs run concurrently and results retain source order.

The parent call owns and settles every internal Future. Cancellation cancels remaining jobs before storage is released. PA exposes no Future API.

## Markdown

Markdown projects headings, prose, lists, tables, and non-Lua fences into a local `document` table in one cursor pass. Lua fence bodies are appended in document order and share module lexical scope. Without Lua fences, the module returns `document`.
