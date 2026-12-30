---
sidebar_position: 1
title: "Installation"
description: "Install the Nebra toolchain on Linux, macOS or Windows with the one-line installer, a manual download, or a build from source."
---

# Installation

Nebra ships as a single self-contained executable. It bundles the compiler, the language server, the
package manager, the test runner and an embedded Lua 5.4 interpreter, so the machine you install it
on needs **no .NET runtime and no Lua installation**.

## One-line install

This is the recommended route. The script detects your operating system and CPU architecture, pulls
the matching release archive, puts the binary into `~/.nebra` and links it into `~/.local/bin` as
`nebra` and, for less typing, as `neb`, so both resolve in any new shell. On Windows both are programs in
`%LOCALAPPDATA%\Nebra`. It never needs administrator rights, and everything lands inside your own
user directory.

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="os">
<TabItem value="bash" label="Linux / macOS (bash, zsh)" default>

```bash
curl -fsSL https://raw.githubusercontent.com/nebra-lang/nebra/master/scripts/install.sh | bash
```

</TabItem>
<TabItem value="fish" label="Linux / macOS (fish)">

```bash
curl -fsSL https://raw.githubusercontent.com/nebra-lang/nebra/master/scripts/install.fish | fish
```

</TabItem>
<TabItem value="powershell" label="Windows (PowerShell 5.1+)">

```powershell
irm https://raw.githubusercontent.com/nebra-lang/nebra/master/scripts/install.ps1 | iex
```

</TabItem>
</Tabs>

Open a **new** shell after the script finishes so the updated `PATH` takes effect, then confirm the
install:

```bash
nebra version
```

### Installing a specific version

Set an environment variable for the installer to pin a release tag instead of taking the latest. It
belongs behind the pipe, in front of `bash` or `fish`, since that is what reads it:

```bash
curl -fsSL https://raw.githubusercontent.com/nebra-lang/nebra/master/scripts/install.sh | NEBRA_VERSION=v0.2.0 bash
```

```powershell
$env:NEBRA_VERSION = "v0.2.0"
irm https://raw.githubusercontent.com/nebra-lang/nebra/master/scripts/install.ps1 | iex
```

### Changing the install location

Two more environment variables control where things go:

| Variable | Default | What it controls |
|----------|---------|------------------|
| `NEBRA_INSTALL_DIR` | `~/.nebra`, on Windows `%LOCALAPPDATA%\Nebra` | Where the binary goes |
| `NEBRA_BIN_DIR` | `~/.local/bin` | Where the links `nebra` and `neb` are created, not on Windows |

They are set in the same place as `NEBRA_VERSION`. The directories may exist already: the installer
replaces only the binaries of Nebra, and leaves a `neb` that belongs to another program alone.

## Manual install

If you would rather manage `PATH` yourself, download the archive for your platform from the
[latest release](https://github.com/nebra-lang/nebra/releases/latest):

| Platform | Archive |
|----------|---------|
| Linux x64 | `nebra-linux-x64.tar.gz` |
| Linux arm64 | `nebra-linux-arm64.tar.gz` |
| macOS arm64 (Apple Silicon) | `nebra-osx-arm64.tar.gz`, can follow later than the others |
| Windows x64 | `nebra-win-x64.zip` |
| Windows arm64 | `nebra-win-arm64.zip` |

There is no archive for Macs with an Intel processor; [build from source](#building-from-source) there.

Each archive contains one binary, `nebra` (`nebra.exe` on Windows, with a copy named `neb.exe`), next to
the license and the README. Put it anywhere on your `PATH`:

```bash
tar xzf nebra-linux-x64.tar.gz ./nebra
sudo mv nebra /usr/local/bin/
nebra version
```

## Building from source

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/nebra-lang/nebra.git
cd nebra
dotnet build Nebra.sln
./compiler/bin/Debug/net10.0/nebra version
```

For a release build that behaves like the published binary:

```bash
dotnet publish compiler/Nebra.csproj -c Release -r linux-x64 --self-contained
```

Swap the runtime identifier for your platform: `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`,
`win-x64` or `win-arm64`.

## Staying up to date

The CLI can update itself:

```bash
nebra check     # report whether a newer release exists
nebra upgrade   # download and install the latest release
```

`nebra upgrade --force` reinstalls even when you are already on the newest version, which is useful if
an install got corrupted.

## Using a local build

To try a compiler you built yourself, such as a checkout of the repository, point the installed `nebra` at it:

```bash
nebra use ~/src/nebra/compiler/bin/Debug/net10.0   # a directory, a nebra executable or a nebra.dll
nebra use                                            # show which build is in use
nebra unuse                                          # back to the installed version
```

Until `nebra unuse`, every call of `nebra` runs that build with the same arguments, including the language server your editor starts. `nebra upgrade` and `nebra check` keep working on the installed version.

## Uninstalling

Remove the links and the files the installer wrote:

```bash
rm ~/.local/bin/nebra ~/.local/bin/neb
rm ~/.nebra/nebra ~/.nebra/LICENSE ~/.nebra/README.md
```

If `~/.local/bin` was not on your `PATH` before, the installer added it: for bash and zsh with the line
below `# Added by nebra installer` in `~/.bashrc` or `~/.zshrc`, for fish in `fish_user_paths`. Take
it out again unless other programs use that directory.

On Windows, delete `%LOCALAPPDATA%\Nebra` and take it out of the `Path` variable of your user. With a
`NEBRA_INSTALL_DIR` of your own, delete `nebra.exe`, `neb.exe`, `LICENSE` and `README.md` in it.

What Nebra stored while you used it is still there, in `~/.nebra` (`%USERPROFILE%\.nebra` on Windows):

| Path | What it is |
|------|------------|
| `store/` | The installed packages. The `nebra_modules/` of your projects link to them, so those projects need `nebra install` again without it |
| `cache/`, `tmp/`, `lock/` | Clones and the index of the registry, unfinished downloads, and locks |
| `credentials.json` | Your login for `nebra publish`; `nebra logout` removes it |
| `override` | The build chosen with [`nebra use`](#using-a-local-build) |

When you need none of that, delete the whole directory with `rm -rf ~/.nebra`.

One more file, `update-check.json`, remembers the newest release for a day. It lies in a directory of its own, `~/.local/share/nebra` on Linux (`$XDG_DATA_HOME/nebra` when that is set), `~/Library/Application Support/nebra` on macOS and `%LOCALAPPDATA%\nebra` on Windows, which is the default installation directory there. Delete that directory as well.

## Next steps

With the toolchain installed, [create your first project](./quick-start.md), or wire up
[editor support](./editor-setup.md) so you get diagnostics and completion while you write.
