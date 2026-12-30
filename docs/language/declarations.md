---
sidebar_position: 15
title: "Declaration Files (.d.neb)"
description: "Writing .d.neb files to type existing Lua code and third-party libraries."
---

# Declaration Files (.d.neb)

Declaration files provide type information for existing Lua code without any runtime output. They use the `.d.neb` extension.

A declaration file holds declarations only. Statements, function bodies and values that would have to run are errors there, and so is a syntax error, also in the declaration files of installed packages.

## Declaring Functions

```nebra
declare function print(msg: string): void
declare function type(v: any): string
declare function tostring(v: any): string
declare function tonumber(s: string): number?
```

Several declarations of one name are the [overloads](functions.md#overloading) of the function:

```nebra
declare function toText(value: number): string
declare function toText(value: boolean, yes: string, no: string): string
```

## Declaring Variables

```nebra
declare pi: number
declare version: string
declare config: { [string]: any }
```

## Declaring Modules

Group declarations for a Lua module:

```nebra
declare module "math"
    function abs(x: number): number
    function floor(x: number): number
    function ceil(x: number): number
    function sqrt(x: number): number
    function sin(x: number): number
    function cos(x: number): number
    pi: number
    huge: number
    maxinteger: number
end
```

The name in quotes is the one `import` uses. It is not a variable: `import { sqrt } from "math"` gives access to the members, and a name the module does not declare is an error to import. Several blocks with the same name, also in different files, make up one module.

A module has a scope of its own. Its members see each other, and types of the same name in two modules are different types. Types of another module are imported inside the block, and `export { ... } from` passes them on:

```nebra
declare module "game/types"
    class Item
        name: string
    end
end

declare module "game/entities"
    import type { Item } from "game/types"

    class Entity
        id: number
        item: Item?
        state: State
    end

    local class State
        since: number
    end
end

declare module "game"
    export { Entity } from "game/entities"
    version: string
end
```

A `class`, `interface` or `enum` marked `local`, such as `State` above, belongs to the module alone. Other declarations of the module may use it, and values have its fields, but it cannot be imported.

A member may have the name of a keyword, as in `match: (text: string) -> boolean`.

## Declaring a File Next to Its Lua

A declaration file describes the Lua file of the same name beside it: `connection.d.neb` belongs to `connection.lua`. What can be imported from it is marked with `export declare`; everything else is only visible inside the file:

```nebra title="src/connection.d.neb"
export declare class Connection
    host: string
    function close(): nil
end

export declare function connect(host: string): Connection
export declare timeout: number
```

```nebra title="src/main.neb"
import { connect, timeout } from "connection"

connect("localhost"):close()
```

The build does not copy the Lua file. List it in [`[assets]`](../advanced/configuration.md#assets-table-optional), so that it is in the output directory where `require("connection")` looks for it:

```toml title="nebra.toml"
[assets]
"src/connection.lua" = "connection.lua"
```

## Declaring Enums

```nebra
declare enum Weekday
    Monday = 1
    Tuesday
    Unknown = "unknown"
end
```

The values are written as in any other [enum](enums.md). When they are not known, or the host decides them, declare only the types of the members:

```nebra
declare enum ErrorCode
    Success: number
    NotFound: number
    Timeout: number
end
```

## Declaring Classes

```nebra
declare class Vector2
    x: number
    y: number

    constructor(x: number, y: number)
    function magnitude(): number
    function normalize(): Vector2
    static function zero(): Vector2
    static function one(): Vector2
end

declare abstract class Shape
    abstract function area(): number
    protected function validate(): boolean
end
```

Declared classes support all modifiers: `abstract`, `static`, `protected`, `override`.

## Declaring Interfaces

```nebra
declare interface Iterator
    function next(): any?
    function reset(): void
end
```

### Adding to a Declared Interface

A `declare interface` whose name is already declared as an interface adds its members to it, so a declaration file can extend what another one declares, such as the standard library's `MathLib` behind `math`:

```nebra
declare interface MathLib
    function Clamp(value: number, min: number, max: number): number
end

local clamped = math.Clamp(5, 0, 1)
```

`function math.Clamp(...) ... end` alone gives the function to the program, but not to the type `MathLib`.

What is added to a generic interface names its type parameters in its own head, in the same order. Their names may differ, their
number may not (`E4021`). Members that do not need them can leave the head without any:

```nebra
declare interface Stream<T>
    method read(): T
end

declare interface Stream<Item>
    method peek(): Item
end
```

Interfaces written in source code are declared once; a second one of the same name is an error.

A variable of the standard library can be replaced: `declare utf8: PlatformText` in a declaration
file of the project or of a package takes the place of the built-in `utf8`.

Only declarations for every file are merged this way. A file that imports a type of the same name from a module or package gets
that type instead, and the other files keep the global one.

## Declaring Built-in Types

`declare type` declares a type the compiler builds itself. It gives the type a place to be found, completed, hovered and documented, while what it stands for is worked out by the compiler. The standard library declares the [utility types](types.md#utility-types) this way:

```nebra
--- Every field of the struct, class or interface `T`, each made optional.
declare type Partial<T>
```

Only the compiler's own types, `Partial`, `Required`, `Pick` and `Omit`, can be declared like this; any other name is an error (E406C). A type of your own is described with `declare interface`. A declaration of the same name in your code, such as `interface Pick`, takes the place of the built-in one.

## Module Declarations with Classes

```nebra
declare module "game/entities"
    class Entity
        id: number
        name: string
        constructor(name: string)
        function update(dt: number): void
    end

    interface Renderable
        method render(): void
    end

    enum EntityType
        Player = 1
        Enemy
        NPC
    end
end
```

[Extensions](classes.md#extensions) a module exports are declared with `extend`. They are available once the module is imported:

```nebra
declare module "game/text"
    extend string
        function shout(times: number = 1): string
        get size(): number
    end
end
```

A use such as `name:shout(2)` calls a function of the module with `name` as its first argument. A module written in Nebra exports it by itself. Lua written by hand has to export it as `__ext_`, the type and the name of the member, with `get_` before the name of a getter:

```lua title="game/text.lua"
return {
    __ext_PrimitiveString_shout = function(text, times) return text:upper():rep(times or 1) end,
    __ext_PrimitiveString_get_size = function(text) return #text end,
}
```

The type is `PrimitiveString`, `PrimitiveNumber` or `PrimitiveBool` for `string`, `number` and `boolean`. For any other type and for operators, the Lua generated for a use shows the name.

### Methods Added to `string`

Existing Lua adds a method to all strings with `function string.shout(text, times)`. Lua finds it without an extension, so declare it as a [member of the library](#adding-to-a-declared-interface), with the string as its first parameter:

```nebra
declare module "game/text"
end

declare interface StringLib
    function shout(text: string, times: number = 1): string
end
```

After `import "game/text"`, both `("a"):shout(2)` and `string.shout("a", 2)` work. The declaration counts in the whole project, so import the module before the first use.

## Auto-Generation

With `generate_declarations`, which is on by default, `nebra build` describes everything the project exports in one declaration file in the output directory. It is named after the project: `out/shop.d.neb` for `name = "shop"`, `out/tools.d.neb` for `@org/tools` and `out/index.d.neb` without a name.

```toml
name = "shop"
generate_declarations = true
```

Every source file becomes a module, under the name other projects import it by once the package is installed: `src/init.neb` is `shop`, `src/model/player.neb` is `shop/model/player` and `src/model/init.neb` is `shop/model`. For `src/model/player.neb` with

```nebra
class Stats
    level: number = 1
end

export class Player
    name: string
    stats: Stats = new Stats()

    constructor(name: string)
        self.name = name
    end

    function levelUp(by: number = 1)
        self.stats.level = self.stats.level + by
        return self.stats.level
    end
end

export function createPlayer(name: string): Player
    return new Player(name)
end
```

and `src/init.neb` with `export { Player } from "model/player"`, Nebra generates:

```nebra title="out/shop.d.neb"
declare module "shop"
    export { Player } from "shop/model/player"
end

declare module "shop/model/player"
    @compiled("model/player")
    class Player
        name: string
        stats: Stats
        constructor(name: string)
        function levelUp(by: number = 1): number
    end
    function createPlayer(name: string): Player
    @compiled("model/player")
    local class Stats
        level: number
    end
end
```

- Types that are not written in the source, such as the result of `levelUp`, are filled in with what the compiler inferred.
- Types an export uses without exporting them are written along as `local`, also those another package keeps to itself. They stay the types of that package, so its functions take such a value.
- A module that ends in a [`return` of its own](./modules.md#module-return) is marked with `@compiled(returns = "...")`, which names the member that describes the value. A default import has the type of that member, and it cannot be imported by name.
- What an export needs from the declaration files of the project, such as the type of a host object, is written along too. A project that has these declaration files itself, or gets them from the package or another one, uses them instead: what a file written by hand declares counts, and of two generated files the first.
- A value that holds a [class itself](./classes.md#instantiation), such as `export local kinds = { player = Player }`, is written as `table`, as no type can be written for it. Its static members can be read through it, `new` takes the name of the class.
- Private members of a class are listed by name only, so a subclass elsewhere cannot use their names by accident.
- A variable exported with `<const>` or `<close>` is marked with `@compiled("...", "constant")`, so nothing can be assigned to it.
- Documentation comments, annotations such as `@side`, enum values, default parameters and default methods are kept.

A project that installs the package gets the same types and the same errors from this file as from the sources, except that a value holding a class itself is a `table` and that a [default import](./modules.md#namespace-import) of a declared module does not report names the module lacks. When a package ships both, its sources are used.

`@compiled` is written by the generator only. It marks a type whose Lua code Nebra compiled or an exported constant, and names the module it is [reflected](../advanced/reflection.md) under, the export that holds a default method, or the Lua function of an overload where that is not the usual one. On a class it also names the functions for [overloads added to an inherited method](./classes.md#overloads-of-inherited-methods). Leave it out of declarations written by hand.

## Loading Global Declarations

Point to declaration files in config:

```toml
globals = ["lib/std.d.neb", "lib/"]
```

- Individual `.d.neb` files are loaded directly
- Directories are scanned recursively for `.d.neb` files
- All declared symbols become available globally across the project
