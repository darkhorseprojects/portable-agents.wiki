# Authority and Calls

Host authority is configured as frozen named grants. Lua selects a name, never a raw path, origin, or executable.

- Filesystem grants expose rooted `read` and optionally atomic `write`.
- HTTP grants expose one fixed origin and fixed headers.
- Process grants expose one executable, optional working directory, and an argument prefix.
- Agent grants expose target-issued handles.

Eval code sees only grants explicitly marked `eval`.

## Handles

A handle carries a target Ed25519 identity, target-issued bearer nonce and signature, and a route hint. Exported handle bytes are secrets because possession delegates call authority. Routes are not identities.

`handle.call(input)` constructs a signed unary call and passes it to the configured `Router`. Calls contain a SHA-256 call ID and optional parent call ID. The target verifies both caller and grant signatures, then signs the returned bytes. The caller verifies that return before exposing output to Lua.

`pa.self()` produces an ordinary handle. A self-call follows the same router path and starts a fresh invocation rather than re-entering the current Lua state.

The application owns transport, model turns, local event ancestry, and storage. PA owns only byte calls and cryptographic verification.
