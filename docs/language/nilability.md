---
sidebar_position: 14
title: "Nilability & Optionals"
description: "Strict-nil mode, nil coalescing, the non-nil assertion, optional chaining and flow narrowing."
---

# Nilability & Optionals

Nebra tracks nullability in its type system and provides operators for safe nil handling.

## Nullable Types

Append `?` to a type to allow nil:

```nebra
local name: string? = nil        -- OK
local count: number = 1
```

By default a type without `?` says what a value is meant to be, but still lets `nil` through, as Lua code
relies on it in many places. [Strict nil mode](#strict-nil-mode) turns this into an error.

## Strict Nil Mode

With `strict_nil = true` in config, the compiler requires explicit handling of nullable values before using them as non-nil:

```nebra
local count: number = nil       -- error E2001: expected 'number', but got 'nil'

local name: string? = getName()
print(name)                     -- fine: print takes nil
print(#name)                    -- error E2006: 'string | nil' is possibly nil
local text: string = name       -- error E2001: expected 'string', but got 'string | nil'
if name ~= nil then
    print(#name)                -- fine: narrowed to string
end
```

Strict nil mode also requires every field whose type does not allow nil to be initialized: by a
default value, or for a field of the instances by an assignment on every path of the constructor.
Otherwise the field would start as nil:

```nebra
class Account
    id: number                  -- error: never initialized
    owner: string               -- fine: assigned in the constructor
    note: string?               -- fine: may be nil
    balance: number = 0         -- fine: has a default
    static bank: string         -- error: a static field needs a default

    constructor(owner: string)
        self.owner = owner
    end
end
```

`self["owner"] = owner` counts like `self.owner = owner`, and a path that ends in an error needs no
assignment, since it creates no instance. An assignment in a method the constructor calls does not
count; give such a field a default or make it nullable.

## Non-Nil Assertion (`!`)

Assert that a value is not nil. The type checker treats the result as non-nullable:

```nebra
local name: string? = getName()
local safe: string = name!        -- assert non-nil
print(name!)                      -- use inline
```

This is a compile-time assertion only. No runtime code is emitted. If the value is nil at runtime, Lua will produce its normal nil errors.

## Optional Chaining (`?.`)

Access fields on a potentially nil object. Returns nil if the object is nil:

```nebra
local city = user?.address?.city
```

Compiles to:

```lua
local _t1 = user and user.address
local city = _t1 and _t1.city
```

## Optional Call (`?()`)

Call a function only if it's not nil:

```nebra
local result = callback?()
local value = obj?.method?()

callback?("done")                -- also as a statement
```

The arguments are only evaluated when there is a function to call.

## Nil Coalescing (`??`)

Provide a default value when an expression is nil:

```nebra
local name = user?.name ?? "Anonymous"
local port = config.port ?? 8080
local list = getData() ?? {}
```

Right-associative: `a ?? b ?? c` means `a ?? (b ?? c)`.

## Nil Narrowing in Conditionals

The type checker narrows types based on nil checks. Other conditions narrow types too, see
[Narrowing a Type](./types.md#narrowing-a-type):

```nebra
local x: string? = getInput()

if x ~= nil then
    -- x is narrowed to `string` here
    print(x .. "!")
end

if x == nil then
    -- x is `nil` here
    return
end
-- x is `string` after the nil guard
```

A guard branch counts as taken care of when it exits by any means - `return`, `break`, or a call to
a function that returns [`never`](./types.md#the-never-type):

```nebra
local y: string? = getInput()

if y == nil then
    error("no input")
end
print(#y)               -- y is `string` here

local z: string = getInput() or error("no input")
```

The narrowing lasts until the variable is assigned again. From then on the new value tells what the variable holds. The
value in the declaration does not: `local size: number? = 5` may be `nil` for the checks until it is tested or assigned.
A function called in between that sets the variable to `nil` is not noticed, so test again after such a call:

```nebra
if y == nil then return end
-- y: string
y = nil                 -- allowed: the type it was declared with counts
y = "text"
print(#y)               -- y is `string` again
```

## Configuration

```toml
[rules]
strict_nil = false    # true: require explicit nil handling
```

With `strict_nil`, a value of a type without `?` may not be missing either:

- A local declared without a value has to get one before it is read, on every way that leads there:

  ```nebra
  local size: number
  if wide then size = 20 end
  print(size)             -- error: may be read before it has a value
  ```

  A read inside a nested function is not checked, and neither is a variable a nested function assigns.
- A field without a default value has to be assigned on every way through the constructor, also where
  it returns early.
- A function without a declared return type that may end without a `return` gives a value that may be `nil`:

  ```nebra
  local function find(names: string[], wanted: string)
      for index, name in ipairs(names) do
          if name == wanted then return index end
      end
  end

  local place: number = find({ "a" }, "b")     -- error: expected 'number', but got 'number | nil'
  ```

An entry of a map is removed by assigning `nil`, as in Lua, although the type of its values does not allow it:

```nebra
local ages: { [string]: number } = { ann = 36, ben = 41 }
ages.ann = nil            -- removes the entry
ages["ben"] = nil         -- the same
```
