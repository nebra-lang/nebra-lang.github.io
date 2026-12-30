---
sidebar_position: 4
title: "Control Flow"
description: "if, while, repeat, numeric and generic for, do blocks, break N, continue, guard, defer, try, goto and labels."
---

# Control Flow

## If / Elseif / Else

```nebra
if x > 0 then
    print("positive")
elseif x < 0 then
    print("negative")
else
    print("zero")
end
```

## While Loop

```nebra
while condition do
    -- body
end
```

## Repeat-Until Loop

```nebra
repeat
    -- body
until condition
```

## Numeric For

```nebra
for i = 1, 10 do
    print(i)
end

for i = 0, 100, 5 do  -- with step
    print(i)
end
```

### Ranges

`a..b` between two numbers is the range from `a` up to and including `b`. A `for ... in` over
a range compiles to the numeric `for` above, so it costs nothing:

```nebra
for i in 1..10 do
    print(i)
end
```

Used anywhere else, a range is a `number[]` holding each of its numbers:

```nebra
local steps = 1..5          -- { 1, 2, 3, 4, 5 }
```

`..` only builds a range when both operands are typed `number`. As soon as one of them is a
string, it concatenates as usual, so `1 .. "x"` is `"1x"` and `1 .. 2 .. "x"` is `"12x"`. Next to a value
without a type, `..` concatenates too, except in `for i in 1..count do`, where only a range makes sense.

## Generic For

```nebra
for k, v in pairs(tbl) do
    print(k, v)
end

for i, v in ipairs(arr) do
    print(i, v)
end
```

The loop variables take their types from what is iterated: `v` is a `string` in a loop over
`ipairs(names)` for a `names: string[]`. The members of an [enum](./enums.md#iteration) are listed by `pairs(Color)`.

`in` needs something that can be iterated. A list or a table without `ipairs` or `pairs` around it is an error (E2031):

```nebra
for name in names do end                -- error: cannot loop over a value of type 'string[]'
for index, name in ipairs(names) do end
```

A value whose class has an `iterator()` method is iterated through it: `for i, item in collection do` runs over what `collection:iterator()` returns. When `iterator()` declares the function it returns, the loop variables get that function's result types:

```nebra
class Collection<T>
    items: T[] = {}

    function iterator(): () -> (number?, T)
        local index = 0
        return function(): (number?, T)
            index = index + 1
            if index > #self.items then
                return nil, nil!
            end
            return index, self.items[index]
        end
    end
end

for i, item in collection do  -- item is a T
    print(i, item)
end
```

The same goes for a nullable type, for a union whose types all have the method, for a type parameter with such a bound, and for a table with an `iterator` function. When the value's type is not known, such as `any`, or only some types of a union have the method, the loop asks at runtime: a table with an `iterator` method is iterated through it, anything else, such as an iterator function, is used as it is. Calls such as `pairs(t)` are always used as they are.

## Do Block

Creates a new scope:

```nebra
do
    local temp = compute()
    -- temp is only visible here
end
```

## Break

`break` ends the innermost loop:

```nebra
while true do
    if done then break end
end
```

`break N` ends the innermost `N` loops at once:

```nebra
for row = 1, 10 do
    for column = 1, 10 do
        if grid[row][column] == target then
            print(row, column)
            break 2             -- leaves both loops
        end
    end
end
```

`break N` with `N` above 1 compiles to a `goto`, so it is an error on the Lua 5.1 target, which has
none.

## Continue

`continue` skips the rest of the body and goes on with the next pass of the innermost loop. It works in
every kind of loop and on every target:

```nebra
for _, player in ipairs(players) do
    if not player.alive then continue end
    player:update()
end
```

In a `repeat` loop it goes to the condition, which decides whether there is another pass.

`break` and `continue` belong to a loop in the same function. Using one in a callback or a `defer`
block to leave a loop around it is an error.

## Guard

`guard` states what has to hold for the rest of the function. When its condition is `false` or `nil`,
the function returns:

```nebra
local function greet(name: string?): nil
    guard name ~= nil           -- returns when there is no name
    print("Hello " .. name!)
end
```

In a function with a result, `else` gives the value to return:

```nebra
local function half(x: number): number
    guard x % 2 == 0 else -1    -- same as: if not (x % 2 == 0) then return -1 end
    return x / 2
end
```

The value is checked against the return type like that of a `return`, and is only evaluated when the
condition fails. A `finally` block cannot be left by a `guard`.

When a `guard` is the last statement of an `if` branch, an `else` on a later line belongs to the `if`. One on
the line the condition ends on belongs to the `guard`:

```nebra
if isAdmin then
    guard isActive
else                            -- the else of the if
    print("not an admin")
end
```

## Defer

`defer` schedules a call for when the enclosing function exits, however it exits: at its end, through any `return`, or because it raises an error. It works like Go's `defer`:

```nebra
local function save(path: string): nil
    local file = open(path)
    defer file:close()          -- runs when save exits, even if write raises

    file:write(serialize())
end
```

- The function and its arguments are evaluated where the `defer` stands; the call runs later. `defer print(x)` prints `x` as it was then.
- `defer super:close()` defers the method of the base class, and `defer callback?()` a call that only happens when `callback` holds a function at the `defer`.
- Several defers run in reverse order, the last one first.
- A `defer` in a loop schedules one call per pass.
- A function's return values are computed first, then its defers run.
- When the function raises an error, its defers run and the error is raised again unchanged.

A block defers several statements. It is a closure, so it sees its variables as they are when it runs:

```nebra
local function measure(): nil
    local started = os.clock()
    defer do
        print("took", os.clock() - started)
    end
    work()
end
```

`defer` can be used in functions and methods, not at the top level of a module or in a constructor. On the Lua 5.1 target it cannot be used in an `async` function.

## Try, Catch & Finally

`try` runs a block and catches the error it raises. `catch (err)` runs when it does, with the
value the error was raised with, and `finally` runs afterwards either way:

```nebra
local function load(path: string): string
    try
        return readFile(path)
    catch (err)
        print("could not read " .. path .. ": " .. tostring(err))
        return ""
    finally
        closeHandles()
    end
end
```

- The name in `catch (err)` is optional; `catch` alone ignores the error value.
- Without `catch`, an error is raised again once `finally` has run.
- Without both `catch` and `finally`, `try ... end` simply ignores an error.
- An error raised inside `catch` is raised again after `finally`.

A `return` in the `try` or `catch` block returns from the enclosing function, after `finally` has
run. A function that returns from both the `try` and the `catch` block needs no return after them.

Each block compiles to a function run under `pcall`, so a few things cannot cross its edge: `break`,
`continue` and `goto` cannot leave a block, a loop inside it may use them freely, a `finally` block
cannot `return`, and `defer` cannot be used inside the blocks. `await` works inside `try` on Lua 5.2
and newer and on LuaJIT; Lua 5.1 cannot yield across `pcall`, so there it is an error.

## Returning on Every Way

A function whose return type does not allow `nil` has to return a value on every way through it. The
compiler follows branches, loops, `try`, `goto` and calls to functions returning
[`never`](types.md#the-never-type), in functions, methods, getters and anonymous functions alike:

```nebra
local function sign(x: number): string      -- error: does not return on all paths
    if x > 0 then
        return "positive"
    elseif x < 0 then
        return "negative"
    end
end
```

A `return` without a value, and a `guard` without `else`, need such a value just as the end of the function does:

```nebra
local function half(x: number): number
    if x < 0 then return end                -- error: write the value, or declare `number?`
    return x / 2
end
```

Of several values, those at the end that may be `nil` can be left out:

```nebra
local function find(name: string): (number?, string?)
    if name == "" then return nil, "no name" end
    return #name                            -- the second value is nil
end
```

An endless loop such as `while true do` without a `break` needs no `return` behind it. Neither does a
`match`, or a chain of `if` and `elseif` testing one value, that handles
[every case](pattern-matching.md#exhaustive-matching) of its type:

```nebra
local function label(on: boolean): string
    match on
    case true then return "on"
    case false then return "off"
    end
end
```

Statements no way leads to, such as those behind a `return` or an endless loop, are reported with a
warning. Behind a call to a function returning `never` they are an error.

## Labels & Goto

```nebra
::retry::
local ok = tryOperation()
if not ok then
    goto retry
end
```

A `goto` reaches the labels of its own block and of the blocks around it in the same function. It
cannot jump into the scope of a local, so a local declared between the two is an error unless
nothing follows the label in its block.

Available on Lua 5.2+ and LuaJIT targets. Lua 5.1 has no `goto`, so using it there is an error. A `goto` out of the
scope of a [`<close>` variable](./variables.md) needs Lua 5.4 (`E4054`).
