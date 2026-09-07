# Package Language

An agent package is a directory containing only participating `*.lua` and `*.md` files. Paths become module names: `agent.lua` is `agent`, and `public/prompts.md` is `public.prompts`. `public.*` modules are the only modules visible to Eval states.

The default entry module is `agent`. It returns a function that accepts input bytes, may yield byte strings, and returns a byte string.

```lua
local prompts = pa.require("public.prompts")

return function(input)
    coroutine.yield(prompts.System[1])
    return input
end
```

## Markdown

PA Markdown recognizes ATX headings, paragraphs, one-line unordered lists, strict pipe tables, and fenced code blocks. Inline markup is ordinary text. Headings create or reopen nested tables; content is appended to the current table as dense array entries.

Fenced code is data:

````markdown
```lua
return transform(input)
```
````

The projected value is `{ language = "lua", text = "return transform(input)\n" }`. Execution is explicit with `pa.run`.

Tables require nonempty unique headers, a dash separator row, and matching cell counts. Markdown is scanned forward without an AST.

## Reloading

Before a new invocation, PA periodically rescans participating files and hashes paths, kinds, lengths, and bytes. A changed digest compiles a complete candidate image. Compilation failure leaves the current image installed. Existing invocations retain their starting image.
