---
sidebar_position: 2
title: "Annotations"
description: "Compile-time IR rewriting with builtin annotations and your own annotation files."
---

# Annotations

Annotations are compile-time metadata that can **rewrite the IR**. They are Nebra's answer to decorators (TypeScript / Python), attributes (C#), and macros (Rust): a way to attach behavior to declarations without changing the call sites.

```nebra
@log("starting work")
function work()
    -- ...
end
```

When the compiler meets `@log`, it looks up the annotation file named `log`, hands its `apply` function the declaration as a Lua table, and runs it in a sandboxed Lua interpreter. Whatever `apply` returns replaces the declaration before the rest of the compiler sees it.

---

## Writing an annotation

An annotation is a `.neb` file of its own. The file name is the annotation's name, so `annotations/log.neb` defines `@log`. It exports two things: an `annotation` table describing where it may be used and which arguments it takes, and an `apply` function.

```nebra
-- annotations/log.neb
export local annotation = {
    targets = { "Function", "ClassMethod" },
    params = {
        message = { type = "string", required = false }
    }
}

export function apply(target, args)
    local label = args.message or "called"
    table.insert(target.body, 1, ir.exprStmt(ir.call("print", {
        ir.stringLiteral("[log] " .. label)
    })))
    return target
end
```

- `targets` lists the kinds of declaration the annotation may be written on (see [Targets](#targets)). A single kind can also be given as `target = "Function"`. Without either, the annotation is one for global functions.
- `params` declares the arguments by name (see [Arguments](#arguments)).
- `apply(target, args)` receives the declaration and the validated arguments, and returns [what takes its place](#what-apply-returns).

The `annotation` table is read by the compiler and never runs, so everything in it is written as a literal. It has no entries other than these.

An annotation file is checked like any other file: a type error, an unknown name or a mistake in its `annotation` table is reported with its line, and ends the build. It cannot use annotations itself, and it knows only the standard library, the `ir` helpers and the modules it imports: the `globals` of the project describe a host the annotation does not run in. It is always compiled for Lua 5.4 with a 1-based index, whatever `target` and `index_base` the project uses.

---

## Registering annotation files

Tell the compiler where your annotations live:

```toml
# nebra.toml
annotations = [
    "annotations",          # directory
    "lib/special.neb",      # a single file
]
```

In a directory, every file that exports an `annotation` table or an `apply` function is an annotation. Any other `.neb` file next to them is a helper module the annotations can import.

The files of an annotation directory are not built, tested or documented as part of your program, so the directory may lie anywhere, also in the source directory. When a file of the program imports a helper module from there, that module is built with it. Only a directory that holds the whole source directory is treated as mixed: there, just the annotations themselves are left out.

Installed dependencies contribute their annotations automatically.

---

## Helper modules

An annotation file can import other `.neb` files, so annotations can share code:

```nebra
-- annotations/util/naming.neb
export function toSnakeCase(name: string): string
    return string.lower((string.gsub(name, "(%l)(%u)", "%1_%2")))
end
```

```nebra
-- annotations/Table.neb
import { toSnakeCase } from "./util/naming"

export local annotation = { targets = { "Class" } }

export function apply(target, args)
    -- ...
end
```

The imported modules are compiled together with the annotation and bundled into its sandbox. They run in the same annotation environment, so they can use `ir` as well.

---

## Arguments

Positional and named arguments both work:

```nebra
@log("work")              -- positional, bound in the order of `params`
@log(message = "work")    -- named
@log                       -- no arguments
```

`args` is a table keyed by parameter name, with defaults filled in, so the handler reads `args.message` however the annotation was written.

Each entry of `params` describes one argument:

| Field | Meaning |
|---|---|
| `type` | `"string"`, `"number"`, `"boolean"`, `"table"` or `"any"`. Without it, the argument may be anything. |
| `default` | The value of an argument that is left out. |
| `required` | An argument has to be given unless this is `false` or there is a `default`. |

An argument is a literal: a string, a number, `true`, `false`, `nil` or a table of literals. A table is either a list (`{ "a", "b" }`) or has a name for each value (`{ min = 1, max = 5 }`). A name or a calculation is an error, since nothing has a value yet when annotations run. `nil` counts as left out. An argument the annotation does not declare is an error (`E500A`), and so is one given twice (`E4066`), as in `@log("work", message = "work")`.

```lua
-- annotations/Column.neb
export local annotation = {
    targets = { "ClassField" },
    params = {
        name = { type = "string" },
        size = { type = "number", default = 255 },
        tags = { type = "table", required = false },
    }
}
```

```lua
@Column("mail", size = 120, tags = { "unique" })
mail: string = ""
```

---

## Targets

| Target             | Applies to                          |
|--------------------|-------------------------------------|
| `Function`         | Global functions                    |
| `LocalFunction`    | `local function` declarations       |
| `Variable`         | `local` declarations                |
| `Parameter`        | Parameters of functions, methods, constructors and accessors |
| `Enum`             | `enum` declarations                 |
| `EnumMember`       | Members of an enum                  |
| `Class`            | `class` declarations                |
| `ClassMethod`      | Methods of a class                  |
| `ClassField`       | Fields of a class                   |
| `ClassConstructor` | Constructors of a class             |
| `ClassAccessor`    | Getters and setters of a class      |
| `Interface`        | `interface` declarations            |
| `InterfaceMethod`  | Methods of an interface             |
| `InterfaceField`   | Fields of an interface              |
| `Extend`           | `extend` blocks                     |
| `ExtensionMethod`  | Methods, getters and operators of an `extend` block |

Operators of a class are methods. Declarations are found wherever they are written, also inside of functions and blocks.

Using an annotation on a kind it does not list is an error. So is one on a `declare function`, a `declare` variable or a `declare module`: they only describe what the host provides, so there is no code to rewrite. The [builtin annotations](#compiler-builtins) can be written on them. The fields of a [contract](../language/contracts.md) take the rules of contracts only.

---

## What `apply` receives

The target is the declaration's IR as a Lua table. `__kind` names the node type (such as `"FunctionDecl"` or `"ClassDecl"`), and every property of the node is a camelCased field: a class has `fields`, `methods`, `constructors`, `accessors` and `annotations`, a field has `name`, `typeAnnotation` and `defaultValue`, a name is `{ name = "...", span = ... }`. The first constructor of a class is also there as `constructor`.

A function, method, constructor or accessor has its statements in `body`. A `return` at its end is kept apart, in `returnStmt`, so adding to the end of `body` adds in front of it. A new `return` can be written in either place.

What has no form in Lua, such as a documentation comment, is an opaque table `{ __opaque = n }`. Return it as it is.

Annotations run before names and types are resolved. A type written by name, such as `Json<any>` or `DateTime`, therefore arrives with `kind = "Named"`: whether it is a class, an interface or an enum is not known yet.

A declaration's own annotations run before those of its members. A class annotation sees its fields and methods as they are written, including their annotations:

```nebra
export function apply(target, args)
    for _, field in ipairs(target.fields) do
        for _, marker in ipairs(field.annotations or {}) do
            if marker.name.name == "Column" then
                -- ...
            end
        end
    end
    return target
end
```

The member annotations then run on whatever the class annotation returned.

---

## What `apply` returns

- The target itself, changed or not: it replaces the declaration.
- A list: its entries replace the target. A declaration can be replaced by any statements, so an annotation can add code before or after it. A field can be replaced by several fields, a parameter by several parameters, and so on.
- An empty table: the target is removed.

Returning nothing is an error, as it is nearly always a forgotten `return target`.

```lua
export function apply(target, args)
    local registration = ir.exprStmt(ir.call("register", { ir.nameExpr(target.name.name) }))
    return { target, registration }
end
```

When further annotations follow on the same target, the next one runs on the first returned node that is of the same kind as the target. A list without one is an error, unless it is empty. When the declaration is exported, that node is the one that stays exported.

Anything else, such as a node without a required field or a string where an expression belongs, is reported at the annotation with the field and the kind of node it was found in:

```
error[E500C]: Annotation '@log' returned malformed IR: `expression` of a ExprStmt has to be an expression, but is a string
```

An error raised by `apply` is reported there as well, with the line of the annotation file:

```
error[E500B]: Annotation '@log' runtime error: annotations/log.neb:9: attempt to index a nil value (field 'message')
```

---

## The `ir` helpers

The global `ir` builds new nodes without bookkeeping node ids:

| Helper | Builds |
|---|---|
| `ir.stringLiteral(value)`, `ir.numberLiteral(value)`, `ir.boolLiteral(value)`, `ir.nilLiteral()` | Literals |
| `ir.nameExpr(name)` | A reference to a name |
| `ir.call(callee, args)` | A call; `callee` is a node or a name |
| `ir.methodCall(object, method, args)` | `object:method(args)` |
| `ir.dotAccess(object, field)` | `object.field` |
| `ir.newExpr(className, args)` | `new ClassName(args)` |
| `ir.table(fields)` | A table constructor; each entry is a bare node (positional), `{ key = "name", value = node }` or `{ key = node, value = node }` |
| `ir.localDecl(name, value)` | `local name = value` |
| `ir.exprStmt(expr)`, `ir.returnStmt(values)` | Statements |
| `ir.param(name, opts)`, `ir.functionDef(params, body, returnStmt)` | Parameters and anonymous functions |
| `ir.varargExpr()`, `ir.varargMethodCallClosure(object, method)` | `...` and a closure forwarding it |
| `ir.annotation(name, args)` | An annotation, such as a marker for another annotation or for reflection. It is kept, but not run on the target it is added to. [Generated declarations](../language/declarations.md#generated-declarations) leave it out |

Any other node is a table with the name of its kind in `__kind` and a value for each of its fields:

```lua
local loop = {
    __kind = "WhileStmt",
    condition = ir.nameExpr("isRunning"),
    body = { ir.exprStmt(ir.call("step")) },
}
```

To see the fields of a kind, write the code by hand under an annotation that prints its target.

---

## The sandbox

An annotation runs with standard Lua (`string`, `table`, `math`, `pcall`, ...), the `ir` helpers, and `require` for the helper modules it imports. It has no `io`, `os`, `package`, `load`, `dofile` or `debug`: annotations cannot read your filesystem, fetch URLs, or escape the compile. One that runs for more than 5 seconds is ended with an error.

What an annotation prints appears on the standard error output while compiling, so it does not mix with the output of `nebra run`.

---

## Compiler builtins

A small set of annotations is recognised directly by the compiler. They don't go through annotation files, can't be redefined, and don't need an `annotations` entry in `nebra.toml`. Their arguments and targets are checked like those of any other annotation. Each of those with a `template` is written once on a declaration. They change compile-time behaviour rather than IR.

- `@side(client | server | shared)` - multiplayer-sandbox execution-side scoping for declarations. See [Sides](./sides.md) for the full mental model.
- `@reflectable` - records a class, interface, enum, function or variable for [reflection](./reflection.md) under `mode = "annotated"`.
- `@overrideCtor("template")` - overrides how `new ClassName(args)` lowers to Lua. Applied to a `class` (or `declare class`) decl. The template is a format string with two placeholders:
    - `$class` - the resolved class identifier
    - `$args` - the comma-separated rendered arguments

  Example: nanos-world exposes every class as a global call (`Player(args)`, not `Player.new(args)`). The `nanos-world-types` package emits `@overrideCtor("$class($args)")` on every class so:

  ```lua
  -- source
  local p = new Player()
  -- generated Lua
  local p = Player()
  ```

  When the template has no `$args` placeholder, the compiler appends a default `(args)` call so the arguments are never silently dropped.
- `@overrideInherit("template")` - for a host that creates subclasses of its classes itself. Written on a `declare class`, it applies to every class extending that class, directly or further down. The template is the Lua expression that creates the class table:
    - `$base` - the resolved name of the class being extended
    - `$name` - the name of the new class as a quoted string

  Example: nanos world creates a subclass with `Prop.Inherit("Name")`. The `nanos-world-types` package writes `@overrideInherit("$base.Inherit($name)")` on `Entity`, so a plain `extends` is all it takes:

  ```nebra
  class Crate extends Prop
      constructor(location: Vector)
          super(location, new Rotator(), "nanos-world::SM_Cube")
      end

      override function SetScale(scale: Vector): nil
          super:SetScale(scale)
      end
  end

  local crate = new Crate(new Vector())
  ```

  The generated Lua:

  ```lua
  Crate = Prop.Inherit("Crate")
  function Crate:Constructor(location)
      self.Super:Constructor(location, Rotator(), "nanos-world::SM_Cube")
  end
  function Crate:SetScale(scale)
      self.Super:SetScale(scale)
  end

  local crate = Crate(Vector())
  ```

  `super` reaches a method or constructor of the host through `self.Super`, and one of a base class compiled from Nebra through that class. `new` follows the `@overrideCtor` of the nearest base class that has one. Written on a class compiled from Nebra, the template applies to that class alone, which is how a single class gets a different registered name.

  The host decides about the metatable of its objects, so such a class cannot declare accessors or `operator ()`. Other operators, such as `operator +`, `operator ==` and `#`, are written as metamethods into the class the host returned, `Crate.__add`. They work where the host uses that class as the metatable of its objects, as nanos world does. `operator []` and `operator []=` need a method of the host to be called through, named by the arguments `index` and `newindex`:

  ```nebra
  @overrideInherit("$base.Inherit($name)", index = "index", newindex = "newindex")
  declare class Entity
  end
  ```

  Reads and writes then reach them under the rules of the host, and a field the class declares is a key like any other. With `operator []=` calling `self:SetValue(key, value)` and `operator []` calling `self:GetValue(key, nil)`, a declared field lives in the entity's values. A class declaring only one of the two should keep that in mind: a field written through `operator []=` is read back through the host.
- `@overrideIs("template")` - overrides how `value is ClassName`, `instanceof` and a type pattern in `match` test against a class and the classes extending it, or against an interface, for objects whose class Lua's metatables say nothing about. The template is a Lua condition with two placeholders:
    - `$value` - the value being tested, which can be anything, `nil` included
    - `$class` - the resolved name of the class tested against, or the name of the interface

  The value is evaluated once, even when the template uses it several times. The `nanos-world-types` package uses it to test through `IsA`:

  ```nebra
  @overrideIs('(type($value) == "table" or type($value) == "userdata") and $value.IsA ~= nil and $value:IsA($class)')
  declare class Entity
  end
  ```

  Without the annotation, a value is an interface when its class is compiled from Nebra and implements it, which is never the case for an object of the host. An interface describing such objects therefore needs a test of its own. It applies to that interface alone: one that extends it has its own template or the normal test, since a test for `Actor` says nothing about `Pawn extends Actor`.

  ```nebra
  @overrideIs('type($value) == "userdata" and $value:IsA($class)')
  declare interface Pawn
      health: number
  end
  ```

  A [contract](../language/contracts.md) is tested by its fields, so the annotation cannot be written on one.

---

## When NOT to use an annotation

Annotations are powerful and run at compile time, which makes them tempting. Don't reach for them when:

- A plain function would do (e.g. `validate(myValue)` instead of `@validate myValue`).
- The behavior depends on runtime state - annotations only see compile-time IR.
- You need it just to suppress a warning - use the relevant `[rules]` knob instead.

Annotations are best for: registering symbols (routes, event handlers, entities), generating boilerplate, and runtime type guards.
