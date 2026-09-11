# Portable Agents

Portable Agents compiles Lua and Markdown source modules into immutable Images and executes calls in fresh Lua 5.5 states.

Its rule is:

> Zig supplies mechanisms. Private Lua composes policy. Lua values define interfaces. Ordinary module/member paths locate them. Identity describes the actor represented by an interface. Invocation mounts extend Eval `require` with bound interfaces.

An `Image` owns compiled source. An `Agent` owns stable actor and runtime configuration: Identity, host client, and Lua limits. Each call borrows an Image and its selected mount authority. PA has no source watcher, reload cache, publication lock, scheduler, thread pool, or remote transport.

Private source is trusted and uses normal Lua libraries, `package`, and `require`. Generated Eval code receives a detached environment containing only interface modules and invocation mounts.

The Zig package is the portable core. The TypeScript SDK targets Effect 4 and invokes `agent` through `ChildProcessSpawner` using duplex newline-delimited JSON. There is no C ABI or FFI backend.
