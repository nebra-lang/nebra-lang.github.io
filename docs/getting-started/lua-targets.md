---
sidebar_position: 5
title: "Lua Targets"
description: "Which Lua dialect the compiler emits, what each version supports natively, and what Nebra polyfills for you."
---

# Lua Targets

One Nebra codebase can compile for five different Lua runtimes. You pick the target once in
`nebra.toml` and the compiler adapts its output, emitting native syntax where the runtime has it and a
polyfill where it does not. The few features it cannot rebuild are an error on that target. The functions of the
[standard library](#the-standard-library) are not among them.

```toml title="nebra.toml"
target = "5.4"   # 5.1, 5.2, 5.3, 5.4, jit
```

If you leave `target` out, the compiler defaults to `5.4`.

## Feature matrix

This is what each runtime provides on its own. Anything marked "polyfilled" still works in your Nebra
source, it just compiles to different Lua. Anything marked "error" is reported when the target does not
have it.

| Feature | Lua 5.1 | Lua 5.2 | Lua 5.3 | Lua 5.4 | LuaJIT |
|---------|---------|---------|---------|---------|--------|
| `goto` and labels | error | native | native | native | native |
| Floor division `//` | polyfilled | polyfilled | native | native | polyfilled |
| Bitwise operators | error | error | native | native | `bit` library |
| Integer subtype | no | no | yes | yes | no |
| `<const>` locals | polyfilled | polyfilled | polyfilled | native | polyfilled |
| `<close>` locals | polyfilled | polyfilled | polyfilled | native | polyfilled |
| `table.unpack` | `unpack` | native | native | native | `unpack` |
| Numbers such as `1LL`, `0x10ULL` and `2i` | error | error | error | error | native |

Operators and metamethods a class declares work on every target, even where Lua itself has no such operator, as long
as the compiler knows the class of the operands. [Operators per Target](../language/classes.md#operators-per-target)
lists what is left to the Lua version when a value is typed `any`.

`continue` does not exist in any Lua version. Nebra always lowers it, using `goto` on runtimes that
have it and a restructured loop on Lua 5.1.

## Library functions

Nebra knows the standard library of all targets together and does not rebuild it. A function the target does not
have, such as `math.pow` in Lua 5.4 or `string.pack` in Lua 5.1, is no error of the compiler and `nil` when the
program runs. `table.unpack` and `unpack` are the exception: either one works on every target.

A program can still put a function of its own in the place of one of the library, as compatibility code for several
versions of Lua does:

```nebra
if not table.unpack then table.unpack = unpack end
```

A file that assigns `unpack` or `table.unpack` reads that name as Lua does, so the condition above holds on Lua 5.1, and the
other files of the program use what it assigned. With another [`index_base`](../advanced/configuration.md) than 1,
`ipairs` is a function of each file, so assigning it only changes the file that does.

## Limits of Lua

Lua allows 200 local variables in a function, and Lua 5.1 and LuaJIT let a function use 60 variables of the code
around it. A file that declares or imports more names than that keeps them in a table, so a module can be as large
as it has to be. The functions behind overloads and extension members count as well and move with them.

Within a function of your own the limits stay. More than 200 local variables at once are an error (`E4059`), and so are
more variables of the code around it than the target allows (`E4068`): 60 on Lua 5.1 and LuaJIT, 255 on the others.
The few helpers and temporary variables Nebra adds count as well. A call whose arguments do not fit into a function
together with its local variables is an error, too (`E4090`): Lua holds 249 such values at once, and 254 since 5.3.

Lua also reads only about 200 blocks, brackets and operators inside of each other, and code beyond that is an error
(`E40B0`). A `try` with a `return` in it takes four of these levels, a closure two, and each operand of `..` one. Long chains
such as `list:map(f):filter(g)` or `a // b // c` may have any length, whatever they become on the target.

## What polyfilling looks like

Polyfilled features need no different code per target. The compiler rewrites them at codegen time.

Floor division on a runtime without `//`:

```nebra title="source"
local half = total // 2
```

```lua title="target 5.1"
local half = math.floor(total / 2)
```

Bitwise operations on LuaJIT, which has the `bit` library rather than operators:

```nebra title="source"
local masked = flags & 0xFF
```

```lua title="target jit"
local masked = bit.band(flags, 0xFF)
```

`continue` on Lua 5.1, which has neither `continue` nor `goto`:

```nebra title="source"
for _, v in ipairs(items) do
    if v == nil then continue end
    process(v)
end
```

```lua title="target 5.1"
for _, v in ipairs(items) do
  repeat
    if v == nil then break end
    process(v)
  until true
end
```

## The standard library

Nebra does not add functions to the standard library, and it does not check them against the target: the same declarations are used for all of them. Calling a function your runtime does not have compiles, and fails when the program runs. This lets you pick one at runtime:

```nebra
local load = loadstring or load
```

The documentation your editor shows for a function names the versions that have it. These are the ones that differ:

| Functions | Lua 5.1 | Lua 5.2 | Lua 5.3 | Lua 5.4 | LuaJIT |
|-----------|---------|---------|---------|---------|--------|
| `unpack`, `loadstring`, `table.maxn`, `package.loaders`, `package.seeall` | yes | compat | no | no | yes |
| `getfenv`, `setfenv`, `table.getn`, `table.foreach`, `table.foreachi`, `newproxy`, `gcinfo` | yes | no | no | no | yes |
| `math.mod`, `string.gfind` | yes | no | no | no | no |
| `math.log10` | yes | compat | compat | compat | yes |
| `math.pow`, `math.atan2`, `math.cosh`, `math.sinh`, `math.tanh`, `math.frexp`, `math.ldexp` | yes | yes | compat | compat | yes |
| `table.unpack`, `table.pack`, `rawlen`, `_ENV`, `package.searchers`, `debug.getuservalue`, `debug.setuservalue` | no | yes | yes | yes | no |
| `package.searchpath`, `debug.upvalueid`, `debug.upvaluejoin` | no | yes | yes | yes | yes |
| `table.move`, `coroutine.isyieldable` | no | no | yes | yes | yes |
| `utf8`, `string.pack`, `string.unpack`, `string.packsize`, `math.type`, `math.tointeger`, `math.ult`, `math.maxinteger`, `math.mininteger` | no | no | yes | yes | no |
| `warn`, `coroutine.close`, `debug.setcstacklimit` | no | no | no | yes | no |
| `bit32` | no | yes | compat | no | no |
| `bit`, `jit`, `ffi` (after `ffi = require("ffi")`) | no | no | no | no | yes |

"compat" means that the function is there when Lua was built with its compatibility options, as its makefile does. The Lua 5.4 inside of `nebra run`, `nebra test` and `nebra compile` is built without them, but adds [what the target of the project has](#running-code-for-an-older-target). Everything else of Lua 5.4 is there on every system, `io.popen` included.

To have the compiler report functions your runtime lacks, name them in [`[stdlib] disabled`](../advanced/configuration.md#stdlib---embedded-lua-declarations).

### The environment

Since Lua 5.2, globals are fields of the table in the variable `_ENV`, and a variable or parameter of this name gives the
code beneath it other ones. Nebra keeps such a variable as it is written, with [`[mangle]`](../advanced/configuration.md#mangle---symbol-name-mangling)
as well, and the code it adds itself does not depend on what the table holds:

```nebra
local out = print
do
    local _ENV = { limit = 5 }
    out(_ENV.limit, os)              -- 5   nil
end
```

The compiler does not know the fields of `_ENV` as names: write `_ENV.limit`, as `limit` alone is not declared
(`E1002`). In Lua 5.1 and LuaJIT, `_ENV` is a name like any other and `os` stays what it was; there, `setfenv` changes the
globals of a function.

## Choosing a target

**`5.4`** is the right default for new standalone projects. It has the most native syntax, so the
output is the closest to what you wrote.

**`jit`** is what you want for performance-sensitive work or anything embedding LuaJIT. Note that
LuaJIT tracks Lua 5.1 semantics with extensions, so it has `goto` and bitwise operations but no
floor division operator and no integer subtype.

**`5.1`** is the safest choice for maximum compatibility. Many embedded hosts, game engines and
older frameworks are still on 5.1 or on a 5.1-compatible fork. Nearly everything in Nebra works here, it just
produces slightly more verbose output for the newer operators. What does not, such as `goto` or `await` inside of `try`, is an
error that says so.

**`5.2`** and **`5.3`** are for hosts that pin those specific versions.

If you are compiling a library that other people will consume on unknown runtimes, target `5.1`. The
output runs everywhere, including on 5.4, as long as your code only calls [library functions](#the-standard-library) every
version has. For unpacking a list, write `table.unpack`: on `5.1`, this becomes whichever of the two names the runtime knows,
while `unpack` stays as you wrote it.

## Running code for an older target

`nebra run`, `nebra test` and the binaries of `nebra compile` always execute Lua 5.4. So that a program for another target
runs there as well, they add the functions its version has and Lua 5.4 lacks:

| Target | Functions |
|--------|-----------|
| `5.1`, `jit` | `unpack`, `loadstring`, `gcinfo`, `table.getn`, `table.maxn`, `table.foreach`, `table.foreachi`, `package.loaders`, `math.pow`, `math.atan2`, `math.cosh`, `math.sinh`, `math.tanh`, `math.frexp`, `math.ldexp`, `math.log10` |
| `5.1` | `math.mod`, `string.gfind` |
| `jit` | the library `bit`, which the bitwise operators use, for numbers |
| `5.2` | `bit32`, `math.pow`, `math.atan2`, `math.cosh`, `math.sinh`, `math.tanh`, `math.frexp`, `math.ldexp` |

Everything else is still Lua 5.4. `getfenv`, `setfenv`, `module`, `package.seeall`, `newproxy`, `jit` and `ffi` are `nil`, because
Lua 5.4 has nothing that does the same. Functions the target lacks, such as `table.pack` on `5.1`, are there as well,
`_VERSION` is `Lua 5.4`, and the result of a division or of `math.pow` prints as `8.0` instead of `8`. To be sure about a target,
[run the output with its interpreter](#verifying-the-output).

## Integer semantics

Lua 5.3 and 5.4 distinguish integers from floats. Lua 5.1, 5.2 and LuaJIT do not: every number is a
double.

Nebra does not model this distinction in its type system. `number` is a single type covering both, and
the runtime decides. This is deliberate, because it keeps the same source compiling for every
target. If your program depends on integer overflow behaviour or on `math.type`, it is only portable
across the runtimes that agree on it.

## Verifying the output

The compiler will not stop you from reading what it produced, and you should:

```bash
nebra build
cat out/main.lua
```

To check a target actually runs on the real interpreter rather than the embedded one, compile and
then invoke that interpreter directly:

```bash
nebra build
lua5.1 out/main.lua
luajit out/main.lua
```

## Related

- [Project configuration](./project-configuration.md) covers the rest of `nebra.toml`.
- The [full configuration reference](../advanced/configuration.md) documents every key, including
  the `[code]` section that changes indexing and operator behaviour.
- [Native binaries](../toolchain/native-binaries.md) bundles a project plus a runtime into a single
  executable, which sidesteps the target question entirely for end users.
