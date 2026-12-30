---
sidebar_position: 2
title: "Variables & Constants"
description: "local and local mut, constants, immutability rules, and deep freeze."
---

# Variables & Constants

## Local Variables

```nebra
local x = 42
local name: string = "hello"
local a, b, c = 1, 2, 3
local typed_a: number, typed_b: string = 1, "two"
```

## Scope

A local can be used from the statement after its declaration to the end of its block. Its own value
and everything above still see what the name meant before:

```nebra
local size = 1

do
    print(size)              -- 1, the outer one
    local size = size + 1
    print(size)              -- 2
end

local print = print          -- the built-in function under a local name
```

A name can be declared once per scope; `local size` twice in the same block is an error. `_` may be
declared any number of times. Locals and functions may take the name of a built-in such as `type`,
which then means the new one. Classes, enums and interfaces cannot.

Classes, enums and interfaces can be declared in blocks and functions as well and are known there
only. `import`, `export` and `extend` belong at the top level of a file.

## Mutability

By default, variables are mutable. With `immutable_default = true` in config, variables are immutable by default:

```nebra
-- With immutable_default = false (default)
local x = 1            -- mutable
local y <const> = 2    -- immutable, whatever the config says

-- With immutable_default = true
local x = 1            -- immutable by default
local mut y = 2        -- explicitly mutable with `mut`
```

Assigning to an immutable variable is an error, wherever it happens: `x = 2`, `x++`, `a, x = 1, 2`
or `function x() end`, also in a callback far away from the declaration. `immutable_default` covers
every `local` without `mut`, the variables of `for` loops and imported names. To change such a value,
copy it:

```nebra
for _, name in ipairs(names) do
    local mut label = name
    if #label > 10 then label = label:sub(1, 10) end
    print(label)
end
```

Parameters, `self`, and the names a `catch` or a `case` binds stay mutable.

## Attributes

```nebra
local x <const> = 42
local file <close> = io.open("data.txt")
```

<<<<<<< 132100f593a21dddb0c679109c0817cb7b748c29
`<const>` and `<close>` are the only attributes, and one `local` statement can hold one `<close>` variable. Both
work on every target: see [Lua targets](../getting-started/lua-targets.md).

## Deep Freeze

When `deep_freeze = true` in config, a table written as the value of a `local` without `mut` takes no new fields at
runtime:

```nebra
local data = { a = 1, nested = {} }
data.c = 3          -- runtime error: attempt to modify frozen table
data.a = 2          -- works: a field the table has can still be assigned
data.nested.x = 1   -- works: tables inside of it are not frozen
```

It compiles to a metatable with a `__newindex` that raises the error, which costs nothing when reading. Functions
that write around metatables, such as `rawset` and in Lua 5.1, 5.2 and LuaJIT `table.insert`, are not stopped.
=======
Neither can be assigned to again, on every target. `<const>` and `<close>` are the only attributes.

## Deep Freeze

`deep_freeze = true` extends the immutability of a variable to the table it holds. It is made of two
checks, and neither copies or wraps the table:

- **When compiling**, nothing can be assigned through an immutable local: not to its fields, not to
  the fields of a table inside of it, and not to those of a class instance. Declare the variable with
  `local mut` to write to what it holds.
- **At runtime**, a table literal assigned to an immutable local rejects new keys with "attempt to
  modify frozen table", also when it is reached through another variable.

```nebra
local data = { a = 1, inner = { b = 1 } }
data.a = 3             -- compile error
data.inner.b = 3       -- compile error

local mut alias: any = data
alias.c = 3            -- runtime error, 'c' is a new key
alias.a = 3            -- not noticed, 'a' exists
alias.inner.c = 3      -- not noticed, only the outer table is frozen
```

Methods may still change the object they are called on, and a function that receives the table may
change its existing fields. `rawset` and library functions such as `table.insert` are not stopped on
every Lua version.
>>>>>>> 845e50794dff381de103e5ee15c70cfb2ae8116e

## Assignment

```nebra
x = 42
a, b = b, a                      -- swap
obj.field = "value"
arr[1] = "first"
```

## Multiple Assignment

```nebra
local x, y, z = 1, 2, 3
x, y = y, x                      -- swap
```
