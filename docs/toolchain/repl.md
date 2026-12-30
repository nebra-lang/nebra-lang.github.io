---
sidebar_position: 4
title: "REPL"
description: "The interactive Nebra session, its commands and how it keeps state between lines."
---

# REPL

`nebra repl` is an interactive prompt that compiles each input on the fly and runs it in a persistent Lua state. Use it for scratch experiments, exploring a new library, debugging a tricky expression, or learning the language.

```text
$ nebra repl
Nebra REPL 0.X.Y (Lua 5.4). Type :help for commands, :quit to exit.
Note: a `local` lasts for one input only - use `name = ...` for a global that stays.
nebra> 2 + 2
4
nebra> function greet(n: string): string
...>     return "hi " .. n
...> end
nebra> greet("world")
hi world
```

---

## How it works

Each input goes through:

1. **Is it finished?** The parser reads what you typed so far. If it only breaks off at the end - a block without its `end`, a `repeat` without `until`, an open bracket, a long string, an interpolated string or a comment that is not closed, an operator without its right side - the REPL prompts for more (`...>`). An error anywhere before the end is reported at once.
2. **Compile.** An input that can be read as an expression, or as a list of them, is compiled as one, and its values are printed, separated by tabs: `1, 2` prints `1	2`. Nothing is printed when every value is `nil`. Any other input is compiled as statements.
3. **Run** in the Lua state of the session. Globals and declarations persist across inputs.

So a bare `2 + 2` prints `4`, and `function greet(n) ... end` defines a function the next input can call.

Errors name the input they are in and its line, both the ones of the compiler and the ones that happen while it runs:

```text
nebra> function half(n: number): number
...>     return n / missing
...> end
nebra> half(4)
error: <input 1>:2: attempt to perform arithmetic on a nil value (global 'missing')
```

### The project

Started in a directory with a `nebra.toml`, the REPL takes the rules of the project, its `globals`, its modules and its installed packages. The code runs in the built-in Lua 5.4 whatever `target` says, and settings that only shape the output, such as `minify`, `[mangle]` or `import_statement`, do not apply.

---

## What persists, what doesn't

| Form                                      | Persists between inputs? |
|-------------------------------------------|--------------------------|
| `local x = 5`                              | ❌ chunk-scoped local     |
| `x = 5` (no `local`)                       | ✅ global                  |
| `function foo() … end`                     | ✅ global function         |
| `local function foo() … end`               | ❌ chunk-scoped            |
| `class Foo … end`                          | ✅ with its type           |
| `enum E … end`                             | ✅ with its type           |
| `interface I … end`                        | ✅ (compile-time only)     |
| `extend string … end`                      | ✅                         |
| `declare host: string`                     | ✅ with its type (compile-time only) |
| `import { x } from "..."`                  | ❌ creates a chunk-local; re-import per input |

If you want a value to survive, drop the `local`. The REPL's header reminds you of this. A name that is declared again replaces the earlier one, with all its overloads, and so does a method, a getter or an operator that an `extend` block declares again for the same type. Objects, classes and extensions made with the earlier one keep it. An input that fails declares nothing.

In a file, `x = 5` is an error, as nothing declares `x`. Inside the REPL a name without a declaration is a global of type `any`, whether it has a value yet or not, so you can iterate without fighting the type checker. Two things are as in a file:

- Where an enum is expected, a name that no global has a value for may be a [member of it](../language/enums.md#member-shorthand): after `enum Color Red Green end`, the input `local color: Color = Green` means `Color.Green`. Once an input sets a global `Green`, the name means that global.
- A type has to exist: `new Missing()` and `class A extends Missing` are errors, and so is `self` in a static function.

A function is a global like any other, so later inputs do not know its parameters. Call it with the whole name of a member, `paint(Color.Green)`, or declare it for them with `declare function paint(color: Color)`.

---

## REPL commands

Lines that start with `:` are interpreted by the REPL, not the compiler:

| Command          | Effect                                                 |
|------------------|--------------------------------------------------------|
| `:help`, `:h`    | Show inline help with commands and tips                |
| `:quit`, `:q`    | Exit the REPL (also `Ctrl+D` / EOF on stdin)           |
| `:clear`         | Clear the screen                                       |
| `:reset`         | Drop everything defined so far; within an unfinished input, drop only that input |
| `:load <path>`   | Run a `.neb` file in this session                      |

`:load` is the quickest way to bring a bunch of definitions into the session: write them in a file, then iterate at the prompt. Its classes, enums, interfaces, functions and exports are available afterwards, and its imports are resolved from its own directory. Loading the file again replaces what it declared, while classes that extend one of the earlier version keep that one. When it has an error, the earlier version stays. Example:

```text
nebra> :load examples/scratch.neb
Loaded examples/scratch.neb.
nebra> new Vec2(3, 4):length()
5.0
```

---

## Multi-line input

The REPL keeps reading until the input is finished. Continuation lines use a different prompt (`...>`) so it's obvious you're still in the same input.

```text
nebra> if x > 0 then
...>     print("positive")
...> else
...>     print("non-positive")
...> end
positive
```

To abort a multi-line input, type `:reset` on a line of its own. What was defined before stays. `Ctrl+C` ends the whole session.

---

## Tips

- **Print intermediate values** by typing the variable name.
- **Define a function once, iterate at call sites**: write the function with `function foo() … end` (global), then bounce values at it.
- **Skip the runtime cost of repeated compilation** by collecting definitions in a `.neb` file and using `:load`. The REPL re-compiles each input from scratch (no incremental cache yet) - about 50-200ms per input depending on project size.
- **Don't expect `import { x }` to survive**: an import is local to its input. Use it on the same line (`import { x } from "mod" print(x)`), keep the module in a global (`mod = require("mod")`), or `:load` a file that does the imports.
- **CI smoke**: pipe a heredoc into `nebra repl` for a quick "does this still work" check:
  ```bash
  printf '2 + 2\n:quit\n' | nebra repl
  ```
  An input that reads with `io.read` or `console.input` gets the lines that follow it.

---

## Known limitations

- No history. Input is read line by line, with the editing your terminal offers.
- No tab completion.
- Each input goes through the full compiler pipeline. Acceptable for interactive work, but you'll feel the latency on a slow machine with a large project.
- No single key aborts a multi-line input; type `:reset`.
