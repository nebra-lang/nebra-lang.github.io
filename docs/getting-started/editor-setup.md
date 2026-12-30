---
sidebar_position: 3
title: "Editor Setup"
description: "Install the VS Code extension, or wire the built-in Nebra language server into any LSP-capable editor."
---

# Editor Setup

The Nebra language server is not a separate download. It lives inside the same `nebra` binary you
already installed and starts with `nebra lps`, speaking LSP over stdio.

## VS Code

Install the **Nebra** extension from the Visual Studio Marketplace:

<a
  className="button button--primary button--lg"
  href="https://marketplace.visualstudio.com/items?itemName=DasDarki.nebra">
  Open in Marketplace
</a>

<br />
<br />

Or from the command line:

```bash
code --install-extension DasDarki.nebra
```

The extension activates on any `.neb` or `.d.neb` file, finds `nebra` on your `PATH` and launches
`nebra lps` for you. If the binary is somewhere unusual, point at it explicitly:

```json title=".vscode/settings.json"
{
  "nebra.serverPath": "/opt/nebra/bin/nebra"
}
```

### Extension settings

| Setting | Default | What it does |
|---------|---------|--------------|
| `nebra.serverPath` | `""` | Path to the `nebra` executable. Empty means "find `nebra` on `PATH`". |
| `nebra.inlayHints.types` | `true` | Show the inferred type of locals declared without an annotation. |
| `nebra.inlayHints.parameterNames` | `true` | Show parameter names before the arguments of a call. |
| `nebra.sideMarkers` | `"hover"` | Where to show which [side](../advanced/sides.md) code runs on. `"hover"` shows it in the hover only, `"declarations"` adds a colored box to every declaration, `"all"` also to every use of something restricted to a side, `"off"` shows it nowhere. |
| `nebra.diagnostics.delay` | `120` | Milliseconds the server waits after typing stops before it updates diagnostics. |
| `nebra.trace.server` | `"off"` | LSP traffic logging. Set to `"messages"` or `"verbose"` when reporting a bug. |

The boxes are orange for the client, blue for the server and green for both. Change the colors with
`nebra.sideClient`, `nebra.sideServer` and `nebra.sideShared` under `workbench.colorCustomizations`.

The side of a declaration is that of its own `@side`, of the declaration around it, or of its file as
`[sides]` in `nebra.toml` sets it. The hover of a local variable or parameter names a side only when it
has a `@side` itself.

### Commands

| Command | What it does |
|---------|--------------|
| `Nebra: Compile this file` | Compiles the active file through the language server, without leaving the editor. |
| `Nebra: Build the project` | Runs `nebra build`. |
| `Nebra: Run the project` | Runs `nebra run`. |
| `Nebra: Run the tests` | Runs `nebra test`. |
| `Nebra: Watch and rebuild the project` | Runs `nebra watch`. |
| `Nebra: Install the dependencies` | Runs `nebra install`. |
| `Nebra: Compile a standalone binary` | Runs `nebra compile`. |
| `Nebra: Generate the documentation` | Runs `nebra docs`. |
| `Nebra: Run a nebra command...` | Asks for the arguments and runs `nebra` with them, such as `add github:owner/repo@v1`. |
| `Nebra: Open the nearest nebra.toml` | Opens the configuration of the project the active file belongs to. |
| `Nebra: Restart the language server` | Stops the language server and starts it again. |

The commands that run `nebra` do so in the terminal, in the project of the active file: the directory
of the nearest `nebra.toml` above it. Without an active file in a project you choose one from the
workspace.

Tests written with [`nebra:test`](../toolchain/testing.md) get run buttons above the import, `test(...)`,
`it(...)` and `describe(...)`, which run the file, the test or the suite.

`nebra.toml` gets completion and hovers for its keys. With the Even Better TOML extension installed,
that extension provides them from the same schema.

Server logs appear in the **Nebra Language Server** output channel, which is the first place to look
if something behaves oddly.

## Zed

The [Nebra extension for Zed](https://github.com/nebra-lang/zed-nebra) brings a tree-sitter grammar
for highlighting, brackets, indentation, the outline and text objects, and starts the language server
for `.neb` and `.d.neb` files.

Until it is listed under `zed: extensions`, install it from a checkout:

```bash
git clone https://github.com/nebra-lang/zed-nebra
```

Then run `zed: install dev extension` from the command palette and pick the `zed-nebra` directory.
Zed builds the extension itself, which needs Rust installed through `rustup`.

The extension starts `nebra lps` with the binary set in `lsp.nebra.binary.path`, otherwise `nebra`
on your `PATH`, otherwise the latest release downloaded for your platform. The server settings go
under `lsp.nebra.settings`, with the same names the VS Code extension uses:

```json title="settings.json"
{
  "lsp": {
    "nebra": {
      "binary": {
        "path": "/opt/nebra/bin/nebra",
        "arguments": ["lps"]
      },
      "settings": {
        "inlayHints": {
          "types": true,
          "parameterNames": true
        },
        "sideMarkers": "hover",
        "diagnostics": {
          "delay": 120
        }
      }
    }
  },
  "inlay_hints": {
    "enabled": true
  }
}
```

| Setting | Default | What it does |
|---------|---------|--------------|
| `inlayHints.types` | `true` | Show the inferred type of locals declared without an annotation. |
| `inlayHints.parameterNames` | `true` | Show parameter names before the arguments of a call. |
| `sideMarkers` | `"hover"` | `"off"` leaves the side code runs on out of the hover. |
| `diagnostics.delay` | `120` | Milliseconds the server waits after typing stops before it updates diagnostics. |

Zed starts a binary set in `binary.path` with only the `binary.arguments` given next to it, so
they must be `["lps"]`. Zed shows inlay hints only with `inlay_hints.enabled` set.

Tests written with `nebra:test` get run buttons in the gutter next to `test(...)`, `it(...)` and
`describe(...)`, which run that test or suite with `nebra test <file> <name>`. `task: spawn` offers
`nebra build`, `run`, `test`, `watch`, `install`, `compile` and `docs`, run in the root of the
worktree.

Unlike in VS Code, the side of a function is shown only in its hover, without the colored markers in
the editor, and there is no command to compile a single file. Use the `nebra build` task instead.
The server logs are under `dev: open language server logs`.

## What the language server gives you

The server runs the same compiler pipeline the CLI does, so its answers match what `nebra build`
would say.

Files that change outside of the editor are noticed, such as after a checkout or a `nebra install` in the
terminal.

`nebra build` stops at syntax errors, since what the rest of the file means depends on them. While a
line is unfinished, the editor shows its syntax error and the messages that were there before it, in the
file itself and in the files that import it. New ones appear once the file can be read again.

| Feature | Notes |
|---------|-------|
| Diagnostics | Errors and warnings as you type, with the same codes and help text the CLI prints |
| Hover | Inferred type of any expression, resolved signatures with their type parameters, the members of a class or interface, the [side](../advanced/sides.md) something runs on, and your `---` doc comments. On a call of an [overloaded function](../language/functions.md#overloading), the overload the call picks |
| Completion | Scope-aware symbols, class and interface members, and the names of types, the primitive ones included, wherever a type is written. Names other files and installed packages export are offered as well and imported when you pick them, those of a [`declare module`](../language/declarations.md#declaring-modules) included, and paths of modules inside of `import`. Where a value of a known type is expected (an annotated local, a default, an argument, an assignment, a `return`, `==`, `??`, a `match` case, or a field or element of a table literal written for a known type), what fits comes first: the members of an expected enum, written as the [shorthand](../language/enums.md#member-shorthand), then the values and functions of that type |
| Signature help | Parameter hints while you type a call, including overloads and type parameters |
| Go to definition | Across files and across packages, including into `.d.neb` declarations. A call leads to the overload it picks, the path of an import to the module, the key of a table literal to the field it fills, and the name of an argument in an [annotation](../advanced/annotations.md) to its parameter |
| Find references | Every use in the whole workspace, of variables, functions, types and members, also under the name an import gives them. The overloads of a function share one name, so their uses are listed together |
| Go to type definition | From a value to the class, interface or enum it has as its type |
| Go to implementation | From an interface, class or method to what implements, extends or overrides it |
| Rename | Renames variables, functions, types, type parameters, labels and members in every file, see [below](#rename) |
| Document symbols | Outline view and breadcrumb navigation |
| Workspace symbols | Search for a declaration by name in the whole project |
| Highlights | The other uses of the name under the cursor in the file |
| Semantic tokens | Type-aware highlighting that plain regex grammars cannot do |
| Inlay hints | Inferred types of locals and parameter names of calls |
| Code lens | Buttons that run a test, a suite or all tests of a file |
| Call hierarchy | What calls a function and what it calls, with constructors, getters, setters and operators, for the overload under the cursor. Calls through an interface or a base class count for the methods that implement or override it |
| Type hierarchy | The base types and subtypes of a class or interface |
| Folding and selection | Fold blocks, and grow the selection from an expression to the block around it |
| Quick fixes | See [below](#quick-fixes-and-refactorings) |
| Refactorings | See [below](#quick-fixes-and-refactorings) |

### Quick fixes and refactorings

A quick fix is offered on the error it solves:

- import a name another file or an installed package exports or a `declare module` declares, or export it there
- implement the missing members of an interface or abstract class; the values of its fields and the bodies of its methods are yours to write. A default value that uses something your file cannot name is written as `nil` and is yours to fill in as well
- make a class `abstract` that declares an abstract method
- add or remove `override`
- make a local `mut`
- change the annotation of a local to the type its value has
- call a method with `:` instead of `.`
- handle a value that can be `nil` with `?.` or `!`

The refactorings are offered on a selection or on the name under the cursor:

| Refactoring | What it does |
|-------------|--------------|
| Extract to a local variable | Puts the selected expression into a local in front of the statement |
| Extract to a local function | Moves the selected statements into a function, with the locals they need as parameters |
| Inline | Replaces the uses of a local with its value and removes it |
| Organize imports | Sorts the imports, merges those of one module and removes unused names |

In versions after 0.5.25 they are offered only where the program does the same afterwards. A call,
for example, cannot be inlined into a loop, and `t.n` cannot be inlined past an assignment to it. When
an action you expect is missing, that is usually the reason. They are not offered either while the file
does not parse. An import nothing of which is used becomes `import "module"` when loading the module
does something, such as printing or setting a global.

### Rename

A rename changes every place that has to change with it: the overrides of a method and the interface
it implements, the keys of the tables written for an interface, the names in imports, every overload
of a function, the names in the `@param`, `@return`, `@field` and `@generic` lines of
[doc comments](../toolchain/doc-comments.md), and the ids [reflection](../advanced/reflection.md) knows
a declaration by, such as `reflect.get("main::Weapon")`. The program means the same afterwards. The server
compiles the renamed program before it answers, and where it cannot be sure of that it refuses and
says why, for example:

- the new name is a keyword, or it is taken where the name is used. A global function cannot take the name
  of another global, those of the standard library and of packages included
- the name belongs to a package, to the standard library or to a `declare`
- the name is a parameter of an annotation, which its file and the arguments of its uses both name
- the field is also read from a value of type `any`, or its name is used as a value with `keyof`
- a table with the field goes into a value of type `any` or `table`, and somewhere such a value is taken
  for a type that has a field of this name, or its keys are read with `pairs`. Give the value a type of
  its own and the rename goes through
- the name is a key of a map such as `{ [string]: number }`. The keys of a map are data: `pairs` hands them
  out, and `scores[name]` finds them by a text the program puts together
- the program puts the id of a declaration together for `reflect`, as in `reflect.get("main::" .. name)`,
  or writes the name as a text that may be compared with what `typeof` or `reflect` gives, or with the
  names in an enum or module it goes through with `pairs`
- the program puts a table into `_G` or `package.preload`, and a `declare` has a member of the name
- a file that mentions the name has syntax errors

Two table types written out with the same fields, such as `{ x: number }` in two places, are one type,
so their fields are renamed together. Names the program puts together out of parts the server
cannot see, such as an id for `reflect` read from a file, and names in Lua files are not followed.

### Compiling one file

`Nebra: Compile this file` writes what `nebra build <file>` writes: the Lua of the file and of the
modules it imports, below the output directory of the project. The text in the editor counts, also
when it is not saved yet. A message names the file that was written, or the first error when there is
one.

### Mistakes in nebra.toml

Mistakes in `nebra.toml` and in the files it `extends` are shown in the file, warnings about settings
without an effect included. While a file cannot be used, the server goes on with the last
configuration that worked.

## Other editors

Any LSP client works. Point it at `nebra lps` over stdio and register the `.neb` and `.d.neb`
extensions.

### Neovim

```lua title="init.lua"
vim.filetype.add({ extension = { neb = "nebra" } })

vim.lsp.config.nebra = {
  cmd = { "nebra", "lps" },
  filetypes = { "nebra" },
  root_markers = { "nebra.toml", ".git" },
}

vim.lsp.enable("nebra")
```

### Helix

```toml title="languages.toml"
[[language]]
name = "nebra"
scope = "source.nebra"
file-types = ["neb"]
roots = ["nebra.toml"]
language-servers = ["nebra-lps"]

[language-server.nebra-lps]
command = "nebra"
args = ["lps"]
```

### Sublime Text (LSP package)

```json title="LSP.sublime-settings"
{
  "clients": {
    "nebra": {
      "enabled": true,
      "command": ["nebra", "lps"],
      "selector": "source.nebra"
    }
  }
}
```

## Troubleshooting

**Nothing happens when I open a `.neb` file.** Check that `nebra version` works in the same shell your
editor inherits. GUI editors launched from a desktop environment sometimes do not see a `PATH` that
was set in your shell profile. Setting `nebra.serverPath` to an absolute path sidesteps this.

**Types resolve inside a file but not across files.** The server resolves imports relative to
`nebra.toml`, so open the project root as your workspace folder rather than a single file or a
subdirectory.

**Diagnostics look stale.** The server reanalyses on change. If it gets stuck, reload the window and
report it with `nebra.trace.server` set to `"verbose"`.
