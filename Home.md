# Portable Agents

Portable Agents compiles Lua and Markdown Images and executes byte capabilities
in independent Lua 5.5 states.

> Zig supplies mechanisms. Trusted Lua composes policy. Selected capability
> exports plus caller Imports define Eval authority.

An `Image` owns compiled source. An `Agent` owns its `AgentId`, IO, HTTP client,
and limits. A root call and every Eval source own fresh selected and imported
trusted states; every Eval source also owns a restricted state. Lua values never
cross states.

Trusted packages receive normal Lua libraries and load host mechanisms through
`require("pa")`; no global `pa` exists. Eval receives restricted libraries and
named capabilities. The Effect 4 SDK runs each call in one scoped child process.
