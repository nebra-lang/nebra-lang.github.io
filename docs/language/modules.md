---
sidebar_position: 11
title: "Modules (Import / Export)"
description: "import and export, named, default, namespace and side-effect imports."
---

# Modules (Import / Export)

Nebra uses an ES-style module system that compiles to Lua's `require()`.

## Importing

### Named Import

```nebra
import { Vector2, Rect } from "engine/math"

local v = new Vector2(1, 2)
```

Compiles to:

```lua
local _mod0 = require("engine/math")
local Vector2 = _mod0.Vector2
local Rect = _mod0.Rect
```

A name the file does not use is left out, see
[`strip_unused`](../advanced/configuration.md#code---codegen-tweaks). The module is loaded all the same.

### Aliased Import

```nebra
import { Vector2 as Vec2, Rect as Box } from "engine/math"
```

### Default Import

```nebra
import Player from "entities/player"
```

`Player` is what the module returns: the value of its `return`, or the table of its exports when it
exports by name. It has the type of that value.

### Namespace Import

```nebra
import * as utils from "lib/utils"

utils.debug()
utils.format("hello")
```

`utils` holds the exports of the module with their types, so calls through it are checked, and a name the
module does not export is an error, just as in a named import. An exported class creates its objects with
`utils.Rect.new(1, 2)` there. To write it as a type, extend it or use `new`, import it by name:

```nebra
import * as utils from "lib/utils"
import { Rect } from "lib/utils"

local area: Rect = new Rect(1, 2)
local other = utils.Rect.new(3, 4)      -- a Rect as well
```

A module that is only [declared](./declarations.md) has its types in every kind of import. There is one
difference: `import utils from "lib/utils"` reports no name the declaration lacks, and `utils` itself has no
type, because a declaration written by hand does not say whether the module returns a table of its members or
something with more to it, such as a function. `import * as utils` takes the declaration at its word and
reports such a name.

### Side-Effect Import

Runs the module without binding any names:

```nebra
import "polyfill"
```

### Glob Import

A side-effect import can load every matching file at once:

```lua
import "models/*.neb"
```

This is the same as writing one import per file, in alphabetical order:

```lua
import "models/Inventory"
import "models/Player"
```

`*` matches within a directory and `**` across directories, so `"models/**/*.neb"` also reaches the files of nested directories. The `.neb` at the end is optional. Like any path, a glob is tried against the directory of the importing file first and the source root after it. The importing file itself and `.d.neb` files are left out. A glob that matches nothing is a warning.

Only side-effect imports can be globs: a named import needs to know which module each name comes from.

### Type Import

Brings in names that are only used as types. Nothing is loaded at runtime, so two modules may import each other's types, which a regular import rejects as a cycle:

```nebra
-- User.neb
import type { House } from "./House"

export class User
    houses: House[] = {}
end
```

```nebra
-- House.neb
import type { User } from "./User"

export class House
    owner: User? = nil
end
```

Using a type-imported name as a value, as in `new House()` or `class Villa extends House`, is an error; import it without `type` there.

`value is House` works with a type import as well. The class itself is not there, so it is recognized by its name and its module. Import it without `type` to tell apart classes of the same name that two packages declare in a module of the same path.

### Import Inside of a Function

Every form of import can also stand in a function or another block. Its names are known there only, and
so are the `extend` blocks of the module. In a function the module is loaded when the function runs, so
two modules may use each other this way:

```nebra
-- shop.neb
export function price(item: string): number
    return 5
end

export function describe(item: string): string
    import { label } from "./labels"
    return label(item)
end
```

```nebra
-- labels.neb
import { price } from "./shop"

export function label(item: string): string
    return item .. " for " .. price(item)
end
```

An import in a block at the top level, such as in an `if`, runs while the file is loaded, like one outside
of it.

## Exporting

### Export Function

```nebra
export function calculate(x: number): number
    return x * 2
end
```

An exported function is local to its module and reaches other files through an import only. A function without `export` or `local` is a global, as in Lua.

### Export Local Function

```nebra
export local function helper(): string
    return "help"
end
```

This is the same as `export function`.

### Export Variable

```nebra
export local PI: number = 3.14159
```

An importing file gets the value the variable has when the module has run. Assigning the variable later does not
reach it, so export a function that returns a value that changes:

```nebra
local count: number = 0

export function increment()
    count = count + 1
end

export function getCount(): number
    return count
end
```

### Export Enum

```nebra
export enum LogLevel
    Debug
    Info
    Warn
    Error
end
```

### Export Class

```nebra
export class Connection
    host: string
    port: number

    constructor(host: string, port: number)
        self.host = host
        self.port = port
    end
end
```

### Export Interface

```nebra
export interface Handler
    function handle(data: string): void
end
```

### Re-export

Exports names of another module as names of this one, optionally renamed, so one module can gather a package's public parts:

```nebra
export { Model, Collection } from "./orm/Model"
export { Uuid as Id } from "./types/Uuid"
```

The file can use the names too, `Model`, `Collection` and `Id` here, as if it had imported them. An `import`
of the same name from the same module may stand beside the re-export; both mean the same thing. Anything else
declared under such a name is an error.

## Module Return

Exports compile to a return table at the end of the file:

```lua
-- Generated Lua
local function calculate(x)
    return x * 2
end

return {
    calculate = calculate
}
```

A module can also end in a `return` of its own, as in Lua, and give importers a single value that way:

```nebra title="entities/player.neb"
class Player
    name: string = "unnamed"
end

return Player
```

```nebra
import Player from "entities/player"

print(new Player().name)
```

The value takes the place of the table, so a file cannot do both: exporting a function, class, enum or
variable from a file that ends in `return` is an error (`E3007`). Types exist without the table, so
`export interface` and other exports of interfaces and contracts are fine there, for `import type`.

## Packages loaded through a global

Some runtimes cannot load the files of another package; nanos world is one. A package for such a runtime sets [`runtime_global`](../advanced/configuration.md#runtime_global-string-optional) in its `nebra.toml`, and its root module `init.neb` re-exports everything it offers:

```toml
# nanos-orm/nebra.toml
runtime_global = "NanosORM"
runtime_export = "Package.Export(%name, %value)"
```

```nebra
-- nanos-orm/src/init.neb
export { Model } from "./model/Model"
export { Collection } from "./orm/Collection"
```

The root module then ends by setting the global to its exports. The package's entry has to load it, such as with `import "./init"`. A project depending on the package imports from it as usual, and the import reads the global:

```nebra
import { Model } from "nanos-orm"
import type { Uuid } from "nanos-orm/types/Uuid"

class User extends Model
    key: Uuid
end
```

Values come only from the package itself, `"nanos-orm"`; its other modules can still be imported with `import type`. When the package is not loaded when the project starts, the import fails with the package's name.

Interfaces are types, so a class can implement one from any module of the package. The [default methods](./interfaces.md#default-methods) it takes over come from the global as well: the root module offers those of every module in the package, and loads a module when one of its defaults is called first.

## Import Path Resolution

Paths use forward slashes and no file extension. A path is looked up in this order, as a file or as a directory with an `init.neb`:

1. from the directory of the importing file, so `"util"` and `"./util"` both find a file next to it
2. from the source directory (`source` in `nebra.toml`)
3. in `nebra_modules/`, where a package goes by the name it is installed as
4. in the directories of [`[code] libs`](../advanced/configuration.md#code---codegen-tweaks)

The generated Lua names a module of the project by its path from the output root, however the import is written, so a module is loaded once and `require` finds it from every directory:

```nebra
-- src/game/player.neb
import { Item } from "./item"        -- require("game/item")
import { log } from "../util/log"    -- require("util/log")
import { trim } from "nebra-strings" -- require("nebra-strings")
```

The `init.neb` of a directory in a package is the module of that directory, so `"nebra-strings/case"` and `"nebra-strings/case/init"` are the same one and load it once.

The options [`import_statement`, `import_extension` and `import_path`](../advanced/configuration.md#code---codegen-tweaks) adapt this to hosts with a loader of their own.

### Names of Lua Libraries

`require` first looks for a module that is loaded already, and Lua's own libraries always are. `require("math")` therefore returns the library `math`, never a `src/math.neb`. Importing a value from such a file is an error (`E3005`); rename the file or move it into a directory:

```nebra
import { add } from "math"          -- error: require("math") returns the library of Lua
import { add } from "util/math"     -- fine, require("util/math")
import type { Shape } from "math"   -- fine, nothing is loaded
```

It concerns `_G`, `coroutine`, `debug`, `io`, `math`, `os`, `package`, `string` and `table`, as well as `bit32` (5.2 and 5.3), `utf8` (5.3 and 5.4) and `bit`, `ffi` and `jit` (LuaJIT). `nebra run` and `nebra test` run the code in Lua 5.4 and report `utf8` for every target. A package cannot have one of these names either, unless it is loaded through a [global](#packages-loaded-through-a-global). Hosts with a loader of their own, which an `import_statement` other than `require(%s)` stands for, are not affected.

### Files Outside of the Source Directory

A file outside of the source directory is not part of the build, so importing a value from it is an error. `import type` works, and so do the directories in `[code] libs`, whose modules the host has to provide.
