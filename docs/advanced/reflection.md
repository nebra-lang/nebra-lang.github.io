---
sidebar_position: 4
title: "Reflection"
description: "Runtime type metadata, the reflect library, reflect.Of and the [reflection] config modes."
---

# Reflection

Reflection lets a program inspect its own types **at runtime** - enumerate a
class's fields and methods, look a type up by name, construct an instance from
its descriptor, read the annotations attached to a declaration, and so on.

Unlike most compiled languages, Nebra reflection is deliberately **runtime**, not
compile-time. Nebra targets environments - game-mod sandboxes especially -
where you compile scripts but never control the Lua runtime they load into. There
is no host process to ask "what fields does this class have?". So instead of
keeping the metadata in the compiler, Nebra **emits** it: the compiler writes type
descriptors into a global registry (`_G.__nebra_reflect`) as part of the output Lua,
and the `reflect` library reads that registry back at runtime.

```nebra
class Weapon
    name: string
    damage: number
    constructor(name: string, damage: number)
        self.name = name
        self.damage = damage
    end
end

local info = reflect.get("main::Weapon")
print(info.name)                 -- "Weapon"
print(#info.fields)              -- 2
print(info.fields[0].name)       -- "name"
print(info.fields[0].type.name)  -- "string"
```

---

## Enabling reflection

Metadata emission is controlled by the `[reflection]` section of `nebra.toml`:

```toml
[reflection]
mode = "all"        # "all" (default) | "annotated" | "none"
```

| Mode | What gets a descriptor | Use for |
| --- | --- | --- |
| `all` | Every class, interface, enum, top-level function and variable. Types [in a block or function](#types-in-blocks-and-functions) only when the program uses `reflect` | The default. Everything is reflectable. |
| `annotated` | Only declarations carrying [`@reflectable`](#opting-in-with-reflectable) | Ship metadata for your plugin API only, nothing else. |
| `none` | Nothing | Leave all metadata out of the output. |

`all` is the default because reflection working everywhere is the least
surprising behaviour; `annotated` and `none` are opt-in size/overhead
optimizations, not the norm.

### Opting in with `@reflectable`

In `annotated` mode a declaration is only recorded if it is marked:

```nebra
@reflectable
class Plugin
    -- recorded
end

class Internal
    -- NOT recorded under mode = "annotated"
end
```

### Stripping reflection

Setting `mode = "none"` records nothing, so the output holds no registry entries and no
descriptors. `reflect.*` queries still compile, each with the warning `E7001`, and find nothing:

| Call | Result without an entry |
| --- | --- |
| `get`, `ref`, `Of` for a class, interface or enum | `nil` |
| `all`, `classes`, `interfaces`, `enums`, `functions`, `variables`, `implementorsOf` | an empty table |
| `typeOf`, `dynamic` | the `"primitive"` descriptor with the name `type` returns |
| `annotationsOf(nil)` | an empty table |
| `annotation(nil, name)` | `nil` |
| `hasAnnotation(nil, name)` | `false` |
| `create(nil, ...)`, `invoke(nil, ...)` | `nil`, and nothing is called |

The same goes for a declaration `annotated` leaves out. Only what your own code reads from a missing
entry fails, as `info.name` does when `info` is `nil`.

The small library behind `reflect` is written into every file that uses it, in all three modes, and
into no other. A program that never mentions `reflect` built with `none` contains nothing of
reflection. Use this for release builds that don't need introspection.

---

## Identifiers

Every registry entry is keyed by a stable id of the form:

```
<module>::<Name>
```

The module segment is the module path of the file the declaration is written in: its
path from the source directory, without the extension - the same path you import it by.
A `Weapon` class in `src/main.neb` is `main::Weapon`, a `MainHUD` in
`src/Client/Index.neb` is `Client/Index::MainHUD`, so the same name in two files of a
project never collides. A type from a dependency is named the way that dependency's own build names it:
by its path from the dependency's source directory, without the name of the package. A
`Player` in `src/model/player.neb` of the package `shop` is imported from
`shop/model/player` and reflected as `model/player::Player`. Two packages that declare the same name
in a module of the same path, such as a `Config` in the `init.neb` of both, share an id, and the
registry keeps the one that was loaded last. Ids are stable across files and builds: a cross-module
reference and the definition itself always produce the same id, so `reflect.get(id)`
resolves a type no matter which file asked for it.

The editor completes ids inside `reflect.get("...")`, `reflect.ref("...")` and
`reflect.implementorsOf("...")`, and the compiler warns about an id that names nothing. Ids in
the modules of a dependency are not checked, since its own build decides what it records.
Renaming a declaration in the editor changes the texts that are its id as well. It refuses where the
program puts such an id together, as in `reflect.get("main::" .. name)`. An id that comes from outside
the program, such as one saved in a file, is yours to change.

### Types in blocks and functions

A class, interface or enum that a function or another block declares is recorded each time the block runs. Its id
ends with the place of its name, so several of one name in a file stay apart: `main::Weapon@12:11` is the `Weapon` in line
12, column 11 of `src/main.neb`. Such an id changes when the file does, so get to the entry with `reflect.Of` or `reflect.typeOf`
instead of writing it down.

```nebra
local function weapon(damage: number)
    class Weapon
        damage: number = damage
    end
    print(reflect.Of(Weapon).ref == Weapon)     -- true
    return new Weapon()
end

local light: any, heavy: any = weapon(1), weapon(9)
print(#reflect.classes())                       -- 1
print(reflect.create(reflect.typeOf(light)).damage, reflect.create(reflect.typeOf(heavy)).damage)    -- 1   9
```

The id stands for the declaration, not for a single run of it: the registry keeps the class or enum that was made last. `reflect.typeOf`
of an instance and `reflect.Of` of the name still give an entry whose `ref` is their own class.

In mode `all`, these types are left out of a program in which nothing uses `reflect`, a library for example. Mark one
with `@reflectable` to have it recorded in any case.

---

## The `reflect` library

`reflect` is a global; no import is required. Its full typed surface lives in
`stdlib/reflect.d.neb`.

### `reflect.Of(value)` - reflect by static type

`reflect.Of` is a **compiler intrinsic**. It resolves using the *static* type of
its argument, decided at compile time:

```nebra
reflect.Of(sword)     -- sword: Weapon  -> the Weapon ClassInfo
reflect.Of(Weapon)    -- a type name    -> the Weapon ClassInfo
reflect.Of(3.14)      -- a primitive    -> { kind = "primitive", name = "number" }
reflect.Of(anyValue)  -- static type any -> runtime lookup (see typeOf)
```

Because it keys off the static type, `reflect.Of(x)` on a named type is resolved
to a constant `reflect.get("id")` at compile time - there is no runtime search.

### `reflect.typeOf(value)` / `reflect.dynamic(value)` - reflect by runtime value

Where `Of` uses the compile-time type, `typeOf` inspects the *actual* value at
runtime via its metatable stamp:

```nebra
local w: any = makeSomething()
print(reflect.typeOf(w).name)   -- the real class name, or the primitive kind
```

For an instance of a reflected class, and for a class or enum itself, it returns that entry. The members of an
enum are plain numbers and strings at runtime, so for them, as for anything else, it
returns a `{ kind = "primitive", name = type(v) }` descriptor. `reflect.dynamic`
is an alias used as the fallback when `reflect.Of` is handed a statically-`any`
value.

### `reflect.get(id)` - look up by id

```nebra
local info = reflect.get("main::Weapon")
```

Returns the registry entry for the id, or `nil` if unknown (or reflection is off).

### Collections

Each returns a typed array of the matching descriptors:

```nebra
reflect.classes()     -- ClassInfo[]
reflect.interfaces()  -- InterfaceInfo[]
reflect.enums()       -- EnumInfo[]
reflect.functions()   -- FunctionInfo[]
reflect.variables()   -- VariableInfo[]
reflect.all()         -- every entry, mixed
```

### `reflect.ref` / `create` / `invoke` - the live handles

Every descriptor except an interface carries a live `ref` back to the real
runtime object. `reflect.create` and `reflect.invoke` are convenience wrappers
over it. Both return `nil` for a descriptor without a `ref`:

```nebra
local info = reflect.get("main::Weapon")
local dagger = reflect.create(info, "Dagger", 7)   -- info.ref.new("Dagger", 7)
print(dagger:attack("goblin"))                     -- 7

local fn = reflect.get("main::greet")
print(reflect.invoke(fn, "world"))                 -- fn.ref("world") -> "hello world"
```

A variable's `ref` is a **getter closure** - call it to read the variable's
current value:

```nebra
local v = reflect.get("main::player")
print(v.ref())   -- current value of `player`
```

### `reflect.implementorsOf(id)`

Every class whose `interfaces` list contains the given interface id:

```nebra
for _, c in ipairs(reflect.implementorsOf("main::Usable")) do
    print(c.name)   -- classes that `implements Usable`
end
```

### Annotations at runtime

Annotations run while compiling, but the registry keeps a readable form of each
(`{ name, args }`). `args` is what [`apply`](./annotations.md#what-apply-receives) received: a value
for every parameter by its name, whether it was written with the name or without, and the
defaults of those left out.

```nebra
@route("/plugins")
class Plugin
end

local info = reflect.get("main::Plugin")
if reflect.hasAnnotation(info, "route") then
    local a = reflect.annotation(info, "route")
    print(a.args.path)                     -- named arg
end
for _, a in ipairs(reflect.annotationsOf(info)) do
    print(a.name)
end
```

This works on classes, interfaces, enums, top-level functions and variables, and on the fields,
methods and enum members a descriptor lists. The arguments of annotations the compiler knows itself, such as
`@reflectable` and `@side`, are kept as they are written. An annotation that
leaves [one of its own name](./annotations.md#the-ir-helpers) behind with `ir.annotation` is listed
with the arguments given there, and one that removes its target is not listed anywhere.

---

## Descriptor shapes

Descriptors are plain Lua tables with a `kind` tag. The precise shapes are
declared as interfaces in `stdlib/reflect.d.neb`, so the collection queries are
fully typed:

- **`TypeDesc`** - a structural type description. `kind` selects the payload:
  `"primitive"` (`name`), `"named"` (`id`, resolve with `reflect.get`), `"array"`
  (`element`), `"map"` (`key`, `value`), `"union"` (`types`), `"variadic"`
  (`element`), `"tuple"` (`elements`), `"function"` (`params`, `returns`), `"struct"`
  (`fields`, for a table type like `{ x: number }`) and `"literal"` (`literal`, the value a type
  like `"left"` stands for). At most 200 types that are made of others are spelled out in one
  description; the rest of a larger type is a `"primitive"` with the name `type` returns for it.
- **`ClassInfo`** - `name`, `fields`, `methods`, optional `isAbstract`, `base`
  (id), `interfaces` (ids), `annotations`, and `ref` (the class table). `fields` are those of an
  instance; static fields are read through `ref`. Private members are not listed.
- **`InterfaceInfo`** - like a class but **erased at runtime**, so no `ref`;
  `bases` holds the base-interface ids.
- **`EnumInfo`** - `members` (`{ name, value, annotations }`), `annotations`, plus `ref` (the enum table).
- **`FunctionInfo`** / **`VariableInfo`** - `params`/`returns` and `type`
  respectively; `ref` is the function itself, or a getter closure for a variable. Overloads share
  one entry, which describes the first of them; its `ref` picks the one that fits the arguments.
  What a function takes with `...` is its last parameter, named `...` and of the kind `"variadic"`.
- **`FieldInfo`** / **`MethodInfo`** / **`ParamInfo`** - members of the above,
  each with a `type: TypeDesc`; methods carry `isStatic` / `isAbstract` /
  `isOverride` / `isAsync` flags where relevant.

> Reflection arrays follow Nebra's [configurable index base](../language/tables.md). With the
> default 0-based indexing, `info.fields[0]` is the first field.

---

## A worked example

```nebra
enum Rarity
    Common
    Rare
    Legendary
end

interface Usable
    method use(): nil
end

class Weapon implements Usable
    name: string
    damage: number
    constructor(name: string, damage: number)
        self.name = name
        self.damage = damage
    end
    function attack(target: string): number
        return self.damage
    end
    function use(): nil end
end

local player: string = "hero"

function greet(who: string): string
    return "hello " .. who
end

local sword = new Weapon("Excalibur", 42)

print(reflect.Of(sword).name)                      -- Weapon
print(reflect.Of(Weapon).kind)                     -- class
print(reflect.Of(3.14).name)                       -- number
print(reflect.typeOf(sword).name)                  -- Weapon

local info = reflect.get("main::Weapon")
print(#info.fields)                                -- 2

local dagger = reflect.create(info, "Dagger", 7)
print(dagger:attack("goblin"))                     -- 7

print(reflect.invoke(reflect.get("main::greet"), "world"))  -- hello world
print(reflect.get("main::player").ref())           -- hero

local rarity = reflect.get("main::Rarity")
print(#rarity.members, rarity.members[0].name)     -- 3   Common

print(reflect.implementorsOf("main::Usable")[0].name)       -- Weapon
```

Iterating the whole program is just as direct:

```nebra
for _, c in ipairs(reflect.classes()) do
    print(c.name)
    for _, f in ipairs(c.fields) do
        print("  " .. f.name .. ": " .. f.type.kind)
    end
    for _, m in ipairs(c.methods) do
        print("  " .. m.name .. "() -> " .. m.returns.kind)
    end
end
```

---

## Notes and limitations

- **`reflect.Of` is static, `typeOf` is dynamic.** `Of` is resolved at compile
  time from the declared type; use `typeOf` when you only have the value (e.g. an
  `any`) and need its real runtime type.
- **Interfaces are erased.** They have a descriptor (so you can read their shape
  and find implementors) but no `ref` - there is no runtime interface object.
- **Only top-level functions and variables** are recorded, `local` ones included, but not those
  nested inside function bodies. Classes, interfaces and enums are recorded [there as well](#types-in-blocks-and-functions).
- **`mode = "none"` is safe to leave queries against.** Reflection calls still
  compile, and [return empty results](#stripping-reflection) when nothing is recorded.
