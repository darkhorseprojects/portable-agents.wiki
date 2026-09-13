# Authority and calls

An Agent call resolves an entry under a protected call:

```text
capability = require(entry)
```

The module must return a capability created by
`require("pa").capability(call, exports?)`. A capability accepts and returns
bytes and carries its creating Agent's `AgentId` for continuity, not
authentication against trusted Image code.

Every export must already be a capability. Returning a capability makes a
private module eligible; adding it to the selected entry's export table
publishes it to Eval.

Eval authority is exactly:

```text
selected entry capability exports
+ caller Imports
```

An Import names a capability-returning entry in the same or another Agent/Image.
The caller supplies one flat Import list. Each capability appears under its
Import name in trusted `package.preload` and Eval `require`.

Each Import retains an independent trusted Lua state for its enclosing call.
Repeated invocations of that imported capability within one call share the
state, but Agent calls and batch Eval sources share no Lua state. Only bytes and
Agent IDs cross states.

Every Eval source has fresh trusted and restricted states. Batch sources run
concurrently in input order. Eval has no `pa` module, `package`, private globals,
filesystem or native loaders, `io`, `os`, `debug`, dynamic loading, protected
calls, metatable access, or coroutines.

Allocation and instruction limits apply per state. Process embedding supplies
hard wall-clock policy. Trusted package code owns all application policy.
