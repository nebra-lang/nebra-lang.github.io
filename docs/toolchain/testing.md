---
sidebar_position: 3
title: "Testing"
description: "Writing tests with the built-in nebra:test framework and running them with nebra test."
---

# Testing

Nebra ships with a built-in test framework as the module `nebra:test`, plus the `nebra test` CLI command for discovery, execution, and reporting. No external testing library required.

```bash
nebra test                  # run every discovered test
nebra test "math"           # only tests whose full name contains "math"
nebra test tests/math_test.neb   # only the tests of one file
nebra test --quiet           # only what failed and the summary
```

---

## Writing tests

A test file is any `.neb` source that calls `test(...)` (and optionally `describe(...)`) at the top level. The framework is imported from the magic module `"nebra:test"`:

```nebra
-- tests/math_test.neb
import { describe, test, expect } from "nebra:test"

describe("Math operations", function(): nil
    test("addition", function(): nil
        expect(2 + 2):toBe(4)
    end)

    test("near floats", function(): nil
        expect(0.1 + 0.2):toBeNear(0.3, 1e-9)
    end)

    test("string contains", function(): nil
        expect("hello world"):toContain("world")
    end)
end)

test("standalone test", function(): nil
    expect({1, 2, 3}):toHaveLength(3)
end)
```

The `nebra:test` module is resolved by the runtime - the consuming code doesn't need any `.lua` files on disk for it. At runtime, `nebra test` injects the implementation into `package.preload["nebra:test"]` before each test file is loaded.

---

## API

### Test registration

```nebra
test(name: string, fn: () -> nil): nil          -- alias: it(...)
describe(name: string, fn: () -> nil): nil      -- group tests with a prefix
beforeEach(fn: () -> nil): nil                  -- run before each test in scope
afterEach(fn: () -> nil): nil                   -- run after each test in scope
skip(name: string, fn: () -> nil): nil          -- marker - fn is not invoked
```

Tests register **and run eagerly** at module load time - there is no "collect first, run later" phase, and a `describe` group runs its tests in declaration order. An error outside of a test ends its file, which counts as one failure; the other files still run.

`os.exit` does not end the process during `nebra test`. It raises an error and fails the test that called it, even when the error is caught, so code that ends the program cannot hide failures.

### Assertion API (`expect`)

```nebra
expect(value):
    toBe(other)                       -- ==
    toEqual(other)                    -- deep equality (recurses into tables,
                                       -- which may contain themselves)
    toBeNear(other, eps?)             -- numeric tolerance (default eps = 1e-9),
                                       -- never passes for nan
    toBeTruthy()
    toBeFalsy()
    toBeNil()
    toBeDefined()                     -- value ~= nil
    toContain(needle)                 -- string substring or table member
    toMatch(pattern)                  -- Lua string pattern
    toHaveLength(n)                   -- #value == n, for strings and tables
    toThrow(message?)                 -- value must be a function or a callable
                                       -- table that raises; if message given,
                                       -- the error text must contain it, for an
                                       -- error object its field `message` or
                                       -- its text

    -- Negated forms:
    toNotBe(other)
    toNotEqual(other)
    toNotContain(needle)
```

A failed assertion raises an error that the runner catches per-test; subsequent assertions in the same test do not run.

---

## Async tests

The body of a test, a hook and the body of a `describe` can be [`async`](../language/async-await.md):

```nebra
test("loads the config", async function(): nil
    local config = await load("config.json")
    expect(config):toContain("name")
end)
```

`nebra test` has no scheduler that would wait: what a test awaits has to call back before the test ends, right away or from an `afterEach` hook. A test, hook or group that still waits at an `await` then has failed, because the rest of it never ran:

```
✗ loads the config
    tests/config_test.neb:3: the test did not finish: it is still waiting at an `await`
```

A `beforeEach` hook has to finish before the body of the test runs. What a later test makes such a function do is no longer counted, for either of the two.

---

## Discovery rules

`nebra test` discovers test files using two complementary mechanisms (both configurable in `nebra.toml`):

```toml
[test]
dirs = ["tests", "test"]       # walked recursively
patterns = ["_test.neb", ".test.neb"]
quiet = false
```

- Any `.neb` file inside one of `[test].dirs` is a test file.
- Any `.neb` file (anywhere under `[source]`) whose filename ends with one of `[test].patterns` is a test file.
- A directory inside `[test].dirs` that has its own `nebra.toml` is a separate project, such as a fixture, and its files are not test files. Directory links, hidden directories and `nebra_modules/` are not entered.

```
src/
├-- main.neb                ← regular source
├-- geometry.neb            ← regular source
└-- geometry_test.neb       ← test (suffix match)
tests/
├-- integration_test.neb    ← test (in tests/ dir)
└-- api/v2_test.neb         ← test (recursive in tests/)
```

`.d.neb` files are always excluded.

A test imports the modules of the project by the names the project itself uses: `import { area } from "geometry"` finds `src/geometry.neb`, from `tests/` as well as from a test next to it. `import { area } from "../src/geometry"` works too and gives the same module. The names of Lua's own libraries, such as `math`, [cannot be used for modules](../language/modules.md#names-of-lua-libraries); as the tests run in Lua 5.4, that includes `utf8` for every target.

---

## Filtering

An argument that is not a file filters tests by their **full name** (substring match):

```bash
nebra test "Math > addition"      # one test by its groups and name
nebra test "Math"                 # any test inside a Math describe block
nebra test addition               # any test whose name contains "addition"
```

`describe` groups contribute their name as a prefix; nested groups join with ` > `. So `describe("Math operations", function() test("addition", ...) end)` produces the full name `Math operations > addition`.

An existing `.neb` file as an argument runs only that file, even one discovery would not find. Several files and a filter can be combined, which is what the run buttons in the editors do:

```bash
nebra test tests/math_test.neb "addition"
```

The filter applies after discovery - tests that don't match, `skip(...)` ones included, are left out silently and not counted. Test output and summary reflect only matched tests. A filter that matches no test ends with an error and exit code 1, so a typo cannot pass as success.

---

## Output

Default output mirrors the structure of the source:

```
--- tests/math_test.neb ---
Math operations
  ✓ addition
  ✓ near floats
  ✓ string contains
✓ standalone test

-----------------------------------------
✓ all 4 test(s) passed
```

Failure output includes the assertion message and a stack trace:

```
Math operations
  ✓ addition
  ✗ subtraction
      tests/math_test.neb:9: expected 2 to be 3
      stack traceback:
          [C]: in function 'error'
          [string "nebra:test"]:248: in method 'toBe'
          tests/math_test.neb:9: in function <tests/math_test.neb:8>

-----------------------------------------
✗ 1 failed, 3 passed (4 total)

  • Math operations > subtraction
    tests/math_test.neb
```

A failed `toEqual` shows both tables with their nested ones and the first key they differ at.

`--quiet`, or `quiet = true` in `nebra.toml`, leaves out the tests that pass or are skipped. What failed is shown with its messages as above, followed by the summary.

---

## Exit codes

| Code | Meaning                                                     |
|------|-------------------------------------------------------------|
| 0    | All selected tests passed, or were marked with `skip`       |
| 1    | One or more failures, a compile error, or no test to run    |

So `nebra test` is CI-friendly without further configuration.

---

## Hooks (`beforeEach` / `afterEach`)

Hooks defined inside a `describe` block apply only to tests in that block (and its nested blocks). Hooks defined at the file top level apply to every test in the file.

```nebra
describe("Database tests", function(): nil
    local conn: any

    beforeEach(function(): nil
        conn = connect()
    end)

    afterEach(function(): nil
        conn:close()
    end)

    test("inserts a row", function(): nil
        expect(conn:insert("foo")):toBeTruthy()
    end)
end)
```

`beforeEach` hooks run from the outermost group to the innermost, `afterEach` hooks the other way round.

A failure in a hook is reported as the test's failure, not a separate event. When a `beforeEach` hook fails, the body of the test does not run, while the `afterEach` hooks still do.

---

## Integration with the package manager

Test-only dependencies belong in `[dev_dependencies]`:

```toml
[dev_dependencies]
test-helpers = "github:DasDarki/nebra-test-helpers@v0.3.0"
```

`nebra install --no-dev` (used in production CI before a binary build) skips them. `nebra install` (default) and `nebra test` (which respects `--no-dev`'s absence) include them.

---

## Comparison with the legacy adapter

The repository's [`test/`](https://github.com/nebra-lang/nebra/tree/master/test) project, which covers the language itself, uses a thin adapter (`test/src/_runner.neb`) that re-exports `section / expect / expectEq / ...` on top of `nebra:test`. This was kept for source compatibility while the legacy `run()`-per-file structure was migrated. New code should use `nebra:test` directly.
