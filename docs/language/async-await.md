---
sidebar_position: 13
title: "Async / Await"
description: "Coroutine-based async functions, awaiting callback APIs, errors, and the Lua they compile to."
---

# Async / Await

An `async` function can stop at an `await`, let the rest of the program go on, and continue when the awaited function has its result. It compiles to a Lua coroutine. Nebra has no scheduler of its own: what continues a waiting function is the callback of whatever it waits for, such as a timer or a network reply of the host.

```nebra
async function fetchData(url: string): string
    local response = await httpGet(url)
    return response
end
```

Functions, local functions, methods, static methods, extension methods and anonymous functions can be `async`:

```nebra
class ApiClient
    async function get(url: string): string
        return await httpRequest("GET", url)
    end
end

local handler = async function(x: number): number
    local result = await compute(x)
    return result * 2
end
```

## Await

`await` stands before a call, inside of an `async` function. The function called is one of two kinds:

| Function called | What `await` gives |
|---|---|
| an `async` function | everything it returns |
| a function taking a callback as its last parameter | everything the callback is called with |

```nebra
local function request(url: string, callback: (number, string) -> nil): nil
    callback(200, "body of " .. url)
end

async function size(url: string): number
    local status, body = await request(url)
    return status == 200 and #body or 0
end
```

The callback is left out of the call, since `await` passes it. The arguments before it are checked as in any other call, and optional ones can be left out too: Nebra puts the callback into its own parameter. When the last argument is a call that gives more results than there are parameters, the further ones are dropped, as in a call without `await`.

A value of a union type can be awaited when each of its types can, and gives the result of any of them. The callback
needs one place, so the functions have to take the same number of parameters before it (E2050).

`await` is an expression like a call, so it can stand in conditions, arguments, tables and loops. Written last in a list it gives all of its values, elsewhere the first one:

```nebra
async function main(): nil
    print(await request("a"))                    -- 200  body of a
    if await size("a") > 0 then print("not empty") end
    for _, url in ipairs({ "a", "b" }) do
        print(await size(url))
    end
end
```

Awaits run one after the other. Only the first call of the callback counts: when a function goes on calling it, as an event does, the further calls are ignored.

## Calling Without Await

A call without `await` starts the function and goes on as soon as it waits for the first time. That is how an async function is started from a plain one:

```nebra
main()
```

Such a call gives no value, there is no promise object. Using it as one is an error (`E2043`):

```nebra
local text = fetchData("a")          -- error: 'fetchData' is async, so calling it gives no value
```

A function passed after the arguments is called with the results. This also works from plain Lua code:

```nebra
fetchData("a", function(response: string): nil
    print(response)
end)
```

It stands behind the last parameter, so an optional one that is left out has to be written as `nil`. The compiler checks
the function against the results of the call, whose types its parameters take when they have none. Anything else at this
place is an error, as are further arguments.

An async function taking `...` cannot be given such a function, because it is one more argument. Await it instead.

## Async Functions as Values

An async function can be passed wherever a callback without a result is expected, for example as an event handler. Where another async function is expected, it has to take the same number of parameters or `...`, because the caller passes the callback right behind its arguments. To await a function you get as a value, give it a type with a callback at the end:

```nebra
async function twice(task: (number, (number) -> nil) -> nil): number
    return (await task(1)) + (await task(2))
end

async function double(x: number): number
    return x * 2
end

async function main(): nil
    print(await twice(double))       -- 6
end
```

## Errors

An error in an awaited function is raised again at the `await`, also when it happens after the function had to wait. `try` catches it there:

```nebra
async function main(): nil
    try
        print(await fetchData("a"))
    catch (e)
        print("failed:", e)
    end
end
```

Without a `try` the error goes on to the function awaiting this one. When nobody awaits, it is raised in the code that made the function continue, which is the caller for a function that did not have to wait yet.

A callback has no way to report an error. A function that hands errors to its callback gives them as values, for example `local result, problem = await load(path)`.

On Lua 5.1 a coroutine cannot wait inside of a protected call. `await` in a `try` block (`E4043`), `await` while a `<close>` variable is open, and `defer` in an async function are errors on that target. LuaJIT and Lua 5.2 or newer have no such limit.

## How It Compiles

The body becomes a function that runs in a coroutine, and the function gets one more parameter for the callback:

```lua
local function fetchData(url, __done)
    __nebra_async(__done, function()
        local response = __nebra_await(httpGet, url)
        return response
    end)
end
```

Two small helpers are added to files using them:

- `__nebra_await(httpGet, url)` stops the coroutine and hands over the call to make.
- `__nebra_async` makes that call with a callback at its end, which continues the coroutine with the values it is given. When the body has returned, it calls `__done` with the results if `__done` is a function.

A callback that is called right away does not nest: a loop can await any number of functions that finish at once.
