---
sidebar_position: 12
title: "Pattern Matching"
description: "match statements and expressions, value, type and wildcard patterns, when guards and exhaustiveness."
---

# Pattern Matching

Nebra provides `match` for pattern matching on values.

## Match Statement

```nebra
match status
case "ok" then
    print("Success")
case "error" then
    print("Failure")
case _ then
    print("Unknown")
end
```

Compiles to an if/elseif/else chain.

## Value Patterns

Match against specific values using `==`:

```nebra
match x
case 1 then
    print("one")
case 2 then
    print("two")
case 3 then
    print("three")
case _ then
    print("other")
end
```

## Wildcard Pattern

`_` matches anything (catch-all):

```nebra
match value
case _ then
    print("always matches")
end
```

## Type Binding Pattern

Bind a name to the matched value with a type check:

```nebra
match value
case s: string then
    print("String: " .. s)
case n: number then
    print("Number: " .. tostring(n))
case _ then
    print("Something else")
end
```

This checks `type(value) == "string"` and binds `s = value` in the arm body.

## Guard Expressions

Add an additional condition with `when`:

```nebra
match x
case n: number when n > 0 then
    print("Positive: " .. n)
case n: number when n < 0 then
    print("Negative: " .. n)
case n: number then
    print("Zero")
case _ then
    print("Not a number")
end
```

The name belongs to its arm: a guard that changes it, as in `case n: number when n++ > 0`, leaves the matched value
and the names of the other arms as they were.

## Match Expression

`match` can be used as an expression that returns a value:

```nebra
local label = match code
    case 200 then "OK"
    case 404 then "Not Found"
    case 500 then "Server Error"
    case _ then "Unknown"
end
```

Match expressions also support guards and type bindings. Without an arm for its value, the expression gives `nil`. Under
[`strict_nil`](./nilability.md#configuration) its type says so, unless the arms cover every value.

## Exhaustive Matching

A match is exhaustive when every value it may see has an arm. The compiler knows all values of an enum,
of `boolean`, of `nil` and of [literal types](types.md#literal-types), and takes a union apart into its
members. Whether it reports a missing case is set in `nebra.toml`:

```toml
[rules]
exhaustive_match = "explicit"  # none, relaxed, explicit
```

- `none` - missing cases are not reported (default)
- `relaxed` - a missing case is an error, unless there is a wildcard `_`
- `explicit` - every case needs an arm of its own. A wildcard is allowed, but hides nothing

```nebra
local function describe(value: "on" | "off" | nil): string
    match value                      -- error: missing case(s) for nil
    case "on" then return "running"
    case "off" then return "stopped"
    end
end
```

What counts as handled:

- A value pattern handles its value, a type pattern everything of its type. `case s: string` handles
  every string literal, `case a: Animal` every subclass of `Animal`.
- An arm with a `when` guard handles nothing for sure, not even `case _ when ...`.
- The values of `number`, `string`, `any` or of a class with subclasses cannot be listed. A `match`
  statement may test some of them and does nothing for the rest. A `match` expression has to give a
  value, so it needs a type pattern or a wildcard for them. The wildcard is enough under `explicit`
  as well.

The rule also covers `if` chains with at least one `elseif` whose conditions all test the same variable
or field, with `is` or by comparing it with a literal, `nil` or an enum member. There `else` is the
wildcard. A single `if`, with or without `else`, is never reported.

## Enum Matching

```nebra
enum Direction
    North
    South
    East
    West
end

match dir
case Direction.North then print("Going north")
case Direction.South then print("Going south")
case Direction.East then print("Going east")
case Direction.West then print("Going west")
end
```

With `exhaustive_match` set to `"relaxed"` or `"explicit"`, omitting a variant is a compile error.
