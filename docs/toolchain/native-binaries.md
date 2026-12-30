---
sidebar_position: 5
title: "Standalone Binaries"
description: "Bundling a Nebra project into a single self-contained native executable with nebra compile."
---

# Standalone Binaries

`nebra compile` bundles a Nebra project into a **single, self-contained native executable** that runs on a machine with neither Lua nor .NET installed. The bundle includes:

- All of your project's compiled `.lua` files, and the `.lua` files among its `[assets]`
- All `.lua` files of installed dependencies (`nebra_modules/`)
- The embedded Lua 5.4 interpreter (via KeraLua)
- The Nebra stdlib bindings (HTTP, JSON, FS, Console, Project)
- A tiny C# launcher that wires everything together

```bash
nebra compile                    # → ./<project-name>
nebra compile --out dist/server  # custom path, directories are created
nebra compile --target linux-arm64
nebra compile --aot              # experimental: smaller, faster, more brittle
```

---

## Requirements

The build host (where you run `nebra compile`) needs:

- **The .NET 10 SDK** - the launcher is compiled through `dotnet publish`. Install from [dotnet.microsoft.com](https://dotnet.microsoft.com/download).
- **Network access on first invocation** - KeraLua and the parts of .NET that belong to the target are pulled from NuGet. Cached afterwards; subsequent compiles are offline.

The **target machine** (where the produced binary runs) needs **nothing**. The first launch self-extracts native libraries into `%TEMP%/.net/<app>/<hash>/`; subsequent launches reuse the cache. Disk footprint of the cache: ~1-2 MB.

---

## How it works

```
[1/5] Compiling Nebra source            (same pipeline as `nebra build`)
[2/5] Bundle target: <name> for <rid>
[3/5] Bundling N module(s) and publishing
[4/5] Copying binary to output path
[5/5] Done - <name> (<size> MB) → <out>
```

Step 3 is where the magic happens:

1. A temp directory is created (`/tmp/nebra-compile-<rand>/`) and the project is built into it, like `nebra build` does, but without the `[scripts]` of a build. When one of them writes files the program needs, run `nebra build` first.
2. Every `.lua` file of that output and of `nebra_modules/` is written into one file, together with the lines of the `.neb` sources it was generated from.
3. A small .NET program is generated that embeds this file and references `Nebra.Runtime.dll`, the embedded Lua wrapper located next to the running `nebra` binary.
4. `dotnet publish` is invoked with the correct `-r <rid>` flag.

After publish, the resulting executable is copied to `--out` (default: `./<name>` in the project root) and the temp directory is removed. It is removed as well when a step fails or you press Ctrl+C; `--keep-build` keeps it.

When the binary starts, it puts its command-line arguments into the global table `arg` and runs the entry file: the `entry` of `nebra.toml`, or `main.neb`, `index.neb` or `init.neb`, or the only file of the project. An error that ends the program is printed with the position in the `.neb` source, and the exit code is 1:

```text
my_app: src/server/main.neb:13: boom
```

---

## Module discovery

Your bundle includes:

- Every `.neb` file under `<source>/**` (compiled by the same pipeline that handles `nebra build`), and every `.lua` file that `[assets]` copies to the output. Other assets are not part of the binary; ship them next to it. As in `nebra build`, an [asset](../advanced/configuration.md#assets-table-optional) that is missing or cannot be copied is an error.
- Every `.lua` file under `nebra_modules/<pkg>/`. A package brings its own compiled Lua; its `.neb` sources are only used for types.

Modules are found the way `nebra run` finds them on disk. `require("a/b")` and `require("a.b")` look for `a/b.lua` and `a/b/init.lua`, first in the output of the project, then in `nebra_modules/`. So `import { x } from "lua-math"` compiles to `require("lua-math")` and loads `nebra_modules/lua-math/init.lua` from the binary. A module that is not in the binary is searched in Lua's normal `package.path`.

---

## Native dependencies

`nebra compile` **fails fast** if it finds a native shared library (`.so`, `.dylib`, `.dll`) inside `nebra_modules/`:

```
error: standalone binary cannot bundle native modules:
  • /path/to/nebra_modules/lua-protobuf/libpb.so
Remove the offending package or use 'nebra run' instead.
```

The reason is correctness, not policy - bundling a `.so` would require us to know the target RID at fetch time, ship matching binaries, and arrange dlopen paths inside the self-extract cache. Future versions may relax this for vetted packages; for now, anything with C deps stays out.

If you need a native package, use `nebra run` (which keeps `package.cpath` pointing at the on-disk `nebra_modules/`) or vendor the C build into the launcher manually.

---

## Cross-compilation

`--target <rid>` accepts any .NET RID:

| RID            | Platform                          |
|----------------|-----------------------------------|
| `linux-x64`    | Linux on amd64                    |
| `linux-arm64`  | Linux on aarch64 (Raspberry Pi 4+, Graviton, Apple Silicon under Linux VM) |
| `osx-x64`      | Intel Mac                         |
| `osx-arm64`    | Apple Silicon Mac (M1, M2, M3, …) |
| `win-x64`      | 64-bit Windows                    |
| `win-arm64`    | ARM64 Windows (Surface Pro X, …)  |

```bash
nebra compile --target linux-arm64
nebra compile --target win-x64
```

The .NET runtime packs for non-host RIDs may not be installed by default. `dotnet publish` will tell you what to install (typically `dotnet workload install ...`). The single-file path works for every RID; the `--aot` path may require additional native toolchains on the host.

---

## Output sizes

| Mode          | Linux x64 | Linux arm64 | macOS arm64 | Windows x64 |
|---------------|-----------|-------------|-------------|-------------|
| SingleFile    | ~70 MB    | ~70 MB      | ~70 MB      | ~70 MB      |
| `--aot`       | ~8 MB     | ~8 MB       | ~8 MB       | ~8 MB       |

SingleFile mode bundles the entire .NET runtime and all native libs into the executable. AOT compiles to native code with much smaller footprint but needs a working AOT toolchain on the build host (clang/lld on Linux, MSVC on Windows). It cannot put the native Lua library into the executable: `liblua54.so` (`liblua54.dylib`, `lua54.dll`) is written next to it and has to be shipped with it. AOT is **experimental** in Nebra.

---

## Flags

| Flag             | Default                              | Purpose                                              |
|------------------|--------------------------------------|------------------------------------------------------|
| `--out <path>`   | `./<name>` (`.exe` on Windows)        | Output binary path; its directory is created         |
| `--name <s>`     | `config.Name` or entry basename       | Application name (AssemblyName + filename)           |
| `--target <rid>` | This machine                         | .NET RID; see table above                            |
| `--aot`          | off                                  | Native AOT compilation (experimental)                |
| `--keep-build`   | off                                  | Keep the temp directory, also after a failure        |

---

## Troubleshooting

**`error: dotnet SDK not found in PATH`**
Install the .NET 10 SDK and ensure `dotnet --version` runs.

**`error: cannot locate Nebra.Runtime.dll next to the running nebra binary`**
You're running an in-source `nebra` build that hasn't been built yet (or has a corrupted `bin/`). Re-run `dotnet build Nebra.sln` and retry.

**`error: standalone binary cannot bundle native modules`**
Your dependency tree includes `.so`/`.dylib`/`.dll` files. Remove the offending package or use `nebra run`. See [Native dependencies](#native-dependencies).

**`error: dotnet publish failed`**
The temp launcher project failed to build. Pass `--keep-build` and inspect the temp directory printed in the error output. Common cause: missing runtime pack for a cross-RID target.

**Binary works on dev machine, crashes on target with "lua54 library not found"**
The first-launch self-extract failed. Most likely the user's `%TEMP%` is non-writable. Workaround: set `DOTNET_BUNDLE_EXTRACT_BASE_DIR` to a writable path before invoking the binary.

**Binary works but starts up slow**
SingleFile mode self-extracts to a temp cache on first run. Subsequent runs are instant (cache hits). For consistently fast startup, use `--aot`.

---

## Comparison

| Tool          | Output                            | Pros                                     | Cons                              |
|---------------|-----------------------------------|------------------------------------------|-----------------------------------|
| `nebra build`   | A folder of `.lua` files          | Smallest output; debuggable              | Needs Lua on the target           |
| `nebra run`     | Nothing (runs in-process)         | Fastest iteration                        | Dev-time only                     |
| `nebra compile` | A single native binary             | Ships anywhere; zero deps                | 70 MB; first-launch extract       |
| `nebra compile --aot` | A native binary (smaller)    | Smallest; instant startup                | Needs native toolchain on build host; AOT-trim edge cases |
