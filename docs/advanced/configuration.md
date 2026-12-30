---
sidebar_position: 1
title: "Configuration (`nebra.toml`)"
description: "Every nebra.toml key and section: metadata, dependencies, codegen, rules, stdlib, scripts, sides and reflection."
---

# Configuration (`nebra.toml`)

Every Nebra project lives next to a `nebra.toml` file. It declares metadata
(name, version, target Lua dialect), tells the compiler where source lives,
selects language rules, lists dependencies, and tunes the package manager and
test runner. The file is plain TOML and is loaded by the CLI on every
command that needs project context (`build`, `run`, `test`, `install`,
`docs`, `compile`).

The CLI walks the current directory and its ancestors looking for `nebra.toml`
- you can run a Nebra command from anywhere inside the project tree. Paths in
the file are relative to its directory. A minimal config:

```toml
name = "my-project"
version = "0.1.0"
target = "5.4"
```

Everything else is optional. Defaults below.

A key or section Nebra does not know is ignored with a warning that names its line and, when it
looks like a typing mistake, the key that was probably meant. A value that makes no sense, such as
`preset = "striict"` or an unknown name in `[sides]`, is an error that stops the build.

## Top-level keys

### `name` (string, optional)

Project name. Used as the package name when this project is consumed as a
dependency (see [Package Manager](../toolchain/package-manager.md)) and appears in
generated documentation.

### `version` (string, optional)

Project version. Free-form - the package manager treats values as
opaque tags unless they look like semver, in which case `^1.2` /`~1.2.3`
range matchers work.

### `target` (string, default `"5.4"`)

Lua dialect the compiler emits. Recognised values: `"5.1"`, `"5.2"`,
`"5.3"`, `"5.4"`, `"jit"` (or `"luajit"`). Any other value is an error that stops the build, as is
anything else in `nebra.toml` that cannot be read. The target gates which built-in operators and
library calls the codegen pass is allowed to use (e.g. integer division
`//` requires 5.3+).

### `entry` (string, optional)

Entry-point Nebra file for `nebra run` / `nebra compile`, relative to
`source`: `"main.neb"` stands for `src/main.neb`. When omitted, both
start `main`, `index` or `init`, whichever they find first, or the only file
of the project. `nebra build` warns about an entry that does not exist.

### `output` (string, default `"out"`)

Directory the transpiled Lua files are written to (relative to the project
root). `nebra build` removes what earlier builds of the project wrote here and
the new one does not, such as the Lua of a deleted source file, unless
`--no-clean` is passed.

Everything else stays: files you put here yourself or changed after the build, other
projects, and what `[scripts]` create. The first build into a directory that
holds such files names them in a warning, as they may also be left from a version of
Nebra that kept no record of what it wrote. Only a file with the same name as one
of the build is replaced.

The record is kept in `.nebra/` in the project root, which git ignores by itself.
Without it, for example after a fresh checkout, nothing is removed.

Some directories are never cleared: the project root, one outside the project, a symbolic
link, one in `nebra_modules/` or `.git/`, and one that holds something the project needs,
such as sources, a `nebra.toml`, installed packages, tests, or what `[assets]`, `globals`,
`annotations`, `code.libs` and `extends` name. A warning names the files of earlier builds
that are left there.

### `source` (string, default `"src"`)

Root directory the compiler scans for `.neb` sources. Files are imported
relative to this directory. Links to directories are not followed, and a directory
that cannot be read is an error.

### `extends` (list of string, optional)

Other `nebra.toml` files whose settings are the baseline for this one. Paths
are relative to the file that lists them. Useful for sharing a base config
across multiple projects in a monorepo:

```toml
extends = ["../shared/nebra.base.toml"]
```

- **Single values** come from this file when it sets them, even when it sets
  them to their default. Otherwise the first file in the list that sets them
  wins, together with the files it extends itself. This goes for the keys in
  sections as well.
- **Lists** such as `globals`, `code.auto_imports` or the commands in
  `[scripts]` are joined: those of the extended files first, then the own ones.
- **Tables** such as `[sides]`, `[assets]` and the dependencies are joined by
  entry. This file wins where both have the same one.
- **Relative paths** in `globals`, `annotations`, `[assets]`, `code.libs` and
  `file:` dependencies of an extended file mean the project's own files. When
  the project has none at that path, they mean the files next to the extended
  file, so a shared config can bring its own declarations. `source`, `output`
  and `entry` always belong to the project.

A file that is missing or cannot be read, and files that extend each other in
a circle, are errors that stop the build. A file reached on several ways counts
once.

### `preset` (string, optional)

Loads a named rule preset on top of `extends`. Built-in presets:

- `"strict"` - enables every code-quality rule: `rules.strict_nil`,
  `rules.immutable_default`, and `rules.exhaustive_match = "explicit"`.
  Also disables `rules.allow_any`. Equivalent to opting into all
  type-safety nets at once.
- `"relaxed"` - the default. Plain Lua plus types - no
  rule-level enforcement.

A rule that is set in `[rules]`, in this file or in one it extends, wins over
the preset. This file's `preset` replaces that of an extended file.

### `minify` (bool, default `false`)

Strip the whitespace and comments Lua does not need from the generated Lua, on
every target. Mainly useful when shipping to environments that load source at
runtime. Every statement keeps a line of its own, which costs nothing compared
with a blank, so positions in errors and source maps stay exact. Text in strings
is not touched, and neither are Lua files that [`assets`](#assets-table-optional)
copies.

### `generate_docs` (bool, default `false`)

When `true`, `nebra build` also writes what `nebra docs` does, as Markdown and
HTML, to `docs/` in the output directory. See
[Doc Comments](../toolchain/doc-comments.md) and [CLI Reference](../toolchain/cli.md).

### `generate_declarations` (bool, default `true`)

When `true`, `nebra build` also writes one `.d.neb` declaration file into the
output directory. It describes everything the project exports, so projects that
use it can be type-checked without its sources. See
[declaration files](../language/declarations.md#auto-generation) for its name and
content.

A `<name>.d.neb` written by hand that lies where the generated file goes, as
is possible with `output = "."`, is never replaced: the build fails and asks
for another name.

### `source_maps` (bool, default `false`)

Writes a `.lua.map` next to every generated file, so a host embedding Lua can
translate a position in a traceback back to the `.neb` source:

```json
{ "version": 1, "file": "main.lua", "source": "../src/main.neb", "lines": [0, 0, 3, 3, 5] }
```

`source` is relative to the map. The entry at index `n` of `lines` is the source
line of generated line `n + 1`, and 0 for a line that comes from no source, such
as a helper at the top of the file.

`nebra run` and `nebra test` report `.neb` positions in their errors without
this option.

### `globals` (list of string, default `[]`)

Extra directories or single files that are scanned for `.d.neb` files at
build time. The found declarations are loaded into the global type
universe - useful when you want to type external Lua APIs that ship
with the project (game-engine globals, framework macros, etc.).

```toml
globals = ["types", "vendor/lua-engine.d.neb"]
```

Directories are scanned recursively. Files must already end in `.d.neb`. An
entry that does not exist, or a file that ends in something else, is reported
with a warning.

### `annotations` (list of string, default `[]`)

Directories or single `.neb` files that contain user-defined annotation
plugins. See [Annotations](./annotations.md) for the plugin format. These files run
inside of the compiler: they are no sources of the project, also when they lie below
[`source`](#source-string-default-src), and get no Lua in the output.

### `types_only` (bool, default `false`)

Marks the project as a *types-only* package - it ships only
`.d.neb` declarations and has no runnable source. `nebra build` only checks
the declarations, `nebra docs` documents them, and `nebra test` and
`nebra watch` have nothing to do. `nebra run` and `nebra compile` fail, as
there is no code to run. Use this for type-shim packages (the moral equivalent of TypeScript's `@types/*`).

### `runtime_global` (string, optional)

The global this package is reachable as at runtime, for runtimes where one package cannot load the files of another, such as nanos world. The package's root module, `init.neb` in its source directory, sets the global from its exports, and a project that depends on the package reads it instead of loading files:

```nebra
import { Model, Collection } from "nanos-orm"   -- local _mod0 = NanosORM or error(...)
```

The value is a name, or names joined by dots such as `"MyStudio.Orm"`, whose tables are created when they are missing. `_G` is an error, and the name of a library of Lua, such as `string`, a warning. The build warns when the package has no `init.neb` in its source directory or when that exports no value, as the global would never be set.

Values can only be imported from the package itself, since the global holds its root module; `import type` still reaches any module of the package. See [Packages loaded through a global](../language/modules.md#packages-loaded-through-a-global).

### `runtime_export` (string, default `"_G[%name] = %value"`)

How the root module sets `runtime_global`. `%name` stands for the quoted global name and `%value`, which has to be there, for the exports. It has to be a statement, or several, that Lua can read. nanos world packages use `"Package.Export(%name, %value)"`.

### `assets` (table, optional)

Files copied verbatim into the output directory. Keys are paths relative
to the project root; values are paths relative to the output root.

```toml
[assets]
"assets/icon.png" = "icon.png"
"vendor/runtime.lua" = "runtime/runtime.lua"
"LICENSE" = "legal/"           # into the directory, under its own name
"ui/dist" = "ui"               # a directory with everything in it
```

A target that ends in `/` is a directory the file is put into. `nebra build`
and `nebra compile` fail when an asset does not exist or cannot be read, its
target lies outside of the output directory, or it would write a file that the
build or another asset writes too, such as the Lua, the declarations or the pages
of [`generate_docs`](#generate_docs-bool-default-false). With an output directory
that holds more, as `output = "."` does, they also fail for an asset that would
replace `nebra.toml`, `nebra.lock`, a source, an installed package or another
asset. A `.neb` file an asset copied there is no source of the project.
Directories can share a target as long as their files do not.
`run`, `test` and `watch` warn about such an asset, leave it out and go on.
Links in a directory are followed, except those that lead back to a directory
they are in.

## Dependencies

Three independent dictionaries, all keyed by package name. Values can be a
plain specifier string or an inline table with the same fields used by
`nebra add`.

```toml
[dependencies]
nanos-world-types = "github:nebra-lang/nanos-world-types@v1.2"
inspect = "github:kikito/inspect.lua"

[dev_dependencies]
luaunit = { git = "https://github.com/bluebird75/luaunit", tag = "v3.4" }

[peer_dependencies]
some-engine-runtime = "^1.0"
```

| Section | Installed when... |
|---|---|
| `[dependencies]` | always (production) |
| `[dev_dependencies]` | running locally / in CI (filtered out of published packages) |
| `[peer_dependencies]` | expected to be supplied by the consumer; checked but not auto-installed |

See [Package Manager](../toolchain/package-manager.md) for the full specifier
grammar.

## `[code]` - codegen tweaks

```toml
[code]
index_base = 0                 # default 0
concat_operator = "+"          # default "+"
string_interpolation = true    # default true
alt_boolean_operators = true   # default true
semicolons = "optional"        # default "optional"
import_statement = "require(%s)"  # default "require(%s)"
import_extension = ""          # default ""
import_path = "root"           # default "root"
strip_unused = true            # default true
libs = []                      # default []
auto_imports = []              # default []
auto_imports_emit = true       # default true
```

- **`index_base`** - what `array[0]` translates to. `0` rewrites
  every index expression to `array[expr + 1]` at codegen time so Nebra looks
  zero-indexed while the emitted Lua stays valid. Set to `1` if you want
  Nebra to inherit Lua's quirky one-based indexing. Other values are errors.
- **`concat_operator`** - symbol that becomes the string-concat
  operator in addition to `..`. The default `"+"` lets you write
  `"hello " + name` like JavaScript. One of `+`, `-`, `*`, `/`, `//`,
  `%` and `^`, or `..` for no additional operator. It keeps its meaning
  for numbers.
- **`string_interpolation`** - enables `` `hello {name}` ``
  template-literal syntax. Lowers to `"hello " .. tostring(name)`.
- **`alt_boolean_operators`** - allow `&&`, `||`, `!`, `!=` in
  addition to `and`, `or`, `not`, `~=`. Disable when you want to enforce
  Lua-only syntax for style consistency. The Lua-style forms are
  always accepted regardless of this setting.
- **`semicolons`** - `"optional"` (default), `"required"`, or
  `"forbidden"`. Controls whether the generated Lua allows / requires / rejects
  trailing `;` on statements.
- **`import_statement`** - pattern emitted for every Nebra `import`.
  `%s` is replaced with the **quoted** module path string. Override to
  integrate with a custom module loader (e.g. `"__require(%s)"` or
  `'Package.Require(%s)'`). It can be any expression that gives the
  module: one that is no plain call, such as `'MODULES[%s]'`, is stored
  in a local first. Text that Lua does not read as an expression, such as
  `"local x = require(%s)"`, is an error. A statement beginning with `require` gets a
  warning for a module with a dot in its path, as Lua reads the dot as a
  directory separator and does not find it.
- **`import_extension`** - suffix appended to every import path
  before it lands in the `%s` substitution. Nebra *always* strips a
  trailing `.neb` from the source path first - that extension is never
  meaningful in the lowered Lua. Set this to `".lua"` for runtimes whose
  loader requires it (e.g. nanos-world: `Package.Require("Foo.lua")`). Lua's
  own `require` adds the extension itself, so the two together are a warning,
  as is a value without the dot.
  The path of an `init.neb` ends in `init` then, as in
  `lib/sub/init.lua`, since it has to name the file.
  Default empty.
- **`import_path`** - how imports of the project's own modules are
  written.
  - `"root"` writes the module's path from the output root, such as
    `Server/types/Calendar`, so every importer names a module the same way
    and `require` finds it with the output root in `package.path`.
  - `"package"` puts the [`name`](#name-string-optional) of the project in front, such
    as `my-lib/types/Calendar`. A library of several modules needs it:
    its Lua lies in `nebra_modules/my-lib/` of the projects using it. Set
    `name` to what the package is installed as, with the scope if it has
    one. `nebra run`, `nebra test` and `nebra compile` know the name in the
    library itself, too.
  - `"relative"` keeps the path as the source writes it, such as
    `../types/Calendar`, for a loader that resolves a path against the file
    asking for it. Lua's own `require` does not.

  Modules of packages and those declared with `declare module` always keep
  the path as written.

  `import_statement`, `import_extension` and
  [`runtime_export`](#runtime_export-string-default-_gname--value) are for the host your code
  is built for. What Nebra runs itself, with `nebra run`, `nebra test`,
  `nebra compile` and the REPL, loads its modules with `require` whatever
  they say, so a project for nanos world can have tests.
- **`strip_unused`** - leave out local functions nothing calls, local
  variables nothing reads and imported names nothing uses. A variable
  stays if its value runs code, such as a call, and an import still
  loads its module. A declaration with an annotation stays. So do those
  at the top level of a file when code of the project, or of a package it
  uses as sources, can find them with [`reflect`](./reflection.md), which it
  does with [`mode = "all"`](#reflection---runtime-type-metadata). A package
  that comes as Lua with declarations is not looked at.
  On by default; turn it off for friendlier debug output.
- **`libs`** - more directories imports are looked up in, after the
  importing file's directory, `source` and `nebra_modules/`. Their
  modules only give types, they are not copied to the output.
- **`auto_imports`** - modules every file imports without writing it,
  such as `["Shared/Index", "util/Log"]`. Each is a namespace import
  named after the last part of its path, or the part before when the
  last one is `Index` or `init`: here `Shared` and `Log`.
  - The paths start at the source directory, so a name means the same
    module in every file, whatever lies next to that file.
  - A file that declares the name itself, or imports something under
    it, keeps its own.
  - The modules named here do not import each other this way, and
    neither do the modules they load through their own imports, since
    these would load each other in a circle. Write the import there; one
    [inside of a function](../language/modules.md#import-inside-of-a-function)
    may even name a module of this list.
  - A module that does not exist is an error, and so are two modules
    with the same name. The same module written twice counts once.
- **`auto_imports_emit`** - set to `false` when the host loads those
  modules itself. The names are known to the compiler then, in the
  modules named above and those they need as well, but no import is
  written to the Lua. Mangling leaves these names alone.

## `[mangle]` - symbol name mangling

```toml
[mangle]
enabled = false               # default false
mangle_locals = true          # default true: locals, loop variables, classes and enums inside of functions and blocks
mangle_params = true          # default true: parameters
mangle_top_level = false      # default false: the locals, classes, enums and imports of a file
keep_function_names = true    # default true: functions keep their names, wherever they are declared
```

Mangling rewrites the names of variables to short tokens (`a`, `b`, `c`, ...) to
shrink the output. Building the same sources again gives the same names. The
other settings of the section only matter when `enabled` is `true`, and
[`minify`](#minify-bool-default-false) works with and without mangling.

What other code can see keeps its name whatever the settings say: exports,
members of classes and tables, global functions, and everything that is
declared with `declare`. With `keep_function_names = false`, local functions
lose the names they have in stack traces and error messages.

## `[rules]` - type-safety knobs

```toml
[rules]
allow_any = true              # default true
strict_nil = false            # default false
immutable_default = false     # default false
deep_freeze = false           # default false
exhaustive_match = "none"     # default "none"
```

- **`allow_any`** - if `false`, `any` is rejected as a type
  annotation, and so are locals, parameters, class fields and results of functions
  whose type would be `any` because nothing tells it. Forces the
  codebase to spell out every type. Declaration files, installed
  packages and annotation files may still use `any`, and so may a local
  named `_`. `table`, a table with anything in it, is allowed. Most projects keep this `true` and use type narrowing
  where it matters.
- **`strict_nil`** - assigning `nil` to a non-`?` variable is an
  error. See [Nilability](../language/nilability.md).
- **`immutable_default`** - `local x = ...`, loop variables and imported
  names cannot be assigned to; spell `local mut x = ...` to allow it. See
  [Mutability](../language/variables.md#mutability).
- **`deep_freeze`** - extends immutability to the tables held by immutable
  locals and loop variables, also where another module imports the local: the
  compiler reports assignments through them, and a table literal held by such
  a local rejects new keys at runtime through a `__newindex` metatable
  trap. Existing fields and nested tables are not protected at runtime. See
  [Deep Freeze](../language/variables.md#deep-freeze).
- **`exhaustive_match`** - whether a `match`, or an `if` chain with at
  least one `elseif`, has to handle every case of the enum, union, boolean
  or literal type it tests. See
  [Exhaustive Matching](../language/pattern-matching.md#exhaustive-matching).
    - `"none"` - no check (default)
    - `"relaxed"` - a missing case is an error unless a wildcard or an
      `else` branch catches the rest
    - `"explicit"` - every case must have its own branch; a wildcard or
      `else` is allowed but doesn't satisfy the check

## `[stdlib]` - embedded Lua declarations

```toml
[stdlib]
enabled = true                          # default true
disabled = ["string.dump", "io"]        # default []
```

The Nebra compiler ships with `.d.neb` declarations for the Lua standard
library so you get types on `print`, `string.format`, `math.pi`, etc.
out of the box.

- **`enabled = false`** - suppress all declarations of Lua's own library.
  Use this when targeting a sandboxed runtime that doesn't expose any
  standard Lua globals. You'll need to provide your own globals via
  `globals = [...]`.
- **`disabled`** - surgically remove individual entries. Names
  accept two forms:
    - bare name (`"math"`, `"print"`) - removes the whole package
      or top-level binding
    - dotted name (`"string.dump"`, `"math.pi"`) - removes a
      single member of a package

The libraries of the embedded runtime, such as `json`, `fs`, `http` and
`console`, can be named as well. `enabled = false` does not remove them.

A name the standard library does not have is reported with a warning.

Useful when your target sandbox forbids specific Lua features (e.g.
`string.dump`, `io.popen`, `os.execute`).

## `[scripts]` - lifecycle hooks

```toml
[scripts]
pre_build = ["echo building...", "node scripts/gen-types.js"]
post_build = []
pre_install = []
post_install = []
```

Lists of shell commands run at specific points:

- **`pre_build`** / **`post_build`** - run before / after every
  `nebra build`.
- **`pre_install`** / **`post_install`** - run by `nebra install` for
  *this* package when consumed as a dependency. **Off by default;**
  opt-in via `nebra install --allow-scripts` to protect against malicious
  packages.

The build scripts run in the project root, the install scripts in the
[directory of their package](../toolchain/package-manager.md#lifecycle-scripts),
all with the environment of `nebra`. Each is
handed to the shell as it is written: `sh`, or `cmd` on Windows.
Non-zero exit aborts the operation.

## `[install]` - package manager knobs

```toml
[install]
linker = "auto"                # default "auto"
allow_scripts = false          # default false
```

- **`linker`** - how `nebra install` materialises packages from the
  global store into `nebra_modules/`:
    - `"auto"` - symlink on Unix, junction on Windows (default)
    - `"symlink"` - force POSIX symlink
    - `"junction"` - force Windows directory junction
    - `"copy"` - physical copy (slower; useful when the consuming
      tool can't follow links)

  A package from git whose install scripts run is always copied, so
  they change nothing in the store.
- **`allow_scripts`** - project-level opt-in equivalent to the
  CLI flag. When `true`, lifecycle hooks declared in dependencies'
  `[scripts]` blocks are allowed to run during `nebra install`.

## `[test]` - test runner

```toml
[test]
dirs = ["tests", "test"]               # default ["tests", "test"]
patterns = ["_test.neb", ".test.neb"]  # default
quiet = false                           # default false
```

- **`dirs`** - directories scanned recursively for test files.
  Test files anywhere inside these directories are picked up regardless
  of their filename suffix. The configured `source` directory is *always*
  scanned in addition to this list.
- **`patterns`** - filename suffixes that mark a file as a test
  when it lives outside the test directories. Matching is
  case-insensitive.
- **`quiet`** - leave out the tests that pass or are skipped, and print
  only what failed and the final summary. Default is verbose; switch on
  in CI to keep log noise down.

See [Testing](../toolchain/testing.md) for how the runner discovers and executes
tests.

## `[sides]` - client / server / shared scoping

```toml
[sides]
"src/Client/**" = ["client", "shared"]
"src/Server/**" = ["server", "shared"]
"src/Shared/**" = ["shared"]
```

Glob-to-side-list mapping that enforces multiplayer-sandbox execution-side
scoping for declarations annotated with `@side(...)`. Keys are glob
patterns (`*`, `**`, `?`) relative to the project root; values list the
side bits files matching that glob are allowed to reach.

A name other than `client`, `server`, `shared` and `all` is an error.

Files outside any glob inherit `Side.All` (= reachable from anywhere) so
the feature is opt-in per project - just adding `[sides]` doesn't
silently restrict anything until you start emitting `@side` annotations.

See [Sides](./sides.md) for the full mental model and annotation syntax.

## `[reflection]` - runtime type metadata

```toml
[reflection]
mode = "all"        # "all" (default) | "annotated" | "none"
```

Controls how much runtime reflection metadata the compiler emits into the output
(the global `_G.__nebra_reflect` registry read by the `reflect` library).

| `mode` | Emits |
| --- | --- |
| `all` | Descriptors for every class, interface, enum, top-level function and variable. **Default.** |
| `annotated` | Only declarations marked `@reflectable`. |
| `none` | Nothing. `reflect` queries find nothing. |

`all` is the default; `annotated` and `none` are opt-in size/overhead
optimizations. See [Reflection](./reflection.md) for the full API.

## Full example

```toml
name = "my-game"
version = "0.3.1"
target = "5.4"
entry = "init.neb"
output = "build"
source = "src"
preset = "relaxed"
globals = ["types"]
annotations = ["annotations"]

[dependencies]
inspect = "github:kikito/inspect.lua@v3"
nanos-world-types = "github:nebra-lang/nanos-world-types@v1"

[dev_dependencies]
luaunit = "github:bluebird75/luaunit@v3.4"

[code]
index_base = 0
string_interpolation = true
strip_unused = true

[rules]
strict_nil = true
immutable_default = false
exhaustive_match = "relaxed"

[stdlib]
disabled = ["string.dump", "io.popen", "os.execute"]

[scripts]
pre_build = ["node scripts/sync-engine-types.js"]

[test]
dirs = ["tests"]
quiet = false

[sides]
"src/Client/**" = ["client", "shared"]
"src/Server/**" = ["server", "shared"]
"src/Shared/**" = ["shared"]

[assets]
"assets/icon.png" = "icon.png"
```
