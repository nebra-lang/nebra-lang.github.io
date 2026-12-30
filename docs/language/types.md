---
sidebar_position: 1
title: "Type System"
description: "Primitives, nullable and union types, arrays, maps, structs, tuples, generics, never, and the is/as operators."
---

# Type System

Nebra adds an optional, gradual type system to Lua. All type annotations are compile-time only and stripped from the generated Lua output.

## Primitive Types

| Type      | Description            |
|-----------|------------------------|
| `number`  | Any number (int/float) |
| `string`  | Text                   |
| `boolean` | `true` or `false`      |
| `nil`     | The nil value          |
| `any`     | Opt out of type checks |
| `void`    | No return value        |
| `function`| Any function           |
| `table`   | Any table              |
| `thread`  | A coroutine            |
| `userdata`| Opaque userdata        |
| `never`   | The call never returns |

```nebra
local count: number = 42
local name: string = "Nebra"
local active: boolean = true
```

## Nullable Types

Append `?` to make a type nullable (equivalent to `T | nil`):

```nebra
local name: string? = nil
local age: number? = 25
```

## Union Types

Use `|` to allow multiple types:

```nebra
local id: string | number = "abc"
local result: boolean | nil = true
```

What every type of a union has can be used right away: `#value` on a `string | number[]`, or a field all
of them have. For the rest, find out first which one the value is, see [Narrowing](#narrowing-a-type).

## Array Types

Append `[]` for arrays:

```nebra
local nums: number[] = {1, 2, 3}
local matrix: number[][] = {{1, 2}, {3, 4}}
local names: string?[] = {"a", nil, "c"}  -- array of nullable strings
local data: number[]? = nil               -- nullable array
```

## Map Types

```nebra
local config: { [string]: number } = { timeout = 30, retries = 3 }
local lookup: { [number]: string } = { [1] = "one", [2] = "two" }
```

## Tables Without a Type

A table that starts empty and has no annotation takes what plain Lua code does with it, as a list and
with keys of any kind. What is read from it is `any`:

```nebra
local counts = {}
counts["a"] = (counts["a"] or 0) + 1

local names = {}
table.insert(names, "Nebra")
```

Annotate it, as in `local counts: { [string]: number } = {}`, to have its keys and values checked.

## Struct Types

Named fields with types:

```nebra
local point: { x: number, y: number } = { x = 10, y = 20 }
local user: { name: string, age: number, active: boolean }
```

Struct types are checked by their shape. A table fits a struct type when it holds every field the
type declares with a fitting value. A field typed `T?` may be left out, and fields beyond the declared
ones are allowed. That makes typed option tables work:

```nebra
function spawn(options: { x: number, z: number? }): nil
    print(options.x, options.z ?? 0)
end

spawn({ x = 1, z = 2 })
spawn({ x = 1 })              -- z is optional
spawn({ z = 2 })              -- error: x is missing
```

A table literal also fits an [interface](./interfaces.md#tables-as-interfaces) in the same way.

### Meta Fields

`meta` in front of a field says that the table has it through its metatable. A `meta __call` lets the table be
called, with its parameters checked like those of a function. The first one is the table itself:

```nebra
local label: { meta __call: (any, number) -> string } = setmetatable({}, {
    __call = function(self, count: number): string return "no. " .. count end
})
print(label(5))    -- no. 5
label("x")         -- error: a number is expected
```

A `meta __index` answers for every field the type does not name, with the type its function returns, and
`meta __newindex` says which values such a field takes. Both may also be a table instead of a function:

```nebra
local sizes: { meta __index: (any, string) -> number, base: number } = setmetatable(
    { base = 1 },
    { __index = function(_, key: string) return #key end }
)
print(sizes.base, sizes.width)    -- 1    5
```

The operators work the same way: `__add` and the other arithmetic ones, `__unm`, `__len`, `__concat`, `__eq`,
`__lt`, `__le` and the bitwise ones. Both operands have to fit the parameters, and an operator gives what its
function returns. The operators work on every target, also where Lua itself does not have them:

```nebra
local distance: { value: number, meta __add: (any, number) -> string } = setmetatable({ value = 2 }, {
    __add = function(self, more: number): string return (self.value + more) .. " m" end
})
print(distance + 3)      -- 5 m
print(distance + "x")    -- error: a number is expected
```

`meta` has this meaning only there and stays usable as a name everywhere else.

## Function Types

```nebra
local callback: (number, string) -> boolean
local handler: (string) -> void
local factory: () -> (number, string)       -- multi-return
local named: (entity: number, value: string?) -> nil  -- parameter names show up in hover and completion
```

A function literal whose parameters have no annotation takes their types from the function type it is written for: a call argument, an annotated local, a field, an assignment target or a field of a table literal. The same goes for a function declared on a field, such as `function love.update(dt)`. In a generic call the type parameters are filled in from the other arguments first:

```nebra
local function on(name: string, callback: (number) -> nil): nil
    callback(1)
end

on("tick", function(delta)          -- delta: number
    print(delta + 1)
end)

local labels = map({ 1, 2 }, function(item)   -- map from Generics below, item: number
    return tostring(item)
end)                                           -- string[]
```

A parameter with an annotation keeps it, and a function literal without an expected type takes anything, as before.

The result has to fit too. `nil` and `void` mean the same, a function that returns nothing, and a function that returns something else is no such function. Declare the result as `any` where it does not matter:

```nebra
local function each(items: number[], run: (number) -> any): nil
    for _, item in ipairs(items) do
        run(item)
    end
end

each({ 1, 2 }, function(item) return item * 2 end)
each({ 1, 2 }, function(item) print(item) end)
```

A `...T` at the end takes any number of further arguments of type `T`:

```nebra
local log: (text: string, ...any) -> nil = function(text: string, ...: any): nil
    print(text, ...)
end

log("done")
log("moved", 10, 20)
```

## Tuple Types

For multi-return values:

```nebra
function multi(): (string, number, boolean)
    return "ok", 42, true
end

local text, count, done = multi()       -- string, number, boolean
local first: string = multi()           -- a single variable takes the first value
```

A variable holds one value, so a tuple is the type of what a function returns, not of a variable, a parameter or a field (E2052). As in
Lua, a call written last in a list gives all of its values, as in `print(multi())` or
`{ multi() }`, and one written before others or in parentheses gives the first only.

`(string, number)?` makes each of the results nullable, and a union of tuples joins them position by position:

```nebra
function read(path: string): (string, number)?      -- the same as (string?, number?)
function load(path: string): (Config, nil) | (nil, string)   -- the same as (Config?, string?)
```

## Variadic Return Types

Use `...T` to return an arbitrary number of values of type `T` - the counterpart of a variadic
parameter. It is valid as a function return type or as the trailing element of a tuple return, and for the last parameter in
the type of a function. In the middle of a tuple it takes the types behind it along, as nobody knows where they start:
`(string, ...number, boolean)` is `(string, ...(number | boolean))`. The `...` covers a whole union:
`...number | string` is `...(number | string)`, as for a parameter.

```nebra
function forward(arr: number[]): ...number
    return table.unpack(arr)          -- any number of numbers
end

function tagged(): (string, ...number)
    return "point", 10, 20, 30        -- a string followed by zero-or-more numbers
end

local a, b, c = forward({1, 2, 3})    -- each binds to a number
local tag, x, y = tagged()            -- tag: string, x/y: number
```

A `...T` return may yield zero values, so - like `void` - it is exempt from the "must return a
value" check. When captured by a single variable it collapses to `T`.

How many values such a call gives is only known when the program runs. The same goes for a call typed `any`. Written last
in a `return`, its values are taken to be enough for the places left, and only their type is checked:

```nebra
local unknown: any = tostring

local function describe(value: any): (number, string)
    return 1, unknown(value)          -- any fits the string
end

local function firstTwo(list: number[]): (number, number)
    return table.unpack(list)
end
```

## Literal Types

A string, number or boolean literal is a type that holds just that value, usually in a union:

```nebra
local mode: "fast" | "slow" = "fast"
local level: 1 | 2 | 3 = 2
local flag: true = true

mode = "medium"                     -- error: expected '"fast" | "slow"', but got '"medium"'

local function speedOf(mode: "fast" | "slow"): number
    return mode == "fast" and 2 or 1
end
```

A literal type is used like its base type, so `mode .. "!"`, `#mode` and `level + 1` work, and it fits wherever its base type does. A plain `string` does not fit a literal type, since it may hold any text. A literal keeps its literal type only where one is expected; `local name = "fast"` is still a `string`.

Comparing with a value the type does not hold is a warning (E2030), since a misspelled `mode == "fsat"` would never be true. So is comparing values of two enums, or of two other types that have nothing in common, such as a table and a number, unless both of them may be `nil` and equal by that: without [`strict_nil`](./nilability.md) that is every variable.

## `keyof` and Indexed Access Types

`keyof T` is the union of the names of the fields of a struct, class or interface, each as a string literal type. `T[K]` is the type of the field `K` of `T`, or the union of several fields for a union of names. Together with a type parameter they type an event map, where each event name has its own callback:

```nebra
interface AppEvents
    "user:login": (LoginEvent) -> nil
    "user:logout": () -> nil
    tick: (number) -> nil
end

declare function on<K extends keyof AppEvents>(name: K, callback: AppEvents[K]): nil

on("user:login", function(event)    -- event: LoginEvent
    print(event.userId)
end)
on("tick", function(delta)          -- delta: number
end)
on("user:logn", function() end)     -- error: expected '"user:login" | "user:logout" | "tick"', but got '"user:logn"'
```

The call fills in `K` with the literal type of the name it is given, so `AppEvents[K]` is the type of that one field. A field whose name is no identifier is written as a string, such as `"user:login"`, and read with an index: `events["user:login"]`. A table literal written for such a type uses string keys for those fields:

```nebra
local events: AppEvents = {
    ["user:login"] = function(event) print(event.userId) end,
    ["user:logout"] = function() end,
    tick = function(delta) end,
}
```

`keyof` of a type without fields, such as `keyof number`, and an indexed access naming a field the type does not have are errors. Mapped, template literal and conditional types are not supported.

## Utility Types

Four built-in types make a struct type from the fields of a struct, class or interface, so a second type does not have to be declared by hand:

| Type | Fields |
|---|---|
| `Partial<T>` | every field of `T`, made optional |
| `Required<T>` | every field of `T`, without `nil` |
| `Pick<T, K>` | the fields of `T` that `K` names |
| `Omit<T, K>` | every field of `T` except those `K` names |

`K` is a string literal type or a union of them, such as `"name" | "email"` or `keyof Timestamps`. Fields include inherited ones; methods, getters and operators are not part of the result.

```nebra
class User
    name: string = ""
    email: string = ""
    age: number = 0
end

local function update(user: User, changes: Partial<User>): nil
    user.name = changes.name ?? user.name
    user.age = changes.age ?? user.age
end

update(user, { age = 31 })              -- the other fields may be left out
update(user, {})
update(user, { age = "31" })            -- error: age is a number

local function contact(person: Pick<User, "name" | "email">): string
    return person.name .. " <" .. person.email .. ">"
end
```

The result is a struct type, checked by its shape like any other, so a table literal written for it takes its fields and callbacks. Used with a type parameter, such as `Partial<T>`, it stands for the fields of the type the call fills in; inside the body a type parameter bounded by a class stands for the fields of that class. They are declared in the standard library with [`declare type`](declarations.md#declaring-built-in-types), so the editor completes and documents them; a declaration of the same name, such as your own `class Partial<T>`, takes precedence. A utility type of a type without fields, and a `Pick` or `Omit` naming a field the type does not have, are errors.

## Generics

Functions, methods, classes and interfaces can take type parameters:

```nebra
local function first<T>(items: T[]): T?
    return items[0]
end

local function map<T, U>(items: T[], f: (T) -> U): U[]
    local out: U[] = {}
    for i, item in ipairs(items) do
        out[i] = f(item)
    end
    return out
end
```

A call fills in the type parameters from its arguments, through lists, maps, tuples, `?` and the signature of a callback, so its result has the specialized type:

```nebra
local name = first({ "a", "b" })              -- string?
local lengths = map({ "a", "bb" }, function(s: string): number
    return #s
end)                                            -- number[]
```

When a type parameter is told by several arguments, it takes the wider of their types, or their union. One that no argument tells is `any`, as for a parameter that was left out.

A bound limits what a type parameter takes and gives it the members of the bound: `extends` names a class or another type, `implements` one or more interfaces. In `<T implements Named, U>` the name after the comma is a further type parameter when no type is called `U`, and a second interface for `T` when there is one.

```nebra
local function describe<T implements Named>(value: T): string
    return value:label()                        -- a method of Named
end

describe(new Tag())                             -- Tag implements Named
describe(5)                                     -- error E4022: a number does not
```

A bound holds wherever the type parameter is filled in: in calls, with `new` and in written types, so `Cage<string>` is an error for a `class Cage<T extends Animal>`.

A bound may name the type parameter itself and those around it, of the same function or of its class. Each call checks it with what they stand for:

```nebra
interface Comparable<T>
    method compare(other: T): number
end

local function largest<T implements Comparable<T>>(a: T, b: T): T
    return a:compare(b) > 0 and a or b
end

largest(1, 2)                                   -- error E4022: a number is no Comparable<number>

class Record<T>
    value: T
    constructor(value: T) self.value = value end
    function get<K extends keyof T>(key: K): T[K]
        return self.value[key]
    end
end

local record = new Record({ name = "Ada", age = 36 })
local age: number = record:get("age")
record:get("email")                             -- error: expected '"name" | "age"', but got '"email"'
```

Inside the body of a generic function, class, method or interface default, a type parameter stands for one type the caller chooses. It is no value, so `return T` is an error (`E4069`). Only a value of that type parameter fits it, and it fits only what its bounds fit:

```nebra
local function wrap<T>(value: T): T
    local copy: T = value       -- fine
    local wrong: T = 5          -- error: 5 is not a T
    return value
end

local function add<T>(a: T, b: T): T
    print(a + b)                -- error: T is not known to be a number
    return a
end
```

A test tells more about such a value, and it stays a value of the type parameter. Where `value` is known to be a string, that string fits `T` as well, also through a copy of it. A string made on the spot does not, even there:

```nebra
local function trimmed<T>(value: T): T
    if value is string then
        print(value:upper())    -- fine, value is a string
        return value            -- fine, and it is still a T
    end
    return value
end

local function shouted<T>(value: T): T
    if value is string then
        return value:upper()    -- error: a new string is not a T
    end
    return value
end
```

At a call site the type parameters stay open and are inferred from the arguments, so `wrap(5)` and `wrap("x")` both work, also as a recursive call inside `wrap` itself.

A call inside such a body fills in the type parameters of the function it calls, while those of the body stay the types they stand for. A callback `f: (T) -> nil` of the body takes a `T` and nothing else:

```nebra
local function visit<T>(items: T[], f: (T) -> nil): T?
    f(items[0])                 -- fine
    f(5)                        -- error: 5 is not a T
    return first(items)         -- T?, with the T of visit
end
```

A generic class is written `Box<T>` and used as `Box<number>`. Naming it without type arguments, as `Box`, is an error in annotations as well as in `extends` and `implements`. Each instantiation is its own type whose members have the type arguments filled in, so what the methods of a `Box<number>` return is specialized just like a generic function's result. `new` infers the type arguments from the constructor's arguments:

```nebra
class Box<T>
    value: T

    constructor(value: T)
        self.value = value
    end

    function map<U>(f: (T) -> U): Box<U>
        return new Box(f(self.value))
    end
end

local box = new Box(1)                          -- Box<number>
local n: number = box.value
local label = box:map(function(x: number): string
    return tostring(x)
end)                                            -- Box<string>
local wrong: string = box.value                 -- error: number is not a string
```

Type arguments also pass through `extends` and `implements`, and through interfaces:

```nebra
interface Source<T>
    method next(): T?
end

class Stack<T> implements Source<T>
    -- ...
end

class Numbers extends Stack<number>
end

local source: Source<number> = new Numbers({ 1, 2 })    -- fine
local strings: Source<string> = new Numbers({ 1, 2 })   -- error
```

An instantiation fits another one of the same class when each of its type arguments fits the other's, so a `Box<number>` fits a `Box<number?>`, and a `Numbers` fits a `Stack<number>` and a `Source<number>`.

### Wildcards

Where the type argument does not matter, or only a limit of it, write a wildcard:

| Written | Takes | Reading gives | Writing takes |
|---|---|---|---|
| `Box<?>` | every `Box` | the bound of the type parameter, or `any` | the same |
| `Box<? extends Animal>` | a `Box` of `Animal` or a class below it | `Animal` | `Animal` |
| `Box<? super Dog>` | a `Box` of `Dog` or a class above it | `any` | `Dog` |

```nebra
class Animal
    name: string = "animal"
end
class Dog extends Animal end

local function nameOf(box: Box<? extends Animal>): string
    return box.value.name
end

local function fill(box: Box<? super Dog>): nil
    box.value = new Dog()
end

nameOf(new Box(new Dog()))
fill(new Box(new Animal()))
fill(new Box("text"))           -- error: expected 'Box<? super Dog>', but got 'Box<string>'
```

A wildcard is only possible as a type argument of a type that is used. In `extends` and `implements` the type has to be named (E4024).

Generated declaration files keep type parameters, their bounds and the type arguments of `extends` and `implements`, so a package's generic classes and functions are just as specialized for the code that uses it.

## The `never` Type

`never` is the bottom type: the type of an expression that produces no value because control flow
does not come back. A function declared to return `never` always raises, exits the process, or
loops forever. The two standard library functions that behave this way are declared that way:

```nebra
declare function error(message: any, level: number?): never
-- and, inside the `os` library
function exit(code: any?, close: boolean?): never
```

You can declare your own:

```nebra
function panic(message: string): never
    error("panic: " .. message)
end
```

The compiler enforces the promise. A `never` function may not return a value and may not be able to
reach its own end:

```nebra
function bad(): never
    print("still here")     -- error: a function returning 'never' must not complete normally
end
```

### Unreachable code

Anything after a call that returns `never` can never run, so the compiler rejects it:

```nebra
error("stop")
print("unreachable")        -- error: code is unreachable
```

### Narrowing

Because a `never` branch cannot produce a value, it drops out of the type of the surrounding
expression. In `a or b`, reaching the result means `a` was truthy, so its `nil` is stripped:

```nebra
local ffi = require("ffi") or error("not luajit")
-- `require` succeeded - a failure would have gone to `error`, which never returns

local function name(id: number): string?
    -- ...
end

local n = name(1) or panic("no name")   -- n: string, not string?
```

The same holds for a guard clause whose body diverges - see
[Nilability & Optionals](./nilability.md#nil-narrowing-in-conditionals):

```nebra
local input: string? = read()
if input == nil then
    panic("no input")
end
print(#input)               -- input: string from here on
```

`never` also disappears from unions (`string | never` is `string`) and is assignable to every type,
while nothing is assignable to it.

## Type Check Expression (`is`)

Check a value's type at runtime:

```nebra
if x is number then
    print(x + 1)
end

if value is string then
    print(#value)
end
```

Compiles to `type(x) == "number"`.

Every type a Lua value tells at runtime can be tested, in `is` just as in a `case value: Type` of
[`match`](./pattern-matching.md):

| Type | Passes |
|---|---|
| `number`, `string`, `boolean`, `nil`, `function`, `table`, `thread`, `userdata` | values `type()` calls that |
| `"on"`, `1`, `true` | exactly this value |
| a class | its objects and those of its subclasses |
| an interface | objects of the classes implementing it |
| an enum | the values of its members |
| `A \| B`, `T?` | what one of the types takes; `nil` for `T?` |
| `T[]`, `{ [K]: V }`, a struct type | any table; what it holds is not looked at |

`value is any` asks whether there is a value at all, so it is false for `nil`. A check against a type parameter, `value is T`, does the same, as the type `T` stands for is not known at runtime.

A check against a generic class without type arguments, `value is Box`, matches every instantiation. A check against an instantiation, `value is Box<number>` or `value instanceof Box<number>`, also compares the type arguments. Lua values do not carry them, so when a build contains such a check, `new` records the type arguments of each generic object it creates in a weak side table, and the check reads them from there. Objects created by code that does not record them (such as plain Lua) only have their class checked. Type arguments that are type parameters, as in `value is Box<T>`, are not known at runtime, so such a check only tests the class and warns about it.

The same goes for objects a generic function creates: its type parameters do not exist at runtime, so `new` has
nothing to record there, and a check against an instantiation only tests the class of such an object:

```nebra
class Box<T>
    value: T
    constructor(value: T) self.value = value end
end

local function wrap<T>(value: T): Box<T>
    return new Box(value)
end

local direct: any = new Box(1)
local wrapped: any = wrap(1)
print(direct is Box<string>)     -- false
print(wrapped is Box<string>)    -- true, only the class is known
```

## Narrowing a Type

Where a condition tells more about a variable, a field such as `self.target` or an entry such as `names[i]`, its type is narrowed to what
is left. These conditions do so in `if`, `elseif`, `while`, `guard`, `match` and to the right of `and` and
`or`, also when `not`, `and` and `or` combine them:

| Condition | Narrows to |
|---|---|
| `x is Type`, `x instanceof Class` | the part of the type that passes |
| `type(x) == "string"` | the same as `x is string` |
| `x == nil`, `x ~= nil`, `if x then` | `nil`, or the type without it |
| `x == "on"` | the literal, out of a union of literals or an enum |
| `shape.kind == "circle"` | the types of the union whose field `kind` can have that value |
| `isUser(x)` | the type a [type predicate](#type-predicates-custom-guards) names |

```nebra
interface Circle
    kind: "circle"
    radius: number
end
interface Square
    kind: "square"
    size: number
end

local function area(shape: Circle | Square): number
    if shape.kind == "circle" then
        return 3 * shape.radius * shape.radius      -- shape: Circle
    end
    return shape.size * shape.size                  -- shape: Square
end

local function describe(value: any): string
    if type(value) == "string" then
        return value:upper()                        -- value: string
    end
    guard value is number else "something else"
    return "number " .. (value + 1)                 -- value: number
end
```

In `condition and x or y`, `y` runs when the condition was false, provided that `x` is never `nil` or `false`:

```nebra
local function size(value: string | string[] | number): number
    return value is number and value or #value      -- behind `or`, value: string | string[]
end
```

What is known lasts until the variable is assigned again, or the variable `i` of `names[i]`. A loop that assigns the variable keeps
what was known in front of it if every value it assigns fits to that:

```nebra
local function total(start: number | string): number
    if start is string then return 0 end
    for i = 1, 3 do
        start = start * 2                       -- start: number, in every round
    end
    return start
end
```

The checks go by the assignments of the function itself. A call in between that changes the variable or field somewhere else does
not end it, so test again after such a call. The generated code does not rely on a test from before the call.

After a branch that always leaves, by `return`, `break`, `error` and the like, the rest of the block knows that its condition was
false. A function that is called later does not know what a condition around it told about a variable that changes.

A getter and an `operator []` run again with every read. The checks take the next value to be of the type that was tested, the
generated code does not. Keep the value in a variable where it may differ. That an entry is missing does not narrow it to `nil`,
since what runs next is often what fills it.

## Type Predicates (custom guards)

A function whose return is written `param is Type` is a **type predicate**: it returns a
`boolean` at runtime, and where the call is a condition the compiler narrows the
argument bound to `param`. This is the way to recover a precise type from `any` or untyped Lua
data (JSON, external APIs) - something `is`/`instanceof` can't do for arbitrary shapes.

```nebra
function isString(value: any): value is string
    return type(value) == "string"
end

function process(input: string | number)
    if isString(input) then
        print(#input)          -- input narrowed to string here
    else
        print(input + 1)        -- input narrowed to number here
    end
end
```

The predicate is erased at compile time - the guard is just a boolean-returning function. Like
`as`, it is a trust-me assertion: the compiler believes the predicate, so a wrong check narrows
to the wrong type. The named parameter must exist, and the guard must return on all paths.

A function written as a value, in a local variable or a field, may have one too and keeps it when it is passed on:

```nebra
local isNumber = function(value: any): value is number
    return type(value) == "number"
end
```

A written function type such as `(value: any) -> boolean` cannot name a predicate, so calls through a variable or parameter
of that type do not narrow.

## Type Cast Expression (`as`)

Assert a type at compile-time (no runtime check):

```nebra
local x: any = 42
local n: number = x as number
```

## Grouping

Use parentheses to group complex types:

```nebra
local arr: (string | number)[] = {"hello", 42}
local onDone: (() -> number)? = nil     -- an optional function
local next: () -> number?               -- a function returning an optional number
```
