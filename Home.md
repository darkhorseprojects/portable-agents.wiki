# Portable Agents

Portable Agents compiles Lua and Markdown packages and invokes one configured
entry module in independent Lua 5.5 states.

An `Agent` owns its compiled Image, HTTP client, and per-state limits. Each call
supplies opaque input and package config bytes. Imports name configured external
Agents and carry their own config.

Trusted package code and its third-party dependencies run with normal Lua
libraries and standard `require`. Image and Import modules take precedence
through `package.preload`; other Lua and native modules follow the normal
package searchers. `require("pa")` provides host operations and Eval. There is
no global `pa`.

Eval receives an allowlisted environment, selected entry functions as `self`,
input bytes, and caller Imports. Every Eval source has fresh trusted and
restricted states. Lua values never move between states.

The Effect 4 SDK runs each call in one scoped child process.
