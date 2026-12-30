---
sidebar_position: 6
title: "Strings"
description: "String literal forms, escape sequences, interpolation and the configurable concat operator."
---

# Strings

## String Literals

Nebra supports all Lua string forms:

```nebra
local a = "double quoted"
local b = 'single quoted'
local c = [[long bracket string
spans multiple lines]]
local d = [==[nested brackets]==]
```

The escape sequences are those of Lua 5.4 for every target, `\x41`, `\z` and `\u{41}` included. Any other letter or sign behind a
backslash is an error (E0008), also for `5.1`, where Lua itself drops the backslash: write `"%."` or `"\\."` instead of `"\."`.

As in Lua, a line of a source file ends with `\n`, `\r\n`, `\r` or `\n\r`, and each of them is a `\n` in a string over several lines. A line break right after the opening bracket is not part of the string.

## String Interpolation

When `string_interpolation = true` in config, backtick strings support embedded expressions:

```nebra
local name = "Alice"
local age = 30
local msg = `Hello, {name}! You are {age} years old.`
```

Compiles to:

```lua
local msg = "Hello, " .. tostring(name) .. "! You are " .. tostring(age) .. " years old."
```

The parts are evaluated from left to right. An object becomes text, with its `__tostring`, before the next part runs.

### Expression Interpolation

Any expression can be embedded:

```nebra
local result = `2 + 2 = {2 + 2}`
local info = `Length: {#items}, First: {items[1]}`
```

### Escaping

```nebra
local escaped = `Use \{braces\} literally`
local backtick = `Use \` for backticks`
```

A `{` that nothing closes counts as text and gets a warning (`E1018`), as it is mostly a forgotten `}`. Write `\{` for a brace that is meant as text: a `}` in another string further down would close a plain one.

## String Concat Operator

The `..` operator always works for concatenation:

```nebra
local greeting = "Hello" .. " " .. "World"
```

Between two numbers, `..` builds a [range](./control-flow.md#ranges) instead. Convert one side
with `tostring` to join two numbers as text.

`+` joins text as well when the type of one side is a string:

```nebra
local name = "World"
local greeting = "Hello " + name + 1    -- "Hello World1"
```

This compiles to `"Hello " .. tostring(name) .. 1`, so the other side may be a value of any type: a boolean, a table,
an object, or `nil`, which gives `"Hello nil"` also with [`strict_nil`](./nilability.md#strict-nil-mode). An object on
the left whose class has an `operator +` decides itself, and `..` only takes strings and numbers, as in Lua. Without a
string on either side `+` adds numbers. That includes two values typed `any`: give one of them the type `string`, or use `..`.

A value that may be a number as well, such as `number | string`, does not count as a string: `+` adds it like Lua does,
and a warning (`E2051`) says so.

```nebra
local function next(value: number | string)
    return value + 1                    -- warning: 6 for 5 and for "5", an error for "a"
end

local function label(value: number | string)
    return "no. " + value + 1           -- joined, "no. 51" for 5
end
```

[`concat_operator`](../advanced/configuration.md#code---codegen-tweaks) chooses another symbol or turns this off.

## Methods of Strings

The functions of the `string` library that take the text first are methods of every string, literals
included, and are typed like the functions:

```nebra
local name = "nebra"
print(name:upper(), name:sub(1, 3))     -- NEBRA  neb
print(("%d%%"):format(50))              -- 50%
```

They are written the same way in Lua, without a call of `string.upper`. A method that an
[`extend string`](./classes.md#extensions) block adds under the same name is taken instead.

A string has no elements, so `name[1]` is an error (E2002), where Lua gives `nil`. `name:sub(1, 1)` is the first
character. A string cannot be changed either: `name[1] = "N"` is the same error.
