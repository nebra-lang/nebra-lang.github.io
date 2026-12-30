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

A module that is only [declared](./declarations.md) has its types in named imports. Imported as a whole, it
is untyped.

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

Using a type-imported name as a value, as in `new House()`, is an error; import it without `type` there.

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

The options [`import_statement`, `import_extension` and `import_path`](../advanced/configuration.md#code---codegen-tweaks) adapt this to hosts with a loader of their own.

A file outside of the source directory is not part of the build, so importing a value from it is an error. `import type` works, and so do the directories in `[code] libs`, whose modules the host has to provide.
