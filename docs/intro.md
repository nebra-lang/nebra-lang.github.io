---
sidebar_position: 1
slug: /
title: "Introduction"
description: "What Nebra is, what it compiles to, and how to find your way around the documentation."
---

# Introduction

Nebra is a typed superset of Lua. You write `.neb` files, the compiler checks them and emits plain
Lua that any Lua 5.1, 5.2, 5.3, 5.4 or LuaJIT runtime can load. Nothing about Nebra exists at run
time: there is no runtime library to ship, no metatable shim, no type information in the output.

```nebra title="src/main.neb"
class Greeter
    name: string

    constructor(name: string)
        self.name = name
    end

    function greet(): string
        return "Hello, " .. self.name .. "!"
    end
end

local greeter = new Greeter("world")
print(greeter:greet())
```

```lua title="out/main.lua"
local Greeter = {}
Greeter.__index = Greeter
Greeter.__name = "Greeter"
function Greeter.new(name)
	return setmetatable({ name = name }, Greeter)
end
function Greeter:greet()
	return "Hello, " .. self.name .. "!"
end
local greeter = Greeter.new("world")
print(greeter:greet())
```

## The two rules Nebra is built on

**Nebra extends Lua, it does not replace it.** The syntax of Lua carries over and types are opt-in per
variable, per function and per file, so there is no all-or-nothing migration: `.lua` and `.neb` files
can live in one project. Most Lua files need only a few changes after renaming them to `.neb`:

- Indices count from 0 by default. Set `index_base = 1` under `[code]` to keep the indices of Lua.
- Names have to be known. A global of the host needs a [declaration](language/declarations.md).
- A value with a type only has the members of that type. One without an annotation, such as a parameter, takes anything.
- A local keeps the type of its first value. Annotate one that is to hold several, as in `local value: any = 1`.
- A name is declared once in each block. Assign to it instead of writing `local` again.
- A call with more arguments than the function takes is an error, unless its last parameter has no type.
- `+` with a string joins text: `"10" + 1` is `"101"`. Write `tonumber(text) + 1`. With `concat_operator = ".."` under `[code]`, the compiler reports such a `+` instead.
- `1 .. 2` is a [range](language/control-flow.md#ranges). Write `tostring(1) .. 2` to join two numbers.
- Lua 5.1 drops the backslash of an unknown escape such as `"\."`, which is an error here. `\x`, `\z` and `\u{}` have the meaning of Lua 5.4.
- These words are keywords and cannot be the name of a variable: `abstract`, `as`, `async`, `await`, `case`, `catch`,
  `class`, `constructor`, `continue`, `declare`, `defer`, `enum`, `export`, `extend`, `extends`, `finally`, `guard`,
  `implements`, `import`, `instanceof`, `interface`, `is`, `keyof`, `match`, `module`, `mut`, `new`, `override`,
  `protected`, `static`, `super`, `try`, `typeof` and `when`. Methods and members of tables may have these names, as in
  `text:match("a")`, and so may the fields of a class and the members of an enum, except for `as`, `is` and `instanceof`,
  which would go on with the value of the field before. A field or method of a class cannot be called `new`.

**Everything is lowered at compile time.** Classes become tables with metatables. Generics are
erased. `async`/`await` becomes coroutines. Pattern matching becomes if-chains. Imports become
`require` calls. If you can read the Lua that comes out, you can debug it, profile it and drop it
into any existing project.

## What you get on top of Lua

| Area | What Nebra adds |
|------|---------------|
| Types | Primitives, unions, arrays, maps, structs, tuples, generics, type predicates, a `never` bottom type |
| Nil safety | `?` nullable types, `??`, `!`, `?.`, flow narrowing, and an optional strict-nil mode |
| Structure | Classes with inheritance and access control, interfaces with default methods, enums |
| Control flow | `match` statements and expressions, `guard`, `defer`, `continue`, `break N` |
| Concurrency | `async` functions and `await`, lowered onto coroutines |
| Modules | ES-style `import`/`export` with cross-file type resolution, and unused code left out of the output |
| Metaprogramming | Compile-time annotations that rewrite the IR, plus opt-in runtime reflection |
| Tooling | Compiler, REPL, test runner, package manager, docs generator, native bundler, language server |

## Where to go next

If you have not installed anything yet, start with the
[installation guide](./getting-started/installation.md), then walk through the
[quick start](./getting-started/quick-start.md) to compile and run your first project.

If you want to see the language before committing to anything, the
[examples](./examples/overview.md) are complete programs you can read top to bottom.

If you are already writing Nebra and want a specific answer, the
[language reference](./language/types.md) covers each feature in its own page, and the
[nebra.toml reference](./advanced/configuration.md) documents every configuration key.

## A note on reading the docs

Code blocks marked `nebra` are Nebra source. Code blocks marked `lua` are compiler output or plain Lua
being described. Where a page shows both, the Nebra block comes first and the generated Lua follows,
so you can always see what a feature actually costs.
