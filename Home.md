# Portable Agents

Portable Agents compiles Lua and Markdown source modules into immutable Images and executes byte capabilities in independent Lua 5.5 states.

Its rule is:

> Zig supplies mechanisms. Trusted packages compose policy. Capabilities define byte interfaces. Targets locate capabilities. Agent IDs describe their actors. Grants extend Eval authority for one invocation.

An `Image` owns compiled source. An `Agent` owns its stable `AgentId`, host client, Lua limits, and capabilities created by `Agent.bind`. Each direct call opens a fresh trusted package VM. Every generated Eval opens a separate trusted package VM and restricted Eval VM; no Lua value or VM-global state crosses that boundary.

Package source is trusted and uses normal Lua libraries, `package`, and `require`. Eval receives only restricted standard libraries and callable capability proxies.

PA has no source watcher, reload cache, publication lock, scheduler, thread pool, remote transport, or compatibility API. The Zig package is the portable core. The TypeScript SDK targets Effect 4 and invokes `agent call` through `ChildProcessSpawner` using duplex newline-delimited JSON.
