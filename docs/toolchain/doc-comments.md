---
sidebar_position: 6
title: "Doc Comments"
description: "LuaCATS-style doc comments and generating a documentation site with nebra docs."
---

# Doc Comments

Nebra's documentation syntax is **LuaCATS-compatible**: triple-dash line comments (`---`) and tag-prefixed lines like `---@param`, `---@return`. The same comments serve three purposes:

1. **LSP hover** - your editor shows the comment when you hover a symbol.
2. **`.d.neb` generation** - comments propagate into the generated declaration file when `generate_declarations = true`.
3. **Doc site generation** - `nebra docs` reads them to produce Markdown + an HTML site for your project's public API.

```nebra
--- Returns a greeting for the given name.
---
--- @param name The person to greet
--- @return A greeting string
function greet(name: string): string
    return "Hello, " .. name .. "!"
end
```

---

## Comment forms

| Form          | Effect                                                      |
|---------------|-------------------------------------------------------------|
| `--- text`    | Documentation comment, one or more lines of Markdown        |
| `---@tag ...` | Tag with arguments (`@param`, `@return`, `@see`, ...)       |
| `--[[ ... ]]` | Documentation comment as a block, when it ends in the line above a declaration |
| `-- text`     | Regular comment (ignored by docs)                           |
| `---- text`   | Four dashes and more: a line between sections (ignored by docs) |

A documentation comment belongs to the declaration directly below it. Only annotations such as `@side(server)` may stand in between; an empty line or any other line detaches the comment. Of several declarations in one line only the first one has it, so the members of `enum Level Low High end` have none.

```nebra
--- Attached.
function attached() end

--- Not attached - there is an empty line below.

function detached() end

--- Attached again.
function attachedAgain() end
```

---

## Supported tags

| Tag                                  | Purpose                                                       |
|--------------------------------------|---------------------------------------------------------------|
| `@param <name> <description>`        | Document a parameter                                          |
| `@param <name> <type> <description>` | Type-annotated param (shown instead of the declared type)     |
| `@return <description>`              | Document the return value                                     |
| `@return <type> <description>`       | Type-annotated return                                         |
| `@throws <description>`              | Document an error condition                                   |
| `@see <ref>`                          | Cross-reference: another function, class, or URL              |
| `@since <version>`                    | When this symbol was introduced                              |
| `@deprecated [reason]`                | Mark as deprecated (struck through in completion)            |
| `@example`                            | Followed by lines of example code (until next tag or end)    |
| `@field <name> <type> <description>`  | Document a class / interface / struct field                 |
| `@generic <T> <description>`          | Document a type parameter                                    |

Unknown tags pass through verbatim into the generated docs - you can use whatever doc convention your project already follows.

The text of a tag may go on in the next lines, until an empty line or the next tag. Code of an `@example` goes on until the next tag. Inside a code fence nothing is a tag.

You rarely need a type in a tag, because the declared one is shown. The first word of the text counts as a type when it is a primitive such as `string`, a type expression such as `string[]`, `A | B` or `fun(x: number): string`, or a name the file declares, imports or uses in an annotation. So `@param who The person` has the text "The person", and `@param who Player The person` names the type `Player`.

---

## Documenting classes, interfaces, enums

```nebra
--- A 2D point in Cartesian coordinates.
---
--- @since 1.0
class Point
    --- The x-axis position.
    x: number

    --- The y-axis position.
    y: number

    --- Constructs a new point at the given coordinates.
    ---
    --- @param x The horizontal position
    --- @param y The vertical position
    constructor(x: number, y: number)
        self.x = x
        self.y = y
    end

    --- Returns the squared distance to another point. Cheaper than `distance`
    --- because it skips the `sqrt`.
    ---
    --- @param other The point to measure to
    --- @return The squared distance
    function distanceSq(other: Point): number
        local dx = self.x - other.x
        local dy = self.y - other.y
        return dx*dx + dy*dy
    end
end
```

Fields, methods, constructors, accessors, operators, the members of an `extend` block, and the class itself all carry their own doc comments. Each shows up as a separate section in the generated docs.

---

## Module-level docs

A `---` comment at the very top of a file becomes the **module summary**. Leave an empty line below it; directly above a declaration it documents that declaration instead. (A `local M = {}` below it stands for the module.)

```nebra
--- # Math utilities
---
--- Small, fast 2D math helpers. Designed for use in tight inner loops - no
--- allocations in any function in this module.

function dot(a: { x: number, y: number }, b: { x: number, y: number }): number
    return a.x * b.x + a.y * b.y
end
```

Markdown formatting (headings, code fences, lists) is preserved in the generated HTML.

---

## Generating documentation

```bash
nebra docs                      # → docs/index.md + docs/html/index.html
nebra docs --out site/api       # custom output
nebra docs --no-html            # markdown only
nebra docs --no-md              # html only
```

The generator:

1. Compiles the project (the same pipeline as `nebra build`, but with docs collected as a side effect).
2. For everything a module gives to its importers, emits a section with its signature and its doc comment in `modules/<module>.md`: the exported declarations, the names it re-exports from other modules, and for a module that ends in a `return` the value or the members of the table, such as `function M.go()` and `M.version = "1.0"`. A value without a name, as in `return function(a: number) ... end`, is documented under the name of its module, with the comment above the `return`. A module that gives nothing and has no comment at its top gets no page.
3. For HTML: builds an index page with a sidebar (one entry per module), plus one HTML file per module. Markdown is rendered to HTML using a built-in renderer (no external Pandoc or Marked needed).

```
docs/
├-- index.md                 # list of modules
├-- modules/
│   ├-- math.md
│   └-- utils/strings.md
└-- html/
    ├-- index.html           # site index with sidebar
    ├-- assets/style.css     # ships with the generator
    └-- modules/
        ├-- math.html
        └-- utils/strings.html
```

`docs/html` is a static directory you can drop into GitHub Pages, Netlify, or any static host.

A project with errors is not documented: the errors are printed and the command ends with exit code 1. A [types-only package](../advanced/configuration.md) is documented from its `.d.neb` files, with a page for every module they declare.

With `generate_docs = true` in `nebra.toml`, every `nebra build` writes the same files to `docs/` in the output directory. The page of a module that is gone is removed there. `nebra docs` removes nothing, but replaces files of the same names in its directory.

---

## Doc comments survive into `.d.neb`

When `generate_declarations = true` (the default), the compiler writes a `<name>.d.neb` into the output directory that other Nebra projects read when they `import` from the package. **Doc comments are preserved**, as they were written, on every declaration and every module in the emitted file:

```nebra
-- generated: out/my-lib.d.neb
declare module "my-lib"
    --- Returns the absolute value.
    ---
    ---@param x The input
    ---@return |x|
    function abs(x: number): number
end
```

So a downstream consumer's editor shows your hover text for every API call - no separate documentation step required.
