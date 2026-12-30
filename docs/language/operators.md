---
sidebar_position: 5
title: "Operators"
description: "Arithmetic, comparison, logical, bitwise, increment and decrement, nil coalescing and optional chaining."
---

# Operators

## Standard Lua Operators

### Arithmetic

| Operator | Description      |
|----------|------------------|
| `+`      | Addition         |
| `-`      | Subtraction      |
| `*`      | Multiplication   |
| `/`      | Division         |
| `//`     | Floor division   |
| `%`      | Modulo           |
| `^`      | Exponentiation   |
| `-x`     | Unary negation   |

### Comparison

| Operator | Description      |
|----------|------------------|
| `==`     | Equal            |
| `~=`     | Not equal        |
| `<`      | Less than        |
| `>`      | Greater than     |
| `<=`     | Less or equal    |
| `>=`     | Greater or equal |

### Logical

| Operator | Description |
|----------|-------------|
| `and`    | Logical AND |
| `or`     | Logical OR  |
| `not`    | Logical NOT |

As in Lua, `a and b` gives `a` when that is `nil` or `false` and `b` otherwise, and `a or b` gives `a` unless it is
`nil` or `false`. The type follows that: only the part of `a` that can be the result is in it.

```nebra
local function isBig(count: number): boolean return count > 3 end

local size = isBig(5) and "big"          -- false | string
if size then print(size:upper()) end     -- BIG
local label = isBig(1) and "big" or "small"    -- string
local width: number? = nil
local half = width and width / 2         -- number | nil
```

`cond and a or b` gives `b` as well when `a` is `nil` or `false`.

### String & Other

| Operator | Description       |
|----------|-------------------|
| `..`     | Concatenation, or a [range](./control-flow.md#ranges) between two numbers |
| `#`      | Length            |

### Bitwise (Lua 5.3+)

| Operator | Description  |
|----------|-------------|
| `&`      | Bitwise AND |
| `\|`     | Bitwise OR  |
| `~`      | Bitwise XOR |
| `~x`     | Bitwise NOT |
| `<<`     | Left shift  |
| `>>`     | Right shift |

## Alternative Boolean Operators

When `alt_boolean_operators = true` in config:

```nebra
print(a && b)        -- same as: a and b
print(a || b)        -- same as: a or b
print(!a)            -- same as: not a
print(a != b)        -- same as: a ~= b
```

These compile directly to their Lua equivalents.

## Increment / Decrement

Nebra adds C-style increment and decrement operators. Because `--` is a Lua comment, decrement uses `~~` instead:

```nebra
x++           -- post-increment (returns old value)
++x           -- pre-increment (returns new value)
x~~           -- post-decrement (returns old value)
~~x           -- pre-decrement (returns new value)
```

Works on any l-value:

```nebra
arr[i]++
obj.count~~
++matrix[x][y]
```

The value is a number, or an instance of a class whose [`operator +`](./classes.md#operator-overloading) or `operator -`
takes a number and gives a value that fits the variable. A variable with a literal type such as `1 | 2`, with an enum or with a type parameter as
its type cannot be stepped, since the result is any number (E2001). An element that is read through an
[`operator []`](./classes.md#operator-overloading), of a class or of an extension, needs an `operator []=` as well.

On its own, as in `x++`, it compiles to `x = x + 1`. Where the value is used, the assignment is written in front of
the statement, so

```nebra
local before = x++
local after = ++x
```

becomes

```lua
local before = x
x = before + 1
x = x + 1
local after = x
```

A `++` or `~~` at the start of a line belongs to what follows it, never to the value the line before ends with.

## Nil Coalescing (`??`)

Returns the left operand if it is not nil, otherwise the right operand:

```nebra
local name = user?.name ?? "Anonymous"
local port = config.port ?? 8080
```

The result has the type of `left` without `nil`, or of `right`; after a test told that `left` is `nil`, that of `right`
alone. The right operand is only evaluated when it is needed. This compiles to `left or right` where `left` cannot be `false`,
and to an `if` on a local variable otherwise.

## Non-Nil Assertion (`!`)

Asserts that a value is not nil. The type checker treats the result as non-nullable:

```nebra
local name: string? = getName()
print(name!)                   -- type: string (not string?)
```

The `!` postfix operator is a compile-time assertion. No runtime code is emitted.

## Optional Chaining (`?.`)

Safely access fields on a potentially nil value:

```nebra
local value = obj?.field       -- nil if obj is nil
local nested = a?.b?.c         -- chains safely
```

## Optional Call (`?()`)

Safely call a potentially nil function:

```nebra
local result = callback?()     -- nil if callback is nil
```

## Type Check (`is`)

Runtime type check:

```nebra
if x is number then
    print(x + 1)
end
```

See [Types](./types.md) for details.

## Type Cast (`as`)

Compile-time type assertion (no runtime effect):

```nebra
local n = value as number
```

A cast call gives one value, as one in parentheses does. To cast every value it returns, write a type for each:

```nebra
local count, name = readEntry() as (number, string)
```

## Operator Precedence (low to high)

1. `or`, `||`
2. `??`
3. `and`, `&&`
4. Comparison: `<`, `>`, `<=`, `>=`, `~=`, `==`, `!=`
5. `is`, `as`
6. `|` (bitwise OR)
7. `~` (bitwise XOR)
8. `&` (bitwise AND)
9. `<<`, `>>` (shifts)
10. `..` (concatenation, right-associative)
11. `+`, `-`
12. `*`, `/`, `//`, `%`
13. Postfix: `!`, `++`, `~~`
14. Unary: `not`, `!`, `#`, `-`, `~`, `await`, `++`, `~~`
15. `^` (exponentiation, right-associative)

## Configurable Concat Operator

`+` joins text when the type of one side is a string, and not when it may be a number as well. `concat_operator` in the config names another symbol for this:

```nebra
local msg = "Hello" + " " + "World"  -- compiles to .. in Lua
```

See [String Concat Operator](./strings.md#string-concat-operator).

## Runtime Type Introspection

### `typeof`

Returns a string describing the runtime type of a value. For classes and enums the returned string is the declared name; for primitives it matches Lua's `type()` result.

```nebra
print(typeof 42)            -- "number"
print(typeof "hi")          -- "string"
print(typeof myDog)         -- "Dog"
print(typeof Colors.Red)    -- "Colors" (when static type is known as enum)
```

A value that is `nil` gives `"nil"`, whatever type it is declared with. Where the compiler knows the type and that there is a value, as for literals and results of operators, it writes the name into the output. A variable of a primitive type becomes `type(value)`, and an enum, whose values are plain numbers and strings at runtime, is told by its static type. For anything else a runtime helper walks the metatable chain for a `__name` marker and falls back to `type()`. A class itself, `typeof Dog`, is a `"table"`.

### `instanceof`

Runtime check whether a value is an instance of the given class (including subclasses).

```nebra
if pet instanceof Dog then
    pet:bark()
end
```

Walks the metatable chain so both direct and inherited class matches return true. Returns `false` for non-table values or unknown classes.

## Constant Folding

An expression made only of literals is computed while compiling and written as its result, the way
Lua would compute it at runtime:

```nebra
print((1 + 2.0) * -0x3)    -- compiles to print((-9.0))
print(7 // 2, "a" .. 1)    -- compiles to print(3, "a1")
```

On targets with an integer subtype (Lua 5.3 and later), integers stay integers and floats stay
floats. Expressions whose result depends on the runtime are left as written: a division by zero,
results that are infinite or not a number, floats turned into text, and operators supplied by an
extension or a class.
