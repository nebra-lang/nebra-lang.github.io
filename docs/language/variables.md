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
local y <const> = 2    -- immutable (Lua 5.4 attribute)

-- With immutable_default = true
local x = 1            -- immutable by default
local mut y = 2        -- explicitly mutable with `mut`
```

## Lua 5.4 Attributes

```nebra
local x <const> = 42
local file <close> = io.open("data.txt")
```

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
