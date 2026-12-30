---
sidebar_position: 8
title: "Enums"
description: "Named constants with auto-numbering or explicit string and number values."
---

# Enums

Enums define a set of named constants.

## Basic Enum

Values are auto-numbered starting from 0:

```nebra
enum Color
    Red
    Green
    Blue
end
```

Compiles to:

```lua
local Color = { Red = 0, Green = 1, Blue = 2 }
```

## Explicit Values

```nebra
enum HttpStatus
    Ok = 200
    NotFound = 404
    ServerError = 500
end
```

A member without a value continues from the one before it. Declaring a member twice is an error.

A value is a constant: a number, a string, or an operation on constants such as `-1`, `1 << 3` or `"a" .. "b"`.
A variable, a call or another member of the enum is an error (`E4050`).

## String Enums

```nebra
enum Direction
    Up = "up"
    Down = "down"
    Left = "left"
    Right = "right"
end
```

String enums compile to a table as well:

```lua
local Direction = { Up = "up", Down = "down", Left = "left", Right = "right" }
```

An enum maps names to values, not the other way round. To find the name of a value, build the table you need:

```nebra
local names: { [string]: string } = {}
for name, value in pairs(Direction) do
    names[value] = name
end

print(names["up"])          -- Up
```

## Usage

```nebra
local c = Color.Red
if c == Color.Green then
    print("Green!")
end
```

`Color` is the table with the members, `Color.Red` a value of the type `Color`. A parameter of that type takes one of
the members but not `Color` itself, and a value has no members: `c.Green` is an error. Where a table is expected,
`Color` fits as one:

```nebra
local function paint(color: Color): nil
    print(color)
end

local function count(members: { [string]: number }): number
    local total = 0
    for _ in pairs(members) do total++ end
    return total
end

paint(Color.Green)          -- 1
print(count(Color))         -- 3
-- paint(Color)             -- E2001: expected 'Color', but got 'enum Color'
```

An enum is fixed: assigning to `Color`, to `Color.Red` or to a new member, `Color.Red++` and `function Color.name()`
are errors (E406A), for a `declare enum` as well. A function about its values stands on its own, and values that change
belong into a table.

## Enums in Match

```nebra
match status
case HttpStatus.Ok then
    print("Success")
case HttpStatus.NotFound then
    print("Not found")
case _ then
    print("Other")
end
```

## Member Shorthand

Where a value of an enum type is expected, a member may be written without the enum:

```nebra
local color: Color = Green              -- Color.Green

local function paint(color: Color): nil
end

class Board
    operator [](color: Color): string return "cell" end
    operator *(color: Color): string return "mixed" end
end
local board = new Board()

paint(Blue)                             -- an argument
color = Red                             -- an assignment to a typed target
print(color == Green)                   -- a comparison with an enum value
print(board[Red], board * Blue)         -- an operator declared to take the enum

local function name(status: HttpStatus): string
    return match status
        case Ok then "success"          -- a match on an enum
        case NotFound then "not found"
        case _ then "other"
    end
end
```

The same goes for a `return` from a function returning the enum and a field of a table written for
a struct, class or interface type. The shorthand compiles to the member's value, so the enum does
not need to be imported where it is used; a member of a declared enum whose values are not all known
is read from its table instead. A name that is declared in scope always means that declaration, and a name used
where no enum is expected, such as `local color = Green`, is reported as undeclared.

An argument of a function with [overloads](functions.md#overloading) picks the one whose parameter is an enum with that
member, `paint(color: Color)` rather than `paint(name: string)` for `paint(Blue)`. Where the enums of two overloads both
have it, write the enum: `paint(Color.Blue)`.

Completion offers the members first wherever such an enum is expected.

## Iteration

`pairs` lists the members of an enum:

```nebra
for name, value in pairs(Color) do
    print(name, value)
end
```

## Exported Enums

```nebra
export enum Severity
    Low
    Medium
    High
    Critical
end
```
