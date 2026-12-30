---
sidebar_position: 3
title: "Functions"
description: "Named, local and anonymous functions, default parameters, varargs, overloads and multi-return."
---

# Functions

## Named Functions

```nebra
function add(a: number, b: number): number
    return a + b
end
```

## Local Functions

```nebra
local function multiply(x: number, y: number): number
    return x * y
end
```

A function declared without `local` or `export` is a global, as in Lua, also when it is declared
inside a block or another function. If the name is already a local, a parameter or a function
declared outside of the block, `function name()` assigns that one instead:

```nebra
local isEven: (number) -> boolean

local function isOdd(n: number): boolean
    return n ~= 0 and isEven(n - 1)
end

function isEven(n: number): boolean      -- assigns the local above
    return n == 0 or isOdd(n - 1)
end
```

## Definition Order

The functions, classes, enums, imports and `extend` blocks of a file are declared before its first
statement, so a function body can use one written further down. The same goes for those of a block
or function. Each of them only exists once its definition has run, though, since code runs from top
to bottom. Code that runs right away and reaches a definition further down is therefore an error:

```nebra
local function makeShape(): Shape
    return new Shape()          -- fine: runs only when called
end

local early = makeShape()       -- error: calls makeShape before class Shape has run
print(1.hour)                   -- error: the extend block below has not run yet

class Circle extends Shape      -- error: Shape is defined further down
end

class Shape
end

extend number
    get hour(): number
        return self * 3600
    end
end

local late = makeShape()        -- fine
```

Function bodies, method bodies and closures run later and may use any of these definitions; only
code that runs right away, including static field defaults and the class a class extends, has to
come after what it uses. The check follows the functions, constructors, methods, getters, setters and
operators such code calls, also a function kept in a variable or a table of the same block, unless something else is
assigned over it. A function that is only stored or passed on, such as an event handler,
does not count as called, nor does a method Lua calls by itself, such as `__tostring` for `print`. A `local` is
different: like in Lua, it exists from the statement after its
declaration on, and nothing above can use it. See [Scope](variables.md#scope).

A name that exists around a block wins over a function, class or enum the block defines further down. Until its
definition has run, the name means the outer one, as in Lua:

```nebra
local function label(): string return "outer" end

do
    print(label())              -- outer
    local function label(): string return "inner" end
    print(label())              -- inner
end
```

## Method Syntax

```nebra
function obj:method(x: number): string
    return tostring(x)
end
```

In `function T:method(...)`, `self` is the table `T` and has its type, so `self:SetModel(...)` is
checked against what `T` is. Where `T` declares a member `method` of a function type, the
parameters without an annotation take their types from it, the same way `function T.field(...)`
does:

```nebra
function ENT:Touch(other)        -- other: Entity, from ENT's Touch field
    self:SetModel("box.mdl")     -- self: ScriptedEntity
end
```

Both forms are checked like the assignment `T.field = function(...)`: where `T` has a type, because it is annotated,
an object or a table of the runtime, a function that does not fit the field is an error, and so is a name the type of
an annotated variable or an object does not have:

```nebra
local handlers: { run: (count: number) -> number } = { run = function(count) return count end }

function handlers.run(count) return count + 1 end           -- count: number
function handlers.run(text: string): string return text end -- error E2001
function handlers.stop() end                                -- error E403D: no such field
```

A table without an annotation takes new functions, see [Fields Added Later](tables.md#fields-added-later), and so do
the tables of the runtime, such as `string`.

## Anonymous Functions

```nebra
local square = function(x: number): number
    return x * x
end

table.sort(items, function(a, b) return a < b end)
```

Inside a table constructor a function field may carry its name directly - see
[Named Functions in tables](./tables.md#named-functions):

```nebra
local ops = { function add(a: number, b: number): number return a + b end }
```

## Default Parameters

```nebra
function greet(name: string, greeting: string = "Hello"): string
    return greeting .. ", " .. name
end

greet("Alice")              -- "Hello, Alice"
greet("Bob", "Hi")          -- "Hi, Bob"
```

Default parameters compile to `if param == nil then param = default end` checks at the start of the function body. They
are filled in from left to right, so a default value may use the parameters in front of it. Reading the parameter itself
or a later one with a default value is an error (`E1021`).

## Arguments of a Call

The number of arguments is checked as well as their types (E2004):

```nebra
local function move(x: number, y: number, speed: number?): nil end

move(1, 2)                  -- fine: speed may be nil
move(1, 2, 3)
move(1)                     -- error: this function takes 2 to 3 argument(s), but 1 were supplied
move(1, 2, 3, 4)            -- error: one argument too many
```

A parameter may be left out when it has a default value, when every parameter from it on may be `nil`, or when it has
no type. An argument beyond the last parameter is an error, unless the function takes `...` or its last
parameter is `any` or has no type. So functions with parameters without a type take what they do in Lua:

```nebra
local function log(message, level)
    print(level or "info", message)
end

log("started")              -- level is nil
log("stopped", "warn", 5)   -- 5 is dropped, as in Lua
```

A function without parameters takes no arguments, although Lua would drop them:

```nebra
local function refresh() end

refresh(5)                  -- error: this function takes 0 argument(s), but 1 were supplied
```

Give it `...` where callers pass something it does not need. A function without parameters can still be passed to code
that calls it with some, such as a callback.

With [`allow_any = false`](../advanced/configuration.md#rules---type-safety-knobs) every parameter needs a type.

As in Lua, a call written as the last argument passes every value it returns, each to the next parameter. Values
beyond the last parameter are dropped then, without an error.

## Variadic Functions

### Standard Varargs

```nebra
function printf(fmt: string, ...)
    print(string.format(fmt, ...))
end
```

With a type, as in `...: number`, every value in `...` has it, wherever `...` is used:

```nebra
function largest(...: number): number
    local first, second = ...                  -- numbers
    local all = { ... }                        -- number[]
    return select("#", ...) == 0 and 0 or math.max(...)
end
```

Without one the values are `any`.

### Named Varargs

Give a name and type to the variadic parameter. Inside the function, the name holds the
arguments as an array (`number[]` here):

```nebra
function sum(...values: number): number
    local mut total = 0
    for _, v in ipairs(values) do
        total = total + v
    end
    return total
end

sum(1, 2, 3)   -- 6
```

`...` stays available as well, for passing the arguments on unchanged, as in `print(...)`.

## Overloading

Several functions may share a name as long as their parameters differ, in number or in type:

```nebra
function format(x: number): string
    return tostring(x)
end

function format(x: number, decimals: number): string
    return string.format("%." .. decimals .. "f", x)
end

function format(x: string): string
    return "\"" .. x .. "\""
end

function format(...: any): string
    return "(" .. select("#", ...) .. " values)"
end

format(3.14)        -- "3.14"
format(3.14, 1)     -- "3.1"
format("hi")        -- "\"hi\""
format(true, nil)   -- "(2 values)"
```

The compiler picks the overload whose parameters fit the arguments best. When it can tell which
one a call means, the call goes straight to that overload: each one is compiled to its own Lua
function, such as `format__number_number`. The plain name `format` is a dispatcher that picks the
overload at runtime from the number and the types of its arguments. It handles calls with
arguments typed `any`, functions passed around as values, and calls from other modules:

- Primitives are told apart by `type()`.
- Literal types and enums are told apart by their values, so an overload taking `"on"` is tried
  before one taking `string`.
- Classes are told apart by their class, so an overload taking `Square` is tried before one
  taking the `Shape` it extends.
- Interfaces are recognised by the interfaces a class implements.
- Lists, maps and struct types are plain tables. They are told from objects of a class, but not by
  what they contain: with an overload for `number[]` and one for `string[]`, a list typed `any` goes
  to the first of them. An overload for `table` is tried after those, and it is the one for a value typed `table` and
  for objects of a class.
- An overload with a parameter for every argument is tried before one that would drop some.
- A varargs overload is tried last and catches whatever the others do not, as far as the type of its `...` allows. Of several, one with more
  parameters in front is tried first: `(level: number, text: string, ...: any)` comes before
  `(level: number, ...: any)`, and that before `(...: any)`. The type of `...` counts as well:
  `(...: number)` takes numbers only and is tried before `(...: any)`, and overloads may differ in nothing else.

The order in which the overloads are written does not matter. What a subclass adds to the overloads of a method it inherits
is described under [Overloads of Inherited Methods](./classes.md#overloads-of-inherited-methods).

As in Lua, arguments beyond the parameters are dropped when the last argument is a call giving
several results, or when the caller does not know the function, as in a callback:

```nebra
function show(x: number): string
    return "number"
end

function show(x: string): string
    return "string"
end

print(show(("a"):gsub("a", "b")))    -- string, the number of replacements is dropped
```

Like in Java or C#, the compiler chooses by the type a value has where it is called. A `Square`
held in a variable typed `Shape` goes to the `Shape` overload. Only an argument typed `any` is
matched by its runtime value: where that decides between overloads, the call goes through the dispatcher, which looks at the
values of all arguments. The result of such a call has the type that covers the results of all overloads that may take
it, or is `any` without one.

Two overloads with the same parameter types are an error, even if their return types differ,
since no call could choose between them. So are two whose types are the same at runtime
(`E4078`), such as two function types, two struct types, or `List<number>` and `List<string>`: the
dispatcher could not tell them apart. Give them different names, or one parameter with a union type.

A function of your own that has the name of a generated one, such as `format__number`, keeps it, and
the overload gets another name. Lua code should therefore call the plain name. Class methods overload the same way, including methods
a subclass adds to or overrides from its base class.

## Multi-Return

```nebra
function divide(a: number, b: number): (number, number)
    return math.floor(a / b), a % b
end

local quotient, remainder = divide(10, 3)
```

### Passing Results On

`return f()` passes on every result of `f`, as in Lua, so all of them have to fit the declared return type:

```nebra
function quotient(a: number, b: number): number
    return divide(a, b)        -- error: divide returns (number, number)
end
```

Parentheses keep the first result only: `return (divide(a, b))`.

## Functions without a Return Type

A function written without a return type has the type of what its body returns. The same holds for function values, methods,
getters, operators, extension members and default methods of interfaces:

```nebra
local function half(value: number)
    return value / 2
end

local text: string = half(3)     -- error: half returns a number
```

- A method that overrides another one, or implements one of an interface, returns what is declared or found out for that one.
- Values with nothing in common, such as `1` and `"a"`, make the result `any`. With `allow_any = false`, that is an error
  (`E2015`): declare the type.
- With [`strict_nil`](./nilability.md#configuration), the result may be `nil` when the body can end without a `return`, or has
  one without a value.
- Code further up in the file sees `any`, since the body has not been looked at yet. Declare the return type of what other
  code relies on.

## Return Statement

```nebra
function getValue(): number
    return 42
end

-- No return value
function doWork(): void
    print("working")
end

-- Never returns: always raises, exits, or loops forever
function panic(message: string): never
    error("panic: " .. message)
end
```

A `never` function may not return a value, and the compiler rejects it if any path can reach its
end. Code after a call to one is reported as unreachable. See
[The `never` Type](./types.md#the-never-type).

## A Parenthesis at the Start of a Line

As in Lua, a line break does not end a statement. A line starting with `(` goes on with the call or value the line
above ends with:

```nebra
local handler: any = getHandler()
prepare(handler)
(handler as Service):start()    -- warning: calls the result of prepare(handler)
```

This means `prepare(handler)(handler as Service):start()`, so the compiler warns about it. End the line above with `;` to start
a new statement. If the call is meant, write the `(` on the line of what it calls.
