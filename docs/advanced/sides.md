---
sidebar_position: 3
title: "Sides (Client / Server / Shared)"
description: "Client, server and shared execution-side scoping for multiplayer sandbox projects."
---

# Sides (Client / Server / Shared)

Nebra can split your type universe by **execution side** - the multiplayer
sandbox pattern made famous by Garry's Mod, FiveM, and nanos-world. A symbol
declared as server-only can't be referenced from a client-side file, and vice
versa. Errors are caught at compile time before they reach the runtime.

> Sides are **opt-in per project**. Without a `[sides]` block in `nebra.toml`,
> every file accepts every symbol - exactly the pre-sides default.

## Mental model

Two pieces fit together:

1. **Annotations on declarations** - each `declare class`, `declare function`,
   `class`, `interface`, etc. can carry `@side(client)`, `@side(server)`, or
   `@side(shared)`. The annotation says where the symbol is **available**.
2. **Globs in `nebra.toml`** - a `[sides]` block maps folder globs to the side
   bits a file is **allowed to reach**. A file in `src/Server/**` typically
   accepts `["server", "shared"]`.

A symbol can be used when the file accepts one of the sides it is available on.
Unannotated symbols carry an implicit "any" side and are reachable from any file
(so existing code keeps working).

## Annotating declarations

`@side` works on top-level decls **and** on individual class / interface
members - methods, fields, constructors, getters/setters, operators. Both
regular and `declare` forms are supported.

```nebra
declare class Player
    Name: string

    @side(server) function Kick(reason: string): nil
    @side(server) function Ban(reason: string): nil

    @side(client) function ShowToast(msg: string): nil

    @side(shared) function GetID(): number

    -- Unannotated members default to "any" - reachable from every file.
    function GetName(): string
end

@side(client)
declare class Camera
    @side(client) function SetFov(fov: number): nil
end

@side(server) declare function BroadcastChat(msg: string): nil
@side(client) declare function ShowToast(msg: string): nil
```

The `Player` example above shows the typical pattern: the class **type** is
reachable from any side (the user can hold a `Player` reference everywhere),
but individual methods carry their own side mask. A `client` file that calls
`player:Kick(...)` gets a compile error; calling `player:ShowToast(...)`
works.

You can list multiple sides if a symbol is genuinely available on more than
one. What exists on the client and on the server exists everywhere, so
`@side(client, server)` can be used in every file, shared ones included, the
same as without the annotation. A side that does not exist and an empty
`@side()` are errors.

## Configuring file scopes

```toml
# nebra.toml
[sides]
"src/Client/**" = ["client", "shared"]
"src/Server/**" = ["server", "shared"]
"src/Shared/**" = ["shared"]
```

Each key is a glob (supports `*`, `**`, `?`) matched against the source path
relative to the project root. Each value is the list of side bits the file is
allowed to use.

- A **server** file (`src/Server/**`) accepts `server` and `shared` symbols.
- A **client** file (`src/Client/**`) accepts `client` and `shared` symbols.
- A **shared** file (`src/Shared/**`) accepts only `shared` symbols - code in
  here will run on both sides, so it must not depend on anything that's only
  available on one of them.

A file matched by several globs accepts the sides of all of them; a more
specific glob does not replace a wider one. Files that don't match any glob
default to "any" - unrestricted. Build
incrementally: start with one folder under `[sides]`, expand from there.

## What gets checked

Every use of a symbol, wherever it is written:

- **Names**: variables, function calls, `new`, `instanceof`, `is`, `as`, type
  patterns, type annotations, `extends` and `implements`, and the bounds of type
  parameters.
- **Members** of classes and interfaces, looked up on the type of the value:
  fields, methods, static functions, constructors with `new` and `super(...)`,
  `super:method()`, and members by key such as `player["Secret"]`. On a type
  parameter they come from its bound. The getter and the setter of a property
  are checked on their own: reading needs the one, assigning the other.
- **Operators**: `a + b`, `#a`, `a[key]`, `a(...)` and the others a class declares.
- **Extensions**: the methods, getters and operators of an `extend` block. One without a
  side of its own has that of the block.

A function, method, operator or constructor with several overloads can be used when one of them is
available. Arguments that only an overload of another side takes are reported as a use of that side. The
side of a member holds for the classes that inherit it, unless they declare the
member again.

When a mismatch is found:

```
Semantic#ErrSymbolWrongSide:
Symbol 'Player.Kick' is server-side only and cannot be used in
this client+shared-side file
```

Errors stay normal compile errors, so your editor underlines the offending
reference and your CI fails the build.

## Imports

A module runs on the sides its file accepts, and on both when it accepts only `shared`. Importing one is an error when the importing file also runs on a side the module does not, because the file would be missing there at runtime:

```nebra
-- src/Shared/recipes.neb
import { secret } from "Server/secret"      -- error
import type { Secret } from "Server/secret" -- allowed, loads nothing
```

Side-effect imports, glob imports and `export { } from` are checked the same way. A module or importing file outside every glob is unrestricted.

## Notes & limits

- A child class that re-declares a parent member without an explicit
  `@side` is treated as **unrestricted** - the override intentionally
  drops the parent's restriction. Annotate the override too if you want
  the same scoping.
- `@side` is a **builtin compiler annotation** - it does not go through the
  user-script annotation pipeline, so you cannot redefine or rewrite it from
  a `.neb` annotation file.
- Imported symbols inherit the side of the original declaration; you don't
  need to re-annotate at the import site.
- Type parameters (`<T>`) are never side-restricted - the side check skips
  symbols of kind `TypeParam`.
- The default for unannotated symbols is "any" (wildcard), so introducing
  `[sides]` to an existing project will not silently restrict anything until
  you start adding `@side` annotations.
