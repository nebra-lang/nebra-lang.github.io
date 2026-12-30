---
sidebar_position: 2
title: "Package Manager"
description: "Dependency specs, the install pipeline, the registry, lockfiles and lifecycle scripts."
---

# Package Manager

Nebra ships with a built-in package manager modeled after npm / cargo, with git as the source of truth. Dependencies are declared in `nebra.toml`, fetched from git, and linked into a local `nebra_modules/` folder. The [package registry](#the-package-registry) maps names such as `@nebra-lang/nanos-world` to git repositories, so packages can be added by name; there is no package server, the registry is a GitHub repository and every version is a git tag.

---

## Declaring dependencies

`nebra.toml` has three dependency tables:

```toml
[dependencies]
# From the registry, by name
nanos-world-types = "@nebra-lang/nanos-world@^1"

# Straight from git
nebra-strings = "github:DasDarki/nebra-strings@v1.2.0"

# Inline table
lua-math = { git = "https://example.com/lua-math.git", tag = "v0.5.0" }

# Local checkout for development
my-utils = "file:../my-utils"

[dev_dependencies]
# Only installed when --no-dev is not set
nebra-bench = "github:DasDarki/nebra-bench@v0.3.0"

[peer_dependencies]
# Needed next to this package, not installed with it
nebra-core = ">=1.0.0"
```

The key is the name the package is installed and imported under: `name` or `@scope/name`, without path separators or a leading dot. Nebra warns when the types of a package are declared for a module of another name, because an import of that name compiles and is not found when the program runs. `[dependencies]` of a package are installed with it, its `[dev_dependencies]` are not. A package names what it expects its user to have in `[peer_dependencies]`; after an install Nebra warns about every peer that is missing or has a version outside of the range.

When several packages ask for the same name, one version is installed for all of them: the one the project itself declares, else the one asked for first. Nebra warns when that version is not in the range of the others, or when they mean another repository, however its address is written; declare the package in your own `nebra.toml` to choose one.

---

## Specifier formats

| Format                                | Resolves to                                          |
|---------------------------------------|------------------------------------------------------|
| `@scope/name`                          | A package of the registry, its default branch        |
| `@scope/name@^1`                       | A package of the registry at a tag or version range  |
| `name[@range]`                         | An unscoped name the registry still knows, such as `nanos-world` |
| `github:owner/repo`                    | `https://github.com/owner/repo.git`                  |
| `github:owner/repo@v1`                 | `https://github.com/owner/repo.git#v1`               |
| `github:owner/repo/sub/dir@v1`         | One package inside a monorepo (sparse-checked subdir)|
| `gh:owner/repo[@ref]`                  | Shorthand for `github:...`                           |
| `gitlab:`, `bitbucket:`, `codeberg:`, `sr.ht:` | The same for repositories on these hosts     |
| `https://example.com/foo.git`          | Direct git URL, default branch                       |
| `https://example.com/foo.git#v1.0`     | Direct git URL, specific ref                         |
| `git@example.com:owner/foo.git`        | Git over SSH, also as `ssh://git@example.com/owner/foo.git` |
| `file:../local-path`                   | Symlink / copy of a local directory                  |
| `{ git = "...", tag = "v1" }`          | Inline table form, same fields as the spec strings   |
| `{ git = "...", branch = "main" }`     | Branch instead of tag                                |
| `{ git = "...", rev = "abc1234" }`     | Specific commit SHA                                  |
| `{ git = "...", subdir = "pkgs/x" }`   | Package living in a subdirectory of the repo         |

A ref can be a branch, a tag, a commit SHA or a version range. Tags are preferred for reproducibility.

A `file:` path starts from the directory of the `nebra.toml` that declares it, in a dependency as well. In a package that comes from git it means another directory of the same repository, which is installed from the same commit; it cannot lead out of the repository.

### Version ranges

Ranges pick the highest matching tag of the repository. Tags are versions when they have all three numbers, with or without a leading `v`.

| Range              | Allows                                                    |
|--------------------|-----------------------------------------------------------|
| `^1.2.3`, `^1.2`, `^1` | From that version up to the next major one; `^0.2.3` stays below `0.3.0` |
| `~1.2.3`, `~1.2`   | From that version up to the next minor one                |
| `>=1.2`, `>1.2`, `<=1.2`, `<2`, `=1.2.3` | What the comparison says            |
| `>=1.2 <2`         | Versions all of the comparisons hold for                  |
| `1.x`, `1.2.*`     | Any version with these numbers                            |
| `*`, `latest`      | Any version                                               |
| `1.2.3`, `v1`      | The tag of that name, with or without its `v`; else the versions with these numbers |

Pre-releases such as `v2.0.0-rc.1` are only picked by a range that names one of the same version.

### Monorepos (multiple packages in one repo)

When a repository hosts more than one Nebra package, name the package's subdirectory so the
resolver knows which one to add. Any path segments after `owner/repo` in a host shortcut
become the in-repo subdirectory, or you can spell it out with the `subdir` key:

```bash
nebra add github:owner/monorepo/packages/math@v1
```

```toml
[dependencies]
math = { git = "https://github.com/owner/monorepo.git", tag = "v1", subdir = "packages/math" }
```

Nebra sparse-checks only that subdirectory into the store and reads **its** `nebra.toml` to
determine the dependency name and its own transitive dependencies. The same repo can be
added multiple times pointing at different subdirectories.

---

## Adding / removing

```bash
nebra add @nebra-lang/nanos-world
nebra add github:DasDarki/nebra-strings@v1.2.0
nebra add github:owner/lua-math@v0.5.0 --dev
nebra remove lua-math
```

`nebra add` changes only the entry itself in `nebra.toml` - **your formatting and comments are preserved**, whether the dependencies are a table, an inline table or dotted keys. It installs the package at the newest version the specifier allows. A package that is a development dependency moves to `[dependencies]` when it is added without `--dev`, and the other way around.

`nebra remove` takes the name in `nebra.toml` or what the package was added as, such as `github:owner/lua-math`.

Every command that changes packages does so completely or not at all: when a package cannot be fetched or linked, one of its [scripts](#lifecycle-scripts) fails, or you press Ctrl+C, `nebra.toml`, `nebra.lock` and `nebra_modules/` stay as they were. That holds for `nebra install` and `nebra pm update` as well.

---

## The install pipeline

`nebra install` (or `nebra add`'s implicit install) runs five stages:

1. **Resolve** - every dependency that `nebra.lock` pins keeps its commit. The others are looked up: Registry names are looked up in the registry's index (cached for a day at `~/.nebra/cache/registry/index.json`, refresh with `nebra pm refresh-registry`).
2. **Fetch** - repositories are cloned into a cache under `~/.nebra/cache/git/` and only updated when a dependency is not pinned yet or its commit is missing. `nebra pm prune` empties the cache.
3. **Materialize** - each package is checked out into the **store** at `~/.nebra/store/<host>/<owner>/<repo>/<commit>/`, shared by every project.
4. **Link** - the store directory is linked into `<project>/nebra_modules/<name>/`. On Linux/macOS this is a symlink; on Windows it's a junction (or a copy on filesystems that don't support junctions). A package whose [scripts](#lifecycle-scripts) run is copied. `nebra_modules/` holds nothing that belongs into source control, so a line for it is added to the `.gitignore` next to `nebra.toml`, which is created when there is none. A file that lists the directory already stays as it is.
5. **Transitive resolve** - the freshly installed package's own `nebra.toml` is read; its `[dependencies]` are processed the same way. There is one version per name.

Output:

```
$ nebra install
  resolved nebra-strings -> github:DasDarki/nebra-strings@4f1c2ab9 (v1.2.0)
  resolved lua-math -> file:../lua-math
Installed 2 package(s) into nebra_modules/.
```

---

## The lockfile (`nebra.lock`)

After every successful install, Nebra writes `nebra.lock` next to `nebra.toml`. It pins the commit and the contents of every package, those of dependencies included. Commit it to source control, so everyone gets the same code.

```toml
version = 1

[[packages]]
name = "nanos-world-types"
spec = "@nebra-lang/nanos-world@^1"
source = "github:nebra-lang/nanos-world-types@^1"
resolved = "github:nebra-lang/nanos-world-types"
commit = "1f0c5e7d..."
version = "v1.4.0"
integrity = "sha256-..."
deps = []

[[packages]]
name = "lua-math"
spec = "file:../lua-math"
resolved = "file:../lua-math"
commit = ""
integrity = ""
deps = []
```

`spec` is the specifier as it is declared and `source` the repository the registry had for it. A package in a directory of its repository has a `subdir`. Local directories are not pinned: they are installed as they are.

- **`nebra install`** keeps the pinned commits, whatever their branch or range would mean today, and adds what is new in `nebra.toml`. Changing a specifier resolves that dependency again.
- **`nebra pm update [<name>...]`** gives up the pins of all or the named dependencies and moves them to the newest commit their specifiers allow.
- **`nebra install --frozen`** is for CI: it installs what the lockfile pins and never changes it. A lockfile that is missing, cannot be read or does not match `nebra.toml` is an error.
- **`nebra install --offline`** uses the store and the caches alone. A dependency that is not pinned is resolved from the cached clone, and one that is not there is an error.

An install fails when the contents of a package do not match its `integrity`, or when its files in the store were changed afterwards, whether it has scripts or not. After `nebra pm prune <spec>` the next install fetches the package again.

---

## How dependencies are seen by the compiler

After install, the compiler reads `nebra_modules/`:

- `import { x } from "<pkg>"` takes its types from `<pkg>/init.d.neb` or `<pkg>/init.neb`, and its code from `<pkg>/init.lua`. Scoped packages are imported with their scope, `"@scope/name"`.
- `import { x } from "<pkg>/<sub>"` does the same with `<pkg>/<sub>.d.neb`, `.neb` and `.lua`.
- `.d.neb` files in any installed package are loaded as type-only declarations - their types become available to the type checker, but no Lua code is generated for them.
- The annotation files a package lists under `annotations` are loaded.

A dependency is not compiled with your project: the `.neb` sources of a package only provide types, and the package has to ship the Lua it was built to. The compiler warns when a value is imported from such a source and the package has no `.lua` file for it. It does not for a module that a package only declares in a `.d.neb`: such a package describes Lua that comes from elsewhere, such as the host.

The sources of a package are read the way its author wrote them. Its own `nebra.toml`, or the defaults when it has none, decides about `target`, `[rules]` and everything in `[code]`, such as `string_interpolation`, `concat_operator` and `index_base`; the settings of your project do not apply to them. What the compiler would find fault with inside of a package is not reported, since only its author can change it. Two things are, because the package cannot give its types without them: a syntax error, and an import of a module or name that does not exist.

A pure-Lua package can ship without any Nebra source - just a `.lua` entry point and an `.d.neb` next to it (the [`examples/lua-math/`](https://github.com/nebra-lang/nebra/tree/master/examples/lua-math) example shows the pattern).

---

## Lifecycle scripts

A dependency can declare scripts in its own `nebra.toml`:

```toml
# In nebra_modules/foo/nebra.toml
[scripts]
pre_install = ["echo 'building native helpers...'", "make native"]
post_install = ["./scripts/copy-assets.sh"]
```

The scripts of a package from git run in `nebra_modules/<name>`, first `pre_install`, then `post_install`. The package is a copy there instead of a link to the store, whatever the [linker](../advanced/configuration.md#install---package-manager-knobs) is: what its scripts change reaches no other project, and every install that runs them starts from the files as they were fetched. A local `file:` package is used as it is, so its `pre_install` runs in its own directory, and its `post_install` in `nebra_modules/<name>`, which is a link to that directory. Every command is handed to the shell (`sh`, `cmd` on Windows) as it is written, with its quotes and variables. The first one that fails ends the install, and nothing of it stays.

These are **disabled by default** - Nebra does not run arbitrary code from dependencies unless you opt in:

```bash
nebra install --allow-scripts            # allow all
nebra install --allow-scripts=foo,bar    # allow only specific packages
```

A later install that does not allow the scripts keeps what they made, as long as the package stays at the same commit. `nebra_modules/.scripts` holds the integrity of these packages, and an install fails when one was changed since.

This mirrors npm's `--ignore-scripts` default-flipped to safe-by-default. Trusted internal mirrors can set `[install].allow_scripts = true` in the project's own `nebra.toml` to suppress the per-invocation flag.

---

## The package registry

The registry is the GitHub repository [`nebra-lang/pm-registry`](https://github.com/nebra-lang/pm-registry). It maps scoped names to public repositories; the versions are those repositories' git tags, so a package is published once and released by tagging.

### Type declarations for games and frameworks

| Package | For | Scaffold a project |
|---|---|---|
| `@nebra-lang/nanos-world` | [nanos world](https://nanos.world) | `nebra create https://raw.githubusercontent.com/nebra-lang/nanos-world-types/main/setup.lua my-package` |
| `@nebra-lang/love2d` | [LÖVE](https://love2d.org) | `nebra create https://raw.githubusercontent.com/nebra-lang/love2d-types/main/setup.lua my-game` |
| `@nebra-lang/gmod` | [Garry's Mod](https://gmod.facepunch.com) | `nebra create https://raw.githubusercontent.com/nebra-lang/gmod-types/main/setup.lua my-addon` |

Each declares the whole API of its target, generated from its official documentation, with typed callbacks and events where the target has them. The setup scripts write a `nebra.toml` with the right target, folder layout and sides.

The CLI caches the index for a day; a name it does not have refreshes it, so a package is found as soon as it is published.

### Publishing your own package

1. Have a `nebra.toml` with a `name` in a public GitHub repository, at its root or in a directory of a monorepo.
2. Commit the built `.lua` files together with the `.neb` sources or `.d.neb` declarations that give them types. A package is not compiled by the projects that use it; with `source = "."` and `output = "."` the Lua is written right next to the sources. When the package has more than one module, set `name` to its full name, `"@you/your-lib"`, and `[code] import_path = "package"`, so its modules find each other inside of `nebra_modules/` ([`import_path`](../advanced/configuration.md#code---codegen-tweaks)).
3. Log in once and publish:

```bash
nebra login                          # GitHub device flow in the browser
nebra publish --description "..."    # as @<your account>/<name>
```

4. Tag releases as `vX.Y.Z`. Users add the package with `nebra add @you/your-lib@^1`.

`nebra publish` sends the request as an issue to the registry, signed by your GitHub login, and prints the answer of the workflow that carries it out. Without a login it opens the prepared issue in your browser. Packages can also be added straight from git without the registry: `nebra add github:you/your-lib@v1.2.0`.

### Scopes

Every package lives in a scope, `@scope/name`, and a scope belongs to GitHub accounts:

- **Your account's scope**, `@<your login>`, is claimed by the first package you publish to it.
- **An organization's scope** is used by its *public* members, or from one of the organization's repositories whose `nebra.toml` names the package with the scope, such as `name = "@my-org/core"`. Only those who can write to the organization's repositories can do that, so it works for private members too.
- Owners can let other accounts in: `nebra scope add-owner my-org alice`.

`nebra unpublish` removes a package again. Older unscoped names such as `nanos-world` keep working and resolve to their scoped package.

---

## Caches & file locations

| Path                                  | Purpose                                              |
|---------------------------------------|------------------------------------------------------|
| `~/.nebra/cache/git/`                 | Bare-clone cache, one per repository                 |
| `~/.nebra/store/<host>/<owner>/<repo>/<commit>/` | Materialized checkout, shared across projects; `<commit>@<directory>` for a package in a directory |
| `~/.nebra/cache/registry/index.json`  | Registry index cache (refreshed by `nebra pm refresh-registry`) |
| `~/.nebra/credentials.json`           | The GitHub login of `nebra login`, readable only by you |
| `~/.nebra/lock/`                      | Files that several `nebra` at once lock; safe to delete when none runs |
| `<project>/nebra_modules/<name>/`       | Link to the store, or a copy when the package's scripts ran; what the compiler reads from |
| `<project>/nebra.lock`                  | Pinned resolution; commit this                       |

`nebra pm prune` resets the caches and the store; `NEBRA_HOME` moves `~/.nebra` elsewhere.

Any number of installs can share these directories at the same time, as jobs of a build server do. They wait for each other where they would write the same files, and an install that was killed does not block the next one.
