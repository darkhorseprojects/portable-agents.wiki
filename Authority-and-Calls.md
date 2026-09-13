# Authority and calls

An Agent owns one compiled Image and resolves its configured entry under a
protected call:

```text
module = require(agent.image.entry)
```

The entry must be a table with a function-valued `__call` metamethod and direct
string-to-function members. PA invokes it as `module(input, config)`. Config is
opaque embedder-controlled bytes interpreted by trusted package code.

Trusted package code has normal Lua libraries and package searchers. Image and
Import modules have preload priority, but trusted code may load third-party Lua
or native modules. Those dependencies have the same authority as the package;
native modules are outside Lua allocation and instruction enforcement.

Eval authority is:

```text
entry members selected by the trusted pa.eval view
+ external entries supplied as caller Imports
```

A view is a name-preserving subset of the entry's direct members. PA records the
selected names, resolves the entry in each fresh trusted state, and retrieves
the members again. Lua closures and tables do not cross states. Restricted Eval
receives those functions as `self` and cannot invoke the root `__call`.

An Import names another Agent and supplies config for its entry. It appears
under its Import name in trusted `package.preload` and restricted Eval
`require`. Its root call and direct members remain available. An Agent cannot
import itself.

Each Import has an independent trusted Lua state for its enclosing call.
Repeated calls to one imported entry share that state. Agent calls and batch
Eval sources do not share Lua state; only input, config, and result bytes cross
state boundaries.

Every Eval source has fresh trusted and restricted states. Batch sources run
concurrently and return in input order. Eval has an explicit global allowlist,
no `pa` or `package`, no filesystem or native loaders, no dynamic loading or
protected calls, and no metatable or coroutine functions. Its `require` resolves
only caller Imports.

Allocation and instruction limits apply to each Lua state. They do not constrain
native modules loaded by trusted code. Embedders must apply wall-clock policy;
the Effect SDK makes calls interruptible but does not choose a timeout.
