---
sidebar_position: 7
title: "Tables"
description: "Table constructors, named-function fields, type annotations and the configurable index base."
---

# Tables

Tables are Lua's only data structure. Nebra supports all Lua table syntax with optional type annotations.

## Table Constructors

### Array-Style

```nebra
local arr = {1, 2, 3, 4, 5}
local names: string[] = {"Alice", "Bob", "Charlie"}
```

### Record-Style

```nebra
local point = {x = 10, y = 20}
local config: {[string]: any} = {host = "localhost", port = 8080}
```

### Bracket Keys

```nebra
local map = {
    ["key with spaces"] = 1,
    [42] = "number key",
    [true] = "bool key"
}
```

### Mixed

```nebra
local mixed = {
    1, 2, 3,              -- positional
    name = "test",          -- named
    [10] = "explicit"       -- bracket
}
```

Nebra has no type for a table that is a list and has named fields at once. Such a literal is an open table: every field
can be read and set, and neither its fields nor the calls of its functions are checked. Where a type with fields is
written, `local options: { name: string } = { 1, 2, name = "test" }`, that type is checked instead.

### Named Functions

A field may be written as a named function. It is shorthand for the `name = function ... end` form
and produces the same string key:

```nebra
local ops = {
    function add(a: number, b: number): number
        return a + b
    end,
    function negate(v: number): number
        return -v
    end,
}

```

is the same as

```nebra
local ops = {
    add = function(a: number, b: number): number
        return a + b
    end,
    negate = function(v: number): number
        return -v
    end,
}
```

`async` works the same way:

```nebra
local store = {
    async function read(key: string): string
        return await fetchValue(key)
    end,
}
```

The shorthand needs an identifier after `function`. A `function` followed by `(` is still an
anonymous function and still takes an integer key, so both forms mix freely:

```nebra
local handlers = {
    function onStart() print "start" end,   -- key "onStart"
    function() print "anonymous" end,        -- key 1
    label = "tail",
}
```

The separator between fields is required, exactly as for any other field, and a trailing one is
allowed. Integer and computed keys still need the bracket form (`[1] = function() end`).

There is no `function t:method() end` form inside a table constructor. Write the `self` parameter
out when you want the field to be callable with `:`:

```nebra
local counter = {
    total = 0,
    function bump(self: any, by: number): number
        self.total = self.total + by
        return self.total
    end,
}

counter:bump(3)
```

Lua passes the receiver of `:` to whatever it calls. Calling a function held by a field with `:` is therefore a
warning when the function has no parameter for it, because every declared parameter ends up shifted by one.
This holds for the fields of tables, classes and interfaces alike:

```nebra
local t = { function greet(name: string) print(name) end }
t:greet("world")    -- warning: 'greet' declares no 'self' parameter
t.greet("world")    -- fine
```

A first parameter that is called `self`, or whose type takes the receiver, is the place for it.

### Empty Table

```nebra
local empty = {}
local typed: number[] = {}
local map: {[string]: number} = {}
```

`empty` has no type to check, so it takes list elements and keys of any kind. See
[Tables Without a Type](./types.md#tables-without-a-type).

### Fields Added Later

A table written with fields has a type with those fields. What the file gives it further down, by its name or
through the `self` of one of its methods, belongs to it as well:

```nebra
local config = { debug = false }

function config.load(path: string): number
    return #path
end
config.name = "demo"

config.load("a")            -- load: (string) -> number
print(config.name:upper())  -- name: string
print(config.nmae)          -- error E403D: no such field
```

A field that is assigned in several places holds any value. The key may be any text, as in
`config["log-level"] = 2`, and another name for the table does as well:

```nebra
local settings = config
settings.path = "x"
print(config.path)          -- x
```

It works the same way for list elements of a table with fields, whose type is `any`, and for fields of a list:

```nebra
local stack = { top = 0 }

function stack.push(value: any)
    stack[stack.top] = value
    stack.top = stack.top + 1
end

local lines = { "a", "b" }
lines.count = #lines
print(lines.count)          -- 2
print(lines.total)          -- error E403D: no such field
```

A variable with an annotation has just the fields of its type. A `string[]` has none at all, so `list.push`,
`list.length` and `list["first"]` are errors (E2012): the length is `#list`, and `table.insert(list, value)` adds an
element, which has to fit the type of the list.

### Tables with Different Fields

A list of tables takes the fields of all of them. One that some of the tables lack may be `nil`:

```nebra
local tests = {
    { input = "a" },
    { input = "b", skip = true },
}

for _, test in ipairs(tests) do
    if not test.skip then print(test.input) end    -- skip: boolean?
end
```

The same goes for a function that returns different tables and for the tables of `cond and a or b` and `match`. Where
one field has a `number` in one table and a `string` in another, the type is `any`. Write a type for such a list.

### Classes Made of Metatables

A table with an `__index` is what Lua code builds its classes from. It may stand for objects with more fields than
it has itself, so reading a field it does not have gives `any` instead of an error, and a table that is given a
metatable with `setmetatable` can have any field, method and operator:

```nebra
local Animal = {}
Animal.__index = Animal

function Animal.new(name: string)
    local self = setmetatable({}, Animal)
    self.name = name
    return self
end

function Animal:speak(): string
    return self.name .. " speaks"
end

local dog = Animal.new("Rex")
print(dog:speak(), dog.age)    -- Rex speaks    nil
```

Existing code compiles this way. A [class](./classes.md) does the same and has its members checked.

## Field Separators

Both `,` and `;` are valid separators. Trailing separator is allowed:

```nebra
local a = {1, 2, 3,}
local b = {x = 1; y = 2; z = 3;}
```

## Type Annotations on Tables

```nebra
-- Typed as array
local nums: number[] = {1, 2, 3}

-- Typed as map
local scores: {[string]: number} = {alice = 100, bob = 85}

-- Typed as struct
local user: {name: string, age: number} = {name = "Alice", age = 30}
```

## Index Base

With `index_base = 0` in config, array indices are adjusted from 0-based to Lua's 1-based:

```nebra
local arr = {10, 20, 30}
print(arr[0])    -- compiles to arr[1], prints 10
print(arr[1])    -- compiles to arr[2], prints 20
```

The index operator and `ipairs` follow the index base, for every key that is a number: `scores[5]` of a map with
number keys is stored under 6 as well. What Lua's own functions take and return does not change:

| Follows `index_base` | Counts from 1 as in Lua |
|----------------------|-------------------------|
| `t[i]`, the index of `ipairs(t)` | the key of `pairs(t)` and `next(t)` |
| | `#t`, so the last element is `t[#t - 1]` |
| | `table.insert`, `table.remove`, `table.concat`, `string.sub`, `select` and other library functions |

So a number key from `pairs` is one higher than the index of the same value:

```nebra
local ages: { [number]: string } = {}
ages[5] = "five"

for key, value in pairs(ages) do
    print(key, value, ages[key - 1])    -- 6  five  five
end
```

Set `index_base = 1` in a project that keeps values under numbers such as player ids, or that is ported from Lua.
Then a key is the same everywhere.
