# Portable Agents

Portable Agents compiles Lua and Markdown source modules into immutable Images and executes calls in fresh Lua 5.5 states.

Its rule is:

> Zig supplies mechanisms. Private Lua composes policy. Lua values define interfaces. Ordinary module/member paths locate them. Identity describes the actor represented by an interface. Mounts only extend eval `require` with non-source modules.

An `Image` owns compiled source. An `Agent` owns stable actor and runtime configuration: Identity, host client, mounts, and Lua limits. A call borrows both. PA has no source watcher, reload cache, publication lock, scheduler, thread pool, or remote transport.

Private source is trusted and uses normal Lua libraries, `package`, and `require`. Generated eval code receives a detached environment containing only interface modules and runtime mounts.

The Zig package is the portable core. The TypeScript SDK targets Effect 4 and invokes the `agent` executable through the platform-independent `ChildProcessSpawner` service. There is no C ABI or FFI backend.
