---
sidebar_position: 1
title: "CLI Reference"
description: "Every nebra command and flag: build, watch, run, init, create, install, docs, test, compile, repl and lps."
---

# CLI Reference

The `nebra` binary is the only tool you need: compiler, runner, REPL, test runner, package manager, language server, docs generator, and standalone-binary bundler - all behind subcommands.

```
nebra <command> [args]
```

Run `nebra help` for a one-screen summary, and `nebra <command> --help` (or `-h`) for the arguments and flags of one command. The sections below are the complete reference.

Commands that work on a project find it from anywhere inside of it: they look for `nebra.toml` in the current directory and then in the directories above. Paths you type stay relative to where you are, everything the project configures is relative to its `nebra.toml`. A flag or argument a command does not know is an error, and so is an empty one, as a script passes when a variable is not set. Two commands take more than they know: what follows the files of [`nebra run`](#nebra-run-files-arguments) is for your program, and [`nebra lps`](#nebra-lps) ignores flags that editors add.

---

## `nebra init`

Scaffolds a new Nebra project in the current directory. Creates:

- `nebra.toml` with sensible defaults (`target = "5.4"`, `source = "src"`, `output = "out"`)
- `src/` and `out/` directories
- `.gitignore` with `out/` and `nebra_modules/` pre-listed

Refuses to overwrite an existing `nebra.toml`. When one of the files or directories cannot be created, none of them is left behind.

```bash
mkdir my-app && cd my-app
nebra init
```

---

## `nebra create <spec> [dir]`

Scaffolds a project from a template. The spec can be:

- A git URL: `https://github.com/owner/template.git`, `git@github.com:owner/template.git`
- A GitHub shortcut: `gh:owner/template`, `github:owner/template@v1`
- A direct URL to a `setup.neb` file that handles prompting and file generation
- A local `setup.neb` or `setup.lua`, such as one you are writing, run as a downloaded one would be
- A local template directory, copied or set up through its own `setup.neb` / `setup.lua`. A copy leaves out `.git`, `.nebra`, `nebra_modules` and the `out` at the root of the template

A `setup.neb` can import modules that lie next to it.

The directory, by default named after the template, has to be new or empty. It is so again, and directories created above it are gone, when the project is not finished: when the template cannot be fetched, the setup script fails or calls `os.exit` with an error code, or you press Ctrl+C.

| Flag           | Description                                              |
|----------------|----------------------------------------------------------|
| `--skip-setup` | Clone the template but don't run its `setup.neb`         |
| `--offline`    | Use only the cached registry and template; don't fetch from the network |
| `--no-cache`   | Read the registry index again instead of using the cached one |

```bash
nebra create gh:DasDarki/nebra-app-template my-game
nebra create https://example.com/setup.neb
nebra create ../my-templates/setup.lua my-game
```

---

## `nebra build [files...]`

Compiles the project (no args) or specific `.neb` files (with args).

**Project mode** - reads `nebra.toml`, scans `<source>/**/*.neb`, writes `<output>/**/*.lua`. The configured `entry`, `target`, code section, mangle section, and rules section all apply.

**File mode** - compiles the given files and the modules they import with the settings of the project they belong to: the nearest `nebra.toml` at or above the directory the files share, or the one you name. Output lands in that project's `<output>` dir, laid out as in a build of the project. Files that belong to no project are compiled with the defaults into `out/` of the current directory. File mode runs no `[scripts]`, keeps the files of earlier builds and writes no `.d.neb` for a project, because it only sees a part of it.

A file that does not exist, a configuration, file or directory that cannot be read, and an [asset](../advanced/configuration.md#assets-table-optional) that is missing are errors. Nothing is written then, and the output of earlier builds stays.

```bash
nebra build                          # project mode
nebra build src/foo.neb src/bar.neb  # file mode
nebra build nebra.toml src/main.neb    # explicit config
nebra build --no-clean               # keep the output of earlier builds that is not written again
```

Pre/post-build scripts from `[scripts]` run before/after the compilation of a project.

A build removes what an earlier one wrote and it does not write itself, such as the Lua of a deleted
source file. It never removes a file somebody else put into the [output directory](../advanced/configuration.md#output-string-default-out).

---

## `nebra watch`

Watches `<source>/` recursively and recompiles the whole project whenever a `*.neb` file
or `nebra.toml` is created, changed, deleted, or renamed. File-system events are debounced so a burst of
saves triggers a single rebuild. A directory moved or unpacked into the sources counts as well.
Compile errors are printed and the watcher keeps running; press `Ctrl+C` (or send `SIGTERM`) to stop.

When a source file is deleted or renamed, the next successful rebuild removes the output it had.
Everything else in the output directory stays, also what a build script wrote there.

Unlike `nebra build`, the watch loop does **not** run `[scripts]` pre/post-build hooks - it
only recompiles, so side-effecting hooks don't fire on every save. Each rebuild reloads
`nebra.toml` and the files it extends, so changes to the source and output directory or compiler
options are picked up live.

The source directory and `nebra.toml` may disappear and come back, as they do when you check out
another branch. The watcher waits for them, and the output of the last build stays until then.

```bash
nebra watch                  # rebuild on every change
nebra watch --debounce 150   # shorten the debounce window (ms, default 300)
```

---

## `nebra run [files...] [arguments...]`

Compiles **and** executes via the embedded Lua 5.4 interpreter (KeraLua). State on the target machine is irrelevant - the binary brings its own Lua. For an older `target` it [adds the functions](../getting-started/lua-targets.md#running-code-for-an-older-target) that version has and Lua 5.4 lacks, such as `unpack`.

Same file vs project mode as `nebra build`. In project mode the program is the project's `entry`; in file mode it is the file you name, or the one called `main.neb`, `index.neb` or `init.neb` when you name several.

`.neb` files and a `nebra.toml` at the beginning say what to run. From the first other argument on, everything is for your program, also a `--help` or the name of another `.neb` file. Put a `--` in front when its first argument is such a name, `--help` or empty. The program finds them in the global `arg`, a `string[]` that is empty without arguments. Its first element is `arg[0]`, or `arg[1]` with `index_base = 1`.

The program runs in the directory you start `nebra run` in, so relative paths in its arguments mean what you expect.

Input you pipe in is read line by line and each line once, whether the program asks for it with `io.read`, `io.lines` or a prompt of the global `console` such as `console.input`. The same holds under `nebra test`, in the REPL and in a compiled binary.

A request of the global `http` may take 60 seconds as a whole, from the connection to the last byte of the response, or as long as its option `timeout` says. `http.download` has no limit for the whole file: it goes on while the server sends something, however slowly, and fails once nothing has arrived for 60 seconds.

```bash
nebra run                       # project mode, entry from nebra.toml
nebra run --verbose foo bar     # the project, with three arguments
nebra run -- notes.neb          # the project, with the name of a file as its argument

nebra run src/script.neb        # one-off file
nebra run src/script.neb foo    # the same with an argument
```

The `package.path` is augmented with the compiled output dir and `nebra_modules/`, so cross-module requires Just Work. Exit code mirrors the Lua chunk's success, or is the one given to `os.exit`.

An error that ends the program is printed with its position in the `.neb` source. An error object is printed as its `__tostring` says, else by its field `message`, else by what it is, as in `(error object is a table value)`. The same holds for `nebra test`, the REPL and a compiled binary.

In project mode the output is written to `output` like a build does it, but nothing is removed there and no `[scripts]` run. A file that an earlier build left there is never taken for the program. A project with an [`import_statement`, `import_extension`](../advanced/configuration.md#code---codegen-tweaks) or `runtime_export` for a host of its own is run from a temporary directory instead, with plain `require`, and `output` stays as the last build left it.

---

## `nebra test [files...] [filter]`

Discovers and runs unit / integration tests.

**Discovery**: a file is a test iff
- It lives under any directory listed in `[test].dirs` (default: `tests/`, `test/`), recursively; or
- Its filename ends with one of `[test].patterns` (default: `_test.neb`, `.test.neb`).

A directory with its own `nebra.toml` inside a test directory is a separate project and is skipped, and directory links, hidden directories and `nebra_modules/` are never entered.

Every argument that is an existing `.neb` file is run on its own, without looking for others, wherever it lives. The rest of the project is compiled along with it.

The optional `[filter]` argument matches against the full test name (substring; case-sensitive). Only matching tests run; the others are left out silently. A filter that matches nothing is a failure.

| Flag             | Description                                  |
|------------------|----------------------------------------------|
| `--quiet`, `-q`  | Print only the summary and what failed       |

```bash
nebra test                  # run every discovered test
nebra test "match"          # only tests whose name contains "match"
nebra test tests/math_test.neb              # only the tests of this file
nebra test tests/math_test.neb "addition"   # those of them whose name contains "addition"
nebra test --quiet
```

Exit code is 0 on all-pass, 1 on any failure or compile error and when there was no test to run. See [Testing](./testing.md) for the assertion API and `describe`/`test` semantics.

---

## `nebra repl`

Starts an interactive Nebra session.

```text
nebra> 2 + 2
4
nebra> function greet(n: string): string
...>     return "hi " .. n
...> end
nebra> greet("world")
hi world
```

The session persists across inputs: globals, `function`s, classes, enums, interfaces and extensions survive. A `local` and an `import` last for one input; use `name = ...` without `local` to get a global. In a project, its modules and packages can be imported.

REPL commands (start with `:`):

| Command          | Effect                                        |
|------------------|-----------------------------------------------|
| `:help`, `:h`    | Show inline help                              |
| `:quit`, `:q`    | Exit (also `Ctrl+D`)                         |
| `:clear`         | Clear the screen                              |
| `:reset`         | Drop everything defined so far, or an unfinished input |
| `:load <path>`   | Run a `.neb` file in the session              |

Multi-line input is detected automatically - the REPL keeps prompting (`...>`) until every block, bracket and string is closed. See [REPL](./repl.md) for details.

---

## `nebra compile`

Bundles the project into a **single self-contained native executable**. Embeds all compiled Lua, the Lua 5.4 interpreter, and the Nebra stdlib bindings. The result runs on a machine with no Lua and no .NET.

| Flag             | Default                              | Description                                              |
|------------------|--------------------------------------|----------------------------------------------------------|
| `--out <path>`   | `./<name>` (`.exe` on Windows)       | Output binary path; its directory is created             |
| `--name <s>`     | `config.Name` or entry basename       | Application name (also the AssemblyName)                 |
| `--target <rid>` | this machine                         | .NET RID, e.g. `linux-arm64`, `win-x64`, `osx-arm64`     |
| `--aot`          | off                                  | Use Native AOT (experimental - smaller binary, faster start; needs clang/lld on Linux, MSVC on Windows, and the native Lua library next to the binary) |
| `--keep-build`   | off                                  | Keep the temporary directory, also after a failure        |

Bundle process (5 steps, all logged to stdout):

1. Compile the project (same pipeline as `nebra build`).
2. Scan `nebra_modules/` for native libraries (`.so`, `.dylib`, `.dll`) - fail if any are found (current Nebra can't ship them inside the binary).
3. Generate a temporary .NET project that references `Nebra.Runtime.dll` (the embedded Lua wrapper) and embeds every compiled `.lua` plus every `.lua` from `nebra_modules/`.
4. Run `dotnet publish -c Release -r <rid>` with single-file self-contained settings.
5. Copy the published binary to `--out`.

```bash
nebra compile                    # → ./my-app (~70 MB)
nebra compile --out dist/server  # custom path
nebra compile --aot              # smaller binary (~8 MB), needs native toolchain
```

See [Standalone Binaries](./native-binaries.md) for tuning and troubleshooting.

---

## `nebra docs`

Generates documentation for the project's exported APIs from inline doc comments.

| Flag             | Default | Description                                          |
|------------------|---------|------------------------------------------------------|
| `--out <dir>`    | `docs`  | Output directory for generated files                 |
| `--no-html`      | off     | Skip the HTML site, keep only Markdown               |
| `--no-md`        | off     | Skip Markdown, keep only the HTML site               |

The generator reads LuaCATS-style triple-dash comments (`--- summary`, `---@param`, `---@return`) on exported declarations and produces an index and one page per module, as Markdown in the output directory and as an HTML site in its `html/` directory. A project with errors is not documented; the exit code is 1 then. See [Doc Comments](./doc-comments.md) for the comment syntax.

```bash
nebra docs                       # → docs/index.md + docs/html/index.html
nebra docs --out public/api      # custom dir
nebra docs --no-html             # plain Markdown only
```

---

## `nebra install`

Installs declared dependencies from `nebra.toml` into `nebra_modules/`. What [`nebra.lock`](./package-manager.md#the-lockfile-nebralock) pins stays at its commit, everything else is resolved from git and added to it. `nebra_modules/` is added to the `.gitignore` of the project unless it is listed there, by every command that installs packages.

| Flag                                        | Description                                                |
|---------------------------------------------|------------------------------------------------------------|
| `--frozen`                                  | Install exactly what `nebra.lock` pins; an error when it is missing, broken or out of date |
| `--offline`                                 | Only use the store and the local caches; never fetch       |
| `--no-dev`, `--production`                  | Skip `[dev_dependencies]`                                  |
| `--no-cache`                                | Bypass the registry cache for alias resolution             |
| `--allow-scripts`                           | Allow `pre_install` / `post_install` of the packages to run |
| `--allow-scripts=pkg1,pkg2`                 | Allow scripts only for the named packages                  |

```bash
nebra install                              # install everything
nebra install --frozen --no-dev            # CI mode
nebra install --allow-scripts=lua-protobuf  # allow specific package's scripts
```

---

## `nebra add <spec>`

Adds a dependency to `nebra.toml` (preserving formatting + comments via TOML round-trip) and installs it.

Spec formats:

- `@scope/name[@range]` (package registry): `@nebra-lang/nanos-world@^1`
- `name[@range]`: an unscoped name the registry still knows, such as `nanos-world`
- `github:owner/repo[@ref]`: `github:DasDarki/nebra-strings@v1.2.0`
- `gh:owner/repo[@ref]`: shorthand for the above
- `https://...` or `git@host:owner/repo.git`: any git URL, optional `#ref` suffix
- `file:../local-path`: link a local checkout

| Flag                                        | Description                                                |
|---------------------------------------------|------------------------------------------------------------|
| `--dev`                                     | Add to `[dev_dependencies]` instead of `[dependencies]`    |
| `--peer`                                    | Add to `[peer_dependencies]`                               |
| `--no-cache`                                | Bypass the registry cache                                  |
| `--allow-scripts[=names]`                   | Allow lifecycle scripts (all, or comma-separated names)    |

When the package cannot be installed, `nebra.toml` stays as it was.

```bash
nebra add @nebra-lang/nanos-world
nebra add github:owner/cool-lib@v1
nebra add @someone/test-utils@^1 --dev
nebra add file:../my-utils
```

---

## `nebra remove <name>`

Removes a dependency from `nebra.toml` and deletes it from `nebra_modules/`. Also unlinks transitive deps that no other package references. The name is the one in `nebra.toml`, or what the package was added as.

```bash
nebra remove cool-lib
```

---

## `nebra pm prune [<spec>]`

Wipe the on-disk package caches so the next `install` / `create` re-fetches from origin. Use when a package was republished under the same ref (force-pushed tag, mutable branch) and the cached snapshot is now stale.

```bash
nebra pm prune                                        # wipe ALL caches
nebra pm prune github:nebra-lang/nanos-world-types        # wipe one repo's bare clone + snapshots
```

`nebra pm prune` (no args) removes `~/.nebra/cache/git`, `~/.nebra/store` and `~/.nebra/tmp`. With a git spec it removes only that repo's bare clone and every commit snapshot of it.

## `nebra pm update [<name>...]`

Resolves dependencies again against origin and rewrites the lockfile. Any floating ref (default branch, semver range, moved tag) picks up new commits. Specs with an exact commit stay where they are.

```bash
nebra pm update                          # re-resolve every dep
nebra pm update nanos-world-types        # re-resolve just one
```

Without a name everything is resolved again, which also replaces a lockfile that cannot be read. With names, all other packages stay at their pinned commits. The lockfile is only written when that succeeds.

## `nebra pm refresh-registry`

Re-downloads the [package registry](./package-manager.md#the-package-registry)'s index so name lookups (`nebra add @scope/name`) see the latest published packages. The index is otherwise cached for a day.

```bash
nebra pm refresh-registry
```

`nebra registry refresh` still works as a deprecated alias and prints a one-line migration notice.

---

## `nebra publish`

Publishes the project in the current directory to the [package registry](https://github.com/nebra-lang/pm-registry), so others can `nebra add` it. Run it in a public GitHub repository, at its root or in the directory of one package of a monorepo; the repository is taken from its `origin` remote and the project's `nebra.toml` names the package. Versions are the repository's git tags, so publish once and tag releases as usual.

| Flag                   | Description                                                       |
|------------------------|-------------------------------------------------------------------|
| `--scope <scope>`      | Publish as `@<scope>/<name>`; default is your GitHub account      |
| `--description <text>` | A short description shown with the package                        |

```bash
nebra publish                      # @<your account>/<name>
nebra publish --scope my-org       # @my-org/<name>
```

The request is sent as an issue to the registry through your GitHub login, and the command waits for its answer. The login is the first of: `GITHUB_TOKEN` or `GH_TOKEN`, [`nebra login`](#nebra-login--logout--whoami), the GitHub CLI's `gh auth login`. Without one it opens the prepared issue in your browser and exits with 1, because nothing is published until you submit it there. A name without a scope and without `--scope` needs to know your account, so in that case it starts `nebra login` first and goes on afterwards; without a terminal, as in a CI job, it ends with an error instead. A scope belongs to the GitHub accounts that own it: the first package published to `@name` claims it for the account or organization of that name. For an organization, publish either as a *public* member, or from one of the organization's repositories whose `nebra.toml` names the package with the scope, such as `name = "@my-org/core"`; that works for private members as well.

## `nebra unpublish [<package>]`

Removes a package from the registry, by default the current project's.

```bash
nebra unpublish
nebra unpublish @my-org/old-lib
```

## `nebra login` / `logout` / `whoami`

Logs in to GitHub for the registry commands. `nebra login` shows a code, opens `github.com/login/device`, and finishes once you enter the code there. The token belongs to the Nebra CLI's GitHub app and can only open issues in the registry; it is kept in `~/.nebra/credentials.json`, readable only by you, and renewed when it expires.

```bash
nebra login
nebra whoami     # → Logged in to GitHub as <account>.
nebra logout
```

## `nebra scope add-owner|remove-owner <scope> <user>`

Lets another GitHub account publish to one of your scopes, or takes that right away. A scope keeps at least one owner.

```bash
nebra scope add-owner my-org alice
```

---

## `nebra lps`

Starts the Language Server Protocol server over stdio. Editors invoke this transparently; you should not need to call it directly.

```bash
nebra lps          # blocks reading from stdin / writing to stdout
```

It takes no arguments of its own and ignores those that editors add, such as `--stdio`.

It ends when the editor sends `exit`, closes the input or its process is gone, so a crashed editor
leaves no server behind.

The server provides diagnostics, hover, go-to-definition, completion, signature help, rename, find-references, document symbols, semantic tokens, and code actions (such as "Implement missing members", "Organize imports" and "Compile this file"). It reuses the compiler's `CheckPipeline` (full pipeline minus mangle/codegen) for fast incremental feedback.

---

## `nebra use [path]` / `nebra unuse`

Forwards every call of `nebra` to another build, such as a local checkout of the compiler, until `nebra unuse`. The path may be a `nebra` executable, a `nebra.dll` or the directory a build put them in; an executable has to answer `version` as Nebra does. `nebra use` without a path shows which build is in use. On Linux and macOS the other build takes the place of the process, so a signal sent to it, its exit code and its console are those of the build. The language server your editor starts goes through it as well; `nebra upgrade` and `nebra check` always act on the installed version.

```bash
nebra use ~/src/nebra/compiler/bin/Debug/net10.0
nebra unuse
```

---

## `nebra migrate [dir]`

Converts a project of the old `lux` toolchain, as Nebra was called before, in the current directory or in `dir`. It is not for plain Lua code.

| Flag              | Effect                                                    |
|-------------------|-----------------------------------------------------------|
| `-n`, `--dry-run` | Report what would change without writing anything         |
| `--no-backup`     | Skip the copy of the project in `.nebra-migrate-backup/`  |

- `*.lux` becomes `*.neb`, `lux.toml` becomes `nebra.toml` and `lux.lock` becomes `nebra.lock`.
- The names of these files, `lux_modules`, `lux:test`, `__lux*`, the environment variables of the tool such as `LUX_HOME`, and calls such as `lux build` are replaced in text files. In Lux, Lua, JavaScript, TypeScript and Python files, file names are only replaced in strings and comments, so a field `sensor.lux` stays. In other files, such as Markdown, every word that ends with `.lux` counts as a file name.
- The output directory, `lux_modules/`, `node_modules/`, `bin/`, `obj/` and symbolic links are left alone. Links are listed, so you can check them.

Nothing is changed when a file would be overwritten, an earlier backup is still there, or `lux.toml` cannot be read, since it says where the output directory is. When a file cannot be written, the changes made so far are undone. In all these cases the exit code is 1. Delete `lux_modules/` and run `nebra install` afterwards.

---

## `nebra check`

Asks GitHub whether a newer release exists and prints both versions. It does not check your code; `nebra build` does.

---

## `nebra upgrade`

Downloads the latest release for your platform, compares it with the checksum of the release, and replaces the installed `nebra`.

| Flag            | Effect                                                             |
|-----------------|--------------------------------------------------------------------|
| `-f`, `--force` | Install the latest release even when it is not newer               |

A `nebra` you built from the sources is not upgraded; update the sources instead. On Windows it replaces `nebra.exe` and `neb.exe`. When a program is in use and cannot be replaced, a helper does it as soon as the command has ended; every other problem, such as a read-only file system, ends the command with an error and leaves the installed version as it is.

---

## `nebra version`

Prints the Nebra compiler version. `nebra --version` does the same.

```bash
nebra version       # → nebra 0.X.Y
```

In a terminal, `nebra version` and `nebra help` also tell you about a newer release. They ask GitHub at most once a day, and never when their output goes to a file or another program.

---

## `nebra help [command]`

Prints a one-screen summary of every command, or the arguments and flags of one. `nebra help build` and `nebra build --help` are the same.

---

## Exit codes

| Code | Meaning                                              |
|------|------------------------------------------------------|
| 0    | Success                                              |
| 1    | Any failure: compile error, test failure, missing file, install failure, etc. |

For `nebra run` and `nebra compile`'d binaries, the exit code propagates from the user's Lua script (`os.exit(N)` works as expected).

## Colors

Output is colored when it goes to a terminal, and has no color codes in a file or a pipe. Set the environment variable `NO_COLOR` to any text to turn the colors off on a terminal as well. The same holds for what your programs write with the global `console`.
