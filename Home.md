# Portable Agents

Portable Agents (PA) compiles a directory of Lua and structural Markdown modules into an immutable image. Every invocation runs in a fresh trusted Lua 5.5 state; every `pa.run` evaluation runs in a fresh restricted state.

## Guides

- [Package Language](Package-Language)
- [Embedding](Embedding)
- [Authority and Calls](Authority-and-Calls)

## Runtime boundaries

Inputs, yields, returns, process output, HTTP bodies, files, handles, calls, and signed returns are byte strings. The embedding application owns model loops, persistence, memory, and event semantics.

PA requires Zig 0.16.x and a caller-provided `std.Io`.
