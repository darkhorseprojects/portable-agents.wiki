# Portable Agents

Portable Agents compiles Lua and Markdown source modules into one immutable Image and executes calls in fresh Lua 5.5 states.

Its rule is:

> Zig supplies mechanisms. Private Lua composes policy. Lua values define interfaces. Ordinary module/member paths locate them. Identity describes the actor represented by an interface. Mounts only extend eval `require`.

`Agent` is the only long-lived PA object. It owns the source location, stable Identity, current Image, `std.Io`, shared HTTP client, runtime mounts, and publication mutex.

Private source is trusted and uses normal Lua `package` and `require`. Generated eval code receives a detached environment containing only interface modules and runtime mounts.

The Zig package is the portable core. The C ABI is a direct adapter around it, `sdk/mod.ts` defines runtime-independent TypeScript contracts, and `sdk/deno.ts` supplies the Deno FFI implementation. The base SDK has no Effect dependency.
