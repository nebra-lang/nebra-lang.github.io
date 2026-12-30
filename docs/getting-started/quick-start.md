---
sidebar_position: 2
title: "Quick Start"
description: "Create a Nebra project, write your first typed module, compile it and run it. About five minutes end to end."
---

# Quick Start

This walkthrough takes you from an empty directory to a running program, and shows what the compiler
produces at each step. It assumes you have already
[installed the toolchain](./installation.md).

## Create a project

```bash
mkdir hello-nebra && cd hello-nebra
nebra init
```

`nebra init` creates these four and refuses to clobber an existing `nebra.toml`:

```
hello-nebra/
├── nebra.toml     # project config
├── src/           # your .neb sources
├── out/           # generated .lua (gitignored)
└── .gitignore     # pre-populated with out/ and nebra_modules/
```

The generated `nebra.toml` is deliberately small. Everything else has a default:

```toml title="nebra.toml"
name = "hello-nebra"
version = "0.1.0"
target = "5.4"
```

`source` defaults to `src`, `output` defaults to `out`, and `target` decides which Lua dialect the
compiler emits. See [Lua targets](./lua-targets.md) for what changes between versions.

## Write some code

Create `src/main.neb`:

```nebra title="src/main.neb"
--- Formats a greeting for a person.
---@param name who to greet
---@return string the assembled greeting
function greet(name: string): string
    return "Hello, " .. name .. "!"
end

print(greet("world"))
```

Two things are already happening that plain Lua would not do for you. The `: string` on the
parameter means passing a number is a compile error, not a runtime surprise. The `---` doc comments
are picked up by hover in the editor and by `nebra docs`.

## Run it

```bash
nebra run
```

```
Hello, world!
```

`nebra run` compiles the project and executes it with the Lua 5.4 interpreter embedded in the binary.
Nothing needs to be installed on the machine for this to work.

If you only want the compiled output, use `nebra build` instead. Either way, `out/main.lua` now
contains this, next to a few lines of [reflection metadata](#reflection-metadata-is-emitted-by-default)
that are left out here:

```lua title="out/main.lua"
function greet(name)
	return "Hello, " .. name .. "!"
end
print(greet("world"))
```

The type annotation is gone. That is the whole idea: types are a compile-time contract, and the
output is the Lua you would have written anyway.

## Watch the type checker work

Change the call to pass a number:

```nebra
print(greet(42))
```

```bash
nebra build
```

```
error[E2001]: expected 'string', but got 'number'
 --> /home/you/hello-nebra/src/main.neb:8:13
  |
8 | print(greet(42))
  |             ^^
  = help: write a value of type 'string', adjust the annotation, or use 'as string' to assert the type
  = note: it is given to the parameter 'name'

Build FAILED.
```

Nothing was written: `out/` still holds the output of the last build that succeeded.

## Add a second module

Create `src/math_utils.neb`:

```nebra title="src/math_utils.neb"
--- Clamps `value` into the inclusive range [`min`, `max`].
export function clamp(value: number, min: number, max: number): number
    if value < min then return min end
    if value > max then return max end
    return value
end

--- Averages a list of numbers. Returns 0 for an empty list.
export function average(values: number[]): number
    if #values == 0 then return 0 end
    local total: number = 0
    for _, v in ipairs(values) do
        total = total + v
    end
    return total / #values
end
```

Import it from `main.neb`:

```nebra title="src/main.neb"
import { clamp, average } from "math_utils"

local scores: number[] = { 88, 94, 71, 100, 65 }

print("average: " .. tostring(average(scores)))
print("clamped: " .. tostring(clamp(140, 0, 100)))
```

```bash
nebra run
```

```
average: 83.6
clamped: 100
```

The import lowers to a plain `require`, and the types of `clamp` and `average` flow across the file
boundary, so calling `average("nope")` is caught at compile time.

```lua title="out/main.lua"
local _mod0 = require("math_utils")
local clamp = _mod0.clamp
local average = _mod0.average
local scores = { 88, 94, 71, 100, 65 }
print("average: " .. tostring(average(scores)))
print("clamped: " .. tostring(clamp(140, 0, 100)))
```

## Two defaults worth knowing about

Before you go further, there are two settings whose defaults surprise people coming from Lua. Both
are deliberate, and both are one line to change.

### Array indexing starts at 0

```toml title="nebra.toml"
[code]
index_base = 0   # this is the default
```

With `index_base = 0`, Nebra array literals and index expressions are 0-based in *your* source, and
the compiler shifts them to Lua's 1-based convention on the way out. `items[0]` compiles to
`items[1]` and `items[i]` to `items[i + 1]`, and in a loop over `ipairs(items)` the index counts
from 0.

That is convenient if you are coming from almost any other language, and jarring if you are coming
from Lua. To keep Lua semantics, say so explicitly:

```toml title="nebra.toml"
[code]
index_base = 1
```

Pick one at the start of a project and do not change it later. Switching flips the meaning of every
index expression in the codebase.

### Reflection metadata is emitted by default

```toml title="nebra.toml"
[reflection]
mode = "all"   # this is the default
```

Every build writes a runtime registry describing your classes, interfaces, enums, functions and
variables, so the [`reflect` library](../advanced/reflection.md) can look them up at run time. It is
genuinely useful for serialisation, dependency injection and plugin systems.

It also means that every generated file carries lines you did not write, one for each declaration. If you are
not using reflection, turn it off and the output gets noticeably smaller:

```toml title="nebra.toml"
[reflection]
mode = "none"      # or "annotated" to only emit for types you mark
```

The compiled output shown throughout these docs was produced with `mode = "none"`.

## Rebuild on every save

While you are working, keep a watcher running in a second terminal:

```bash
nebra watch
```

It recompiles the whole project whenever a `.neb` file or `nebra.toml` changes, debounces bursts of
saves and prints errors without exiting.

## Where to go from here

- [Editor setup](./editor-setup.md) gets you diagnostics, hover types and completion while you type.
- [Project configuration](./project-configuration.md) explains the rest of `nebra.toml`.
- The [type system](../language/types.md) is the natural next read, followed by
  [classes](../language/classes.md) and [modules](../language/modules.md).
- The [examples](../examples/overview.md) are complete programs, including one that spans three
  packages.
