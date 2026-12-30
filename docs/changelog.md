---
sidebar_position: 99
title: "Changelog"
description: "What changed in each Nebra release, newest first."
---

# Changelog

All notable changes to Nebra are listed here, newest first. Entries under **Breaking** can make code that compiled before report errors; they are listed first so you can check them before upgrading.

## 0.6.0 (2026-12-30)

### Breaking

#### Names and modules

- A local is known from the statement after its declaration on, as in Lua. Code above it that used the name read a global that was `nil`; now the name means what it meant before, or is an error. Move the declaration above the functions that use it. ([Scope](language/variables.md#scope))
- A function named like a built-in or declared function replaces it, which is what the generated code always did. Calls written for the replaced function are type errors now. Rename the function, or use `declare function` for an overload that exists at runtime.
- Importing the same name from two modules is an error. Give one of them an alias with `as`.
- `export` and `extend` inside a block or function are errors. They had no effect there. Move them to the top level of the file.
- `import_path` is `"root"` by default. Imports are written as the path of the module from the output root, so `require` finds them from files in subdirectories; there an import could load another module than the one it was checked against, or fail. Set `import_path = "relative"` when your host resolves a path against the file asking for it. ([`[code]`](advanced/configuration.md#code---codegen-tweaks))
- Importing a value from a file outside of the source directory is an error. The build never wrote that file. Move it below `source`, use `import type`, or list its directory in `[code] libs` if the host provides it.
- `import_statement` without a `%s` is an error.
- Built-in types are written in lower case only. `String` or `Number` used to mean `string` and `number`; now it is a class of that name.
- `export { name } from "module"` inside of a block is an error (E4055), as every other `export` there. Move it to the top level of the file.
- Imports inside of functions and blocks are checked like those at the top of a file. A module or name that does not exist, or a use that does not fit the type, used to go unnoticed and is an error now.
- `auto_imports`: a module that does not exist is an error also with `auto_imports_emit = false`, and two modules that get the same name are one. Paths start at the source directory; a file of the same name next to the importing one is no longer used instead.
- Importing a value from a module whose path is the name of a library of Lua, such as `src/math.neb`, is an error (E3005), as `require("math")` returns that library. Rename the file or move it into a directory. The same holds for packages of such a name.
- `runtime_global` has to be a name or names joined by dots, and `runtime_export` needs a `%value`.
- Exporting values from a file that ends in a `return` of its own is an error (E3007); the exports were lost silently. Drop the `return`, or return a table with everything and drop `export`.
- A default import of a declared module (`import lib from "lib"`) knows the types of the declared members, so wrong arguments and values are errors. Names the declaration lacks are still not reported.
- `strip_unused` (on by default) really leaves out unused local functions and variables at the top level of a file. They stay when code of the project or of a package it uses as sources uses `reflect`, and when they have an annotation. Set `strip_unused = false` if a package that comes as Lua only looks them up by reflection.
- An import with an empty path, such as `import { a } from ""`, is an error (E3001). It was accepted and loaded the `init` module of the source directory or failed at runtime. Write the name of the module, such as `"init"`.
- An imported constant cannot be assigned: after `export local MAX <const> = 5`, both `MAX = 6` and `limits.MAX = 6` in another file are E2009, as in the module itself. This also holds for `import * as`, for names passed on with `export { ... } from` and for packages that come with a generated declaration file of this version. `<close>` variables are constants as well. The first changed only the copy of the importing file, the second the value for the whole program. Copy the value into a `local mut`, or export the variable without `<const>` when it is meant to be changed. ([Variables](language/variables.md))
- With `immutable_default = true`, assigning to an exported variable without `mut` through its module, as in `values.plain = 2`, is E2009 as well. Declare it with `export local mut`.

#### Functions and statements

- A line that starts with `(` after a call always goes on with that call, as in Lua. In `connect()` followed by `(client as any):start()` on the next line, the second line was taken for a statement of its own, while other calls on the next line were not. The compiler warns about every such line (`E1017`). End the line above with `;`.
- With `immutable_default = true`, loop variables and imported names cannot be assigned either. Copy the value into a `local mut` first. ([Mutability](language/variables.md#mutability))
- Assignments to immutable variables are reported wherever they are written: in callbacks, in nested functions, through `++` and in assignments to several variables. Only some statements were looked at before. Declare the variable with `local mut`.
- Assigning a `<const>` or `<close>` variable is an error in every project, not only with `immutable_default`.
- Getters and anonymous functions with a return type have to return a value on every way through them, as other functions do, and a `match` that leaves out a case does not count as returning. Add the missing `return`, or let the return type allow `nil`. ([Returning on every way](language/control-flow.md#returning-on-every-way))
- With `strict_nil = true`, reading a local that may not have been given a value yet is an error (`E2040`), and a field counts as initialized only when every way through the constructor assigns it.
- `continue` outside of a loop is an error like `break`, and neither can leave a loop from inside of a callback or a deferred block.
- Returning a value from a constructor or a deferred block is an error (`E2041`), as nobody receives it. `return self` in a constructor stays allowed.
- `exhaustive_match` checks more: an arm with a `when` guard does not count as handling its case, the values of `boolean`, `nil` and literal types and the subclasses of a class are known, and a match expression over a type with any number of values needs a wildcard. It no longer looks at a single `if`, only at chains with an `elseif`. Add the missing arm or a `case _`. ([Exhaustive matching](language/pattern-matching.md#exhaustive-matching))
- Using the value of an `async` function called without `await` is an error (`E2043`). There never was a value: it was `nil` at runtime. Write `await`, or pass a function that takes the result. ([Async](language/async-await.md#calling-without-await))
- The arguments of an awaited call are checked, and an `async` function does not fit a function type that promises a result.
- An `else` on a later line behind a `guard` that ends the branch of an `if` belongs to the `if`. It was taken for the `else` of the `guard`, so the other branch never ran. Write the `else` of a `guard` on the line its condition ends on. ([Guard](language/control-flow.md#guard))
- `return f()` is checked with every result of `f`: a function declared to return one `number` cannot return a call that gives more, as its callers would receive all of them. Write `return (f())` to pass on the first one. ([Several results](language/functions.md#passing-results-on))
- A default value that reads its own parameter or a later one with a default value is an error (`E1021`), as that one is still `nil`. Put the parameter it needs in front.
- A `++` or `~~` at the start of a line belongs to what follows it. After a value it was taken for the end of the line before, which made `++count` in front of a class a syntax error.
- `function config.load()` on a variable with a written type is checked like `config.load = function() ... end`: E2001 for another type, E403D for a field the type does not have. A table without a written type still takes new functions. ([Functions](language/functions.md#method-syntax))
- A call of an async function without `await` takes its declared arguments and one function for the result. More arguments, something that is no function and a function that does not fit the result are errors. ([Calling without await](language/async-await.md#calling-without-await))
- A call whose last argument gives more values than any overload takes goes to the overload with the most parameters, which drops the fewest. It used to be the first one that fits: with `f(a: number)` and `f(a: number, b: string)`, a call giving a number, a string and a boolean now reaches the second.
- A build with an error in the generated Lua, such as too many local variables in a function (E4059), fails and writes nothing. It printed the error, ended with success and wrote a file Lua cannot load. This holds for `build`, `run`, `test`, `watch`, `compile`, `docs`, the repl and builds of packages. Split the function, or keep the values in a table.
- A `return` without a value, or a `guard` without `else`, in a function that has to return one is an error (`E200E`), as leaving it at its end was. With `strict_nil` this was the misleading `E2006`.
- `x++` and `x~~` on a variable whose type does not hold every number are errors, as `x = x + 1` is: literal types such as `1 | 2`, enums and type parameters (E2001).

#### Types

- The bounds of type parameters hold everywhere: `new Box(5)` or `Box<number>` for a `class Box<T extends Animal>` is E4022. Only calls of generic functions were checked before, with a message about `T`. Pass a type that fits, or widen the bound. ([Bounds](language/types.md#generics))
- Wildcards are checked: a `Box<? extends Animal>` does not take a `Box<number>`, and `Box<? super Dog>` only takes boxes of `Dog` and what it is based on. They used to take anything. ([Wildcards](language/types.md#wildcards))
- `allow_any = false`, and so `preset = "strict"`, also reports parameters and results of named functions and methods whose type nothing tells (E2015). Annotate them. ([Configuration](advanced/configuration.md))
- `for x in list` over a list, a table, a number or another value that is no iterator is E2031. It failed at runtime. Write `ipairs(list)` or `pairs(table)`. ([Control flow](language/control-flow.md))
- `import * as shapes` and `import shapes` of a module of the project are typed: names it does not export, wrong arguments and members of another side are errors. They were `any`. ([Modules](language/modules.md))
- The functions of the standard library have more exact types, for example `tonumber(x)` gives `number | nil` and `pcall` the results of the function. With `strict_nil` such a value has to be checked before it is used as a `number`.
- Comparing a number with a string by `<`, `>`, `<=` or `>=` is a type error. It failed at runtime.
- A required parameter after one with a default value has to be given. It arrived as `nil` before.
- A member that is declared twice in an interface or struct type is E4052. One of them was ignored.
- `private name: string`, `public`, `readonly` and similar words in front of a member of a class, a declared class or an interface are errors with the Nebra way to write it. They declared a field called `private`.
- `Player.heal()` for a method of an instance is E2033. Create an object first, or pass one: `Player.heal(player)`.
- The value of an enum member has to be a constant: a number, a string, or an operation on them such as `1 << 3`. Anything else was counted as if the member had no value. ([Explicit values](language/enums.md#explicit-values))
- `allow_any = false`, and with it `preset = "strict"`, also asks for the type of a class field that has neither a type nor a default value.
- Inside a generic function or class only a `T` fits a `T`, also as the argument of a call: `f(5)` for a callback `f: (T) -> nil` and `self:set(5)` in a `Box<T>` are E2001, and `Cage<U>` is E4022 when `U` lacks the bound of `Cage`. They were accepted. Pass a value of the type parameter, or add the bound. ([Generics](language/types.md#generics))
- A type that violates a bound naming its own type parameter, as `max(1, 2)` for `max<T implements Comparable<T>>`, is E4022 instead of E2001, reported once for a call.
- An unknown field of a list is an error (E2012): `list.push(3)`, `list.length`, `list["x"]`. It was `any`. Use `table.insert` and `#`, or leave out the annotation of a list that gets fields. ([Fields added later](language/tables.md#fields-added-later))
- `table.insert(list, value)` checks the value where the type of the list is written, as in `local names: string[]`. ([Fields added later](language/tables.md#fields-added-later))
- In a function with `...: number` the values in `...` are numbers: `local text: string = ...` and `return { ... }` for a `string[]` are errors. They were `any`. ([Varargs](language/functions.md#standard-varargs))
- The operators of a table with `meta __add` and the like check their operands: `a + "x"` is an error for a `meta __add: (any, number) -> string`. ([Meta fields](language/types.md#meta-fields))
- The name of a class is the class, not an instance of it: `local shape: Shape = Circle` and `draw(Circle)` are E2001. Write `new Circle()`, and type a table of classes as `table` or `any`, or leave its type away. ([Classes](language/classes.md#instantiation))
- The name of an enum is the table of its members, not one of its values: `local color: Color = Color` is an error. The names of interfaces, contracts and type parameters exist only as types, so using one as a value is E4069; it was `nil` at runtime. ([Enums](language/enums.md#usage))
- The members of an enum cannot be assigned (E406A), and neither can its name: `Color.Red = 2`, `Color.Blue = 3` and `Color = nil`. Use a table for values that change. ([Enums](language/enums.md))
- Indexing a string is an error: `text[1]` was `nil` at runtime. Write `text:sub(1, 1)`. Assigning a member of a string is an error, too. ([Methods of strings](language/strings.md#methods-of-strings))
- `==` on a union is an error when the `operator ==` of one of its classes takes the other value and that of another does not. Find out the type first, with `is`. ([Supported operators](language/classes.md#supported-operators))
- `value[key]` on a union of a table and a class with an `operator []` is E2002 when `index_base` is 0, as the key means different places for the two. Find out the type first, with `is`.
- `+` no longer joins text when a side may be a number as well as a string, such as `number | string`, and no string is beside it. `value + 1` gave `"51"` for the number 5; it adds now, as Lua does, and the warning `W2051` marks each such place. To join text, write `value .. 1` or `tostring(value) + 1`.
- With `immutable_default` and `deep_freeze`, assigning to a field of an object through the variable of a `for` loop is an error, as through any other immutable variable. Write `local mut target = player` in the loop and use `target`.
- With `strict_nil`, a function without a declared return type whose body may end without a `return`, or has one without a value, returns a type with `nil`. `local at: number = find(...)` compiled and got `nil`. Handle the missing value, or return one on every way.
- With `strict_nil`, a `match` expression whose arms do not cover every value has `nil` in its type. Its result fitted a type without `nil` before. Add an arm for the rest, or a wildcard.
- A call that chooses its overload at runtime, because an argument is `any`, has the type that covers the results of all overloads that may run, or `any` without one. It had the type of the first overload, also where another one ran. Name the type with `as`, or pass a value with a type.
- A tuple or `...T` as the type of a variable, a parameter, a field, an element or a getter is an error (E2052). It was accepted, although such a value never exists. Name the type of the one value, or use a table.
- An interface or contract that declares a member with another type than the one it extends is an error (`E40B5`), and so are two extended interfaces or two merged `declare interface` blocks that disagree. No object could fit both. Give the member a type that fits both. ([Interfaces](language/interfaces.md#interface-inheritance))

#### Classes, interfaces and annotations

- A `function` member of an interface is called with a dot and gets no `self`, as documented. An instance method does not implement it any more; write `method` in the interface, or a `static function` in the class. ([Interfaces](language/interfaces.md#method-and-function-members))
- Members of a class that share a name are an error where they used to overwrite each other: a field and a method, a private member and one of the base class, a field declared again with another type. Rename one of them. ([Names of members](language/classes.md#names-of-members))
- Members that an interface inherits from other interfaces are required of a class that implements it, as is every overload of a method. An `async` method and one that is not cannot implement each other.
- An `override` has to keep the parameters that may be left out, and static methods follow the same rules as methods.
- An operator belongs to its left operand. `2 * vector` with an `operator *` of `Vector` is an error; it used to fail at runtime or call the operator with swapped operands. Write `vector * 2`.
- Private and protected static members cannot be used from outside, and neither can instance members through the class. Both compiled before.
- Contracts are stricter: a value of a contract with more fields does not fit the one it extends, `is` tests the fields for their classes, enums and contracts instead of only for a table, and the bounds of `@length` have to be whole numbers from 0. ([Contracts](language/contracts.md))
- Annotation files are checked like other code and know the standard library, `ir` and what they import, not the globals of the project. An `apply` that returns nothing is an error; return `target`, or `{}` to remove it. ([Annotations](advanced/annotations.md))
- Arguments of annotations have to be literals or tables of them. A name such as `@tag(name)` was passed as the text `"name"`; write the quotes. Arguments and targets of the builtin annotations are checked too.
- `print` in an annotation writes to standard error.
- `[sides]` is checked wherever a symbol is used: in types, `instanceof`, `super` calls, accessors, operators and type parameters. ([Sides](advanced/sides.md))
- Two extension members that end in the same call, a method and a getter of one name, are an error.
- `self` in the arguments of `super(...)` or in the default value of a constructor's parameter is an error (`E1022`), as there is no object yet. It compiled to a global `self` and failed at runtime. Compute the value with a static function, or set it after `super(...)`.
- `super(...)` cannot call a `local constructor` of the base class (E4039). Call another constructor, or remove `local`. ([Local constructors](language/classes.md#local-constructors))
- An interface that extends a class, an enum or a contract is an error (E406B). It got no members of a class or an enum, and a contract describes only plain tables. Declare the common members in an interface. ([Interface inheritance](language/interfaces.md#interface-inheritance))
- With `strict_nil`, a static field without a value whose type does not allow `nil` is an error (E403B), like a field of the instances. Give it a default, or make it `T?`. ([Strict nil mode](language/nilability.md#strict-nil-mode))
- Overloads of methods, static methods, constructors and operators whose parameter types differ in Nebra but are the same at runtime are an error (E4078), as they were for functions: two function types, two struct types, or `List<number>` and `List<string>`. Only one of them could be reached from another module or with a value typed `any`. Give them different names, or one parameter with a union type.
- `object["key"] = value` checks a literal value against `operator []=`, which was not looked at.
- A member of a class cannot have the name of the Lua function that holds an overload of the library class it extends, such as `put__number` (E4079). Rename the member.
- The Lua names of overloads changed where two of them had the same one, where a member of the program has the name, and where a subclass replaces an overload of a generic base class (`hold__T` instead of `hold__number`). Lua code should call the plain name, which stays.
- An async function, and an async method that overrides or implements another, has to take exactly the parameters of what it stands for, or `...`. The callback for its result comes behind them, so one with an additional optional parameter got the callback in its place. Leave the parameter out, or declare it in the base class or the function type as well.
- Of several overloads with `...`, the one with more fitting parameters in front of it is taken, whatever the order of the declarations. With `f(...)` and `f(name: string, ...)`, the call `f("a")` went to the first one, and the second one was never reached. Give the overloads different names if you relied on that.
- Elements of a type whose extension has an `operator []` but no `operator []=` cannot be assigned or stepped (E2024). Add an `operator []=`.
- An entry the `annotation` table of an annotation file does not have, such as `tragets`, one without a name and one given twice are errors, in the table and in the declaration of a parameter. They had no effect. Correct the name or remove the entry. ([Annotations](advanced/annotations.md#writing-an-annotation))
- An argument given twice in a rule of a contract, as in `@range(5, min = 2)`, is an error, and so is an unknown name in `@pattern`. Only one of the two counted. A second `@overrideCtor`, `@overrideInherit` or `@overrideIs` on one declaration is one as well. Keep the one you mean. ([Contracts](language/contracts.md#rules))
- Getters, extension members and default methods without a declared type have the type of what their body returns. Getters were typed `nil` and the others `any`, so wrong uses went unnoticed. A wrong use is an error now, and with `allow_any = false` so is a body whose type is not known (E2015).
- Calling a method of the instances on the class with a colon, as in `Animal:speak()`, is an error (E2033), as `Animal.speak()` is. It ran with the class as `self`. Call it on an object, or declare it `static`.
- A class kept in a variable, a table, a field or a function result without a declared type is the class there too, not an instance: after `local Kind = Animal`, `rename(Kind)` is E2001 and `Kind.name` E4063, as with the name of the class. Both compiled and gave `nil`. Write `new Kind(...)` for an instance, or declare the member `static`. ([Classes](language/classes.md#instantiation))
- Methods and getters of an `extend` block belong to the instances: using one on the class itself, as in `Animal:jump()`, is E4063. It ran with the class as `self`. Use it on an instance.
- A type parameter with a class as its bound, such as `<T extends Animal>`, does not take the class itself (E4022), whose instance members are `nil`. Pass an instance, or use a parameter without a bound or with an interface the class implements.
- Looping over a class itself that has an `operator ()` is E2031. It failed at runtime, as only instances can be called.
- A class is an error (E4015) when an overload that others know it by takes some of the calls an interface promises and returns another type than the interface. Such calls gave a value of the wrong type. It concerns a class whose base class has one method of that name, and a class whose interfaces ask for overlapping overloads with different results. Give one of the methods another name, or let both return a type that fits.
- Calls on a value typed `any`, calls from Lua code and calls on a union of classes try the overloads of a method in the order in which they became known: the only method of the base class first, then those the interfaces of the class ask for, then the others, a base class before its subclasses. Up to now the best fit among all overloads ran. Hold the object in a variable typed as its class to pick the overload by the argument types.
- A getter, setter or operator that replaces an inherited one has to fit its type also without the word `override` (E404E). Code holding the base class got a value of another type. Let it return the type of the base class or a narrower one, or give it another name.

#### Declaration files and the standard library

- Syntax errors in declaration files are reported, also in those of installed packages. They used to be ignored together with everything that followed them. ([Declaration files](language/declarations.md))
- Code in a declaration file is an error: a `local`, a function or method with a body, a statement. It never had an effect. Write the `declare` form instead, such as `declare function f(x: number): number`.
- Importing a name that a `declare module` does not declare is an error. Add the name to the declaration, or remove the import.
- The name of a `declare module` is not a variable any more. Code that used it as one needs `import * as name from "name"`, or a `declare name: ...` for a real global.
- `declare extend` and `declare function a.b` are errors. Neither had an effect at runtime. Put the `extend` into a `declare module`, and declare an interface and a value of it for a table of functions.
- The modules in the generated declaration file are named after the package: `shop` and `shop/model/player` instead of `init` and `model/player`. Imports from an installed package were always written this way; a project that loads the generated file through `globals` has to import the new names.
- A function whose `...` has another type than the `...` of the expected function type is a type error, such as `function(...: string)` for `(...number) -> nil`.
- `utf8`, `warn`, `getfenv`, `setfenv`, `newproxy` and `gcinfo` are declared now. If a source file declares one of them itself, such as with `declare utf8: any`, remove that line. A `declare utf8: ...` in a declaration file takes the place of the built-in one; for the functions, remove yours or name the built-in one in `[stdlib] disabled`.
- `os.remove`, `os.rename` and `file:close` return `boolean?`, as they give nil when they fail. With `strict_nil`, compare the result or use it as a condition instead of assigning it to a `boolean`.
- `bit` no longer has the functions only `bit32` has (`extract`, `replace`, `btest`, `lrotate`, `rrotate`), and `bit32` no longer has `tobit` and `tohex`. They never existed at runtime. Use `bit.rol` and `bit.ror` to rotate with LuaJIT.
- `arg` is declared as `string[]`. A project that declares it itself reports E1001: remove its `declare arg`, and rename a top-level `local arg`.
- Library functions of `json`, `fs`, `http`, `console` and `project` check their arguments: a table where a string is expected raises `bad argument #1 to 'writeFile' (string expected, got table)`. `json.encode` refuses strings that are not valid UTF-8; encode binary data first, such as as hexadecimal text.
- Errors of library functions begin with the position of the call, as those of Lua do. Code comparing the whole message has to search in it instead.
- `declare type` with a name the compiler does not build itself is an error (E406C). Use `declare interface`. ([Declaring built-in types](language/declarations.md#declaring-built-in-types))
- `http`: a `timeout` that is no number above 0, an invalid header name, a line break in a header, and `headers` or `query` that are no table of names are errors. A `timeout` of 0 or less meant 60 seconds; leave it out for that, or use `math.huge` for no limit.
- `json.decode` raises an error for text that is not valid UTF-8, or that escapes only half of a character, in place of putting a replacement character there.
- `fs.copy` and `fs.move` of a directory into itself are errors before anything is written, also when a link or a path such as `a/../a` leads there.
- `http` no longer keeps cookies between requests. A program that relied on it passes the header `Cookie` itself.
- `http` raises an error for a table or function in `headers`, `body` and, apart from lists, `query`, instead of sending the name of a .NET type or nothing.
- Generated declaration files write `table` for an exported value that holds a class, such as `export local kinds = { player = Player }`. They described an instance. Projects using the package read static members through it as before, but create instances with the exported class itself: `new Player()`. ([Declaration files](language/declarations.md#auto-generation))
- `fs.dirname` ignores slashes at the end of a path, as `fs.basename` and `fs.extname` do now: `fs.dirname("a/b/")` is `"a"`, before `"a/b"`. Code that used it to remove such a slash can use `fs.join(fs.dirname(path), fs.basename(path))`.

#### Configuration, commands and packages

- Invalid values in `nebra.toml` stop the build: an unknown `preset`, `import_path`, `concat_operator` or side name used to be ignored. The message names the values that exist.
- A file in `extends` that is missing or cannot be read, and files that extend each other in a circle, stop the build.
- Values in `nebra.toml` win over those of an extended file even when they are the default, and `[scripts]`, `libs` and `auto_imports` of the project are no longer dropped. Remove a value from the project to get the one of the extended file.
- `nebra build <files>` and `nebra run <files>` use the `nebra.toml` of the project the files are in, with its output directory and code options. They used to compile with the defaults into `out/`. A configuration named on the command line determines the project directory as well.
- `nebra build` fails when an asset does not exist or its target lies outside of the output directory.
- Unknown flags and arguments, files that do not exist and configurations that cannot be read are errors for all commands around projects and packages.
- `nebra test` exits with 1 when no test matches the filter, when the test files contain no tests, and when a test calls `os.exit`, which no longer ends the run. Arguments that begin with `-` and are no known flag are errors.
- `nebra install` keeps the commits in `nebra.lock`. It used to move branches and ranges to their newest commit each time; run `nebra pm update` for that.
- `nebra install --frozen` fails when `nebra.lock` is missing, broken or does not match `nebra.toml`. It used to resolve again silently. Run `nebra install` once and commit the lockfile.
- A lockfile that cannot be read is an error for `nebra install` instead of being replaced. Restore it, or run `nebra pm update`.
- `nebra publish`, `unpublish` and `scope` exit with 1 when they only opened the browser, because nothing has been sent then. Run `nebra login` first in scripts.
- `index_base` other than 0 and 1 is an error.
- `nebra build` fails when two `[assets]` write the same file or an asset replaces a file of the build. Give each its own target.
- `nebra run`: everything from the first argument on that is no `.neb` file or `nebra.toml` belongs to your program, also without `--`. Name the files first: `nebra run --verbose main.neb` runs the project with two arguments, and `nebra run main.neb --help` passes `--help` on.
- An empty argument, as a script passes when a variable is not set, is an error for every command. So are `--dev` together with `--peer`, and arguments that `nebra help` and `nebra repl` used to ignore.
- A directory or asset that cannot be read fails `build`, `run`, `docs`, `test`, `migrate` and `compile`. It used to be skipped, and its earlier output was deleted.
- `nebra create` removes the new project when its setup script fails or calls `os.exit` with an error code.
- `nebra build` no longer clears an `output` directory that holds something the project needs, such as packages, tests or assets, and warns instead. Give the output a directory of its own.
- The install scripts of a package from git run in a copy of it in `nebra_modules/`, `pre_install` as well, and no longer in the shared store. A script that relied on the path of the store has to use its working directory.
- An async test, hook or `describe` that still waits at an `await` when the test ends fails. It used to pass, although the rest of it never ran. Let what it waits for call back before the end, for example in an `afterEach` hook.

### Added

#### Language

- Classes, enums and interfaces can be declared inside blocks and functions.
- Functions, classes, enums and imports of a block can be used by functions written above them, as at the top level of a file. ([Definition order](language/functions.md#definition-order))
- Locals and functions may take the name of a built-in, as in `local print = print`.
- Optional calls can stand as statements: `callback?()` and `player?.update()`. ([Optional call](language/nilability.md#optional-call-))
- `defer` takes `super:method()` and optional calls. ([Defer](language/control-flow.md#defer))
- `await` gives every value a callback receives with its type, in assignments to several variables too. ([Await](language/async-await.md#await))
- The functions of the `string` library are methods of strings: `name:upper()`, `("%d"):format(5)`, `text:gsub("a", "b")`, also in completion and hover. An `extend string` method of the same name comes first. ([Methods of strings](language/strings.md#methods-of-strings))
- `<T implements Named, U>` declares two type parameters when `Named` is an interface and `U` no known type.
- `keyof T` and `T[K]` work with type parameters, as in `function get<T, K extends keyof T>(object: T, key: K): T[K]`.
- Assignments, `assert(x)`, `guard`, `type(x) == "string"`, comparisons with a literal, fields such as `self.target` and fields that tell the members of a union apart narrow a type. ([Narrowing a type](language/types.md#narrowing-a-type))
- The warning E2030 tells of a comparison that is never true, such as a misspelled `mode == "fsat"`.
- A line that starts with `(` and so calls what the line above ends with gives a warning. ([Functions](language/functions.md#a-parenthesis-at-the-start-of-a-line))
- Tables that serve as classes in Lua code, with `Animal.__index = Animal` and `setmetatable(self, Animal)`, are known as such: their fields, methods, operators and entries are not reported as unknown. ([Classes made of metatables](language/tables.md#classes-made-of-metatables))
- `meta` is no longer a reserved word. It only has a meaning in front of a field name in a table type, as in `{ meta __index: ... }`.
- The help of a type error in a contract names the fields it does not have, such as `'Options' has no 'siz'`.
- `extend` works for nullable types, lists, generic classes with given arguments, and `any`: `extend string?`, `extend any[]`, `extend Box<any>`. ([Extended types](language/classes.md#extended-types))
- `@overrideIs` can be used on an interface, for types a host such as nanos world declares. A class that extends it is tested with the same template.
- Annotations take tables as arguments, run on constructors, methods of an `extend` block and declarations nested in functions, and can remove their target or replace it by several.
- A `__gc` method gives a warning on Lua 5.1 and LuaJIT, which never call it.
- The documentation lists what every operator and metamethod does on each target. ([Operators per target](language/classes.md#operators-per-target))
- Fields of classes, enum members, getters and setters, methods of an `extend` block, functions in tables and arguments of annotations can be named like Nebra's keywords, such as `match: string`, except for a field or enum member called `as`, `is` or `instanceof`. A module member of such a name is imported with `import { match as other }`.
- The 64-bit integers and imaginary numbers of LuaJIT, such as `1LL`, `0x10ULL` and `2.5i`, are read on the target `jit` and typed `any`. On the others they are an error (`E1020`).
- A table type with `meta __call` can be called, with its arguments checked. `meta __newindex` types the fields that are assigned, and `meta __index` may be a table. ([Meta fields](language/types.md#meta-fields))
- A generic function given as a callback has the types the callback gets: `map(names, identity)` is a `string[]`.
- `table.pack(...)` gives a table with `n: number`.
- `+` with a string on one side joins a value of any type to it, as documented: `"done: " + true`, `"list " + items`. A class with an `operator +` of its own on the left still decides itself. ([Concat operator](language/strings.md#string-concat-operator))
- The operators of a class work on a `Vector?` and on unions of classes: `position * 2` compiles for a `position: Vector?`, as other uses of it do. With `strict_nil` it has to be checked for `nil` first.
- A call that needs more values at once than a function of Lua can hold is reported (E4090). Lua refused to load the file.
- Code with more than about 200 blocks, brackets and operators inside of each other is reported (E40B0), such as 50 nested `try` blocks that return a value, or 200 operands of `..`. Lua refused to load the file.
- `reflect` knows classes, interfaces and enums that are declared in a function or another block. `reflect.Of(Weapon)` and `reflect.typeOf(weapon)` gave `nil` or a plain table for them. Their ids end with their place, as in `main::Weapon@12:11`. In mode `all` they are recorded only when the program uses `reflect`, in every mode but `none` when they are marked with `@reflectable`. ([Reflection](advanced/reflection.md#types-in-blocks-and-functions))

#### Modules and declaration files

- `import_path = "package"` for libraries of several modules: they load each other by the name of the package, so they also work inside of `nebra_modules/`. ([Publishing a package](toolchain/package-manager.md#publishing-your-own-package))
- A warning for an imported file with a dot in its path, which `require` cannot find.
- A `declare module` can hold `import type { A } from "..."`, `export { A } from "..."` and values of enums, and types marked `local` that it uses without exporting them.
- `export declare` marks what can be imported from a declaration file next to a Lua file.
- Members, fields, enum members and parameters in declarations can be named like a keyword, such as `match`.

#### Tools

- `arg` always exists under `nebra run`, empty without arguments, and takes any text, line breaks included.
- Test files import the modules of the project by their normal names, `from "calc"` instead of `from "../src/calc"`.
- A failed `toEqual` shows nested tables and the first key that differs.
- Packages can be installed and imported under a scoped name, `import { x } from "@scope/name"`.
- Commands can be started in any directory of a project.
- Keys in `nebra.toml` that Nebra does not know are reported with a warning, their line and the key that was probably meant. So are `globals` that do not exist and unknown names in `[stdlib] disabled`.
- A target in `[assets]` that ends in `/` is a directory the file is put into.
- A shared file in `extends` can bring its own `globals`, `annotations`, assets and `libs`: paths the project does not have are looked up next to the shared file.
- Version ranges may leave out numbers and be combined: `^1`, `~1.2`, `>=1.2 <2`, `1.x`. A plain version finds its tag with or without the leading `v`.
- `nebra install --offline` resolves dependencies that are not locked yet from the cached clones and the cached registry index.
- Installing warns about peer dependencies that are missing or have the wrong version.
- The compiler warns when a value is imported from a package that ships no `.lua` file for the module. Dependencies are not compiled with the project.
- `gh:owner/repo` and `git@host:owner/repo.git` work as specifiers, and repositories in nested groups or at the root of a host.
- The build warns when the `runtime_global` of a package is never set, because there is no `init.neb` or it exports no value.
- `nebra install` warns when the types of a package are declared for a module of another name than the one it is installed under, as such an import compiles and fails when the program runs.
- Output has colors only on a terminal, and none when `NO_COLOR` is set. That holds for the global `console` and for `nebra test` as well.
- Completion offers the names and types of a `declare module` for import, modules below the name of a package included, and "Import ... from ..." is offered as a quick fix for them.
- Completion offers names inside of `import { }`, `import type { }` and `export { } from` over several lines, for packages, re-exports and `nebra:test`, and the paths of modules inside of the quotes. "Go to definition" on the path of an import opens the module.
- The call hierarchy knows constructors, `super(...)`, getters, setters and the methods of interfaces. It has one entry for each overload, and calls through an interface or a base class count for the methods that implement or override it.
- Renaming a parameter, a type parameter, a field or a type changes its name in the `@param`, `@return`, `@field` and `@generic` lines of doc comments.
- `io.popen` works in `nebra run`, `nebra test`, `nebra repl` and compiled programs on Linux and macOS.
- `nebra run`, `nebra test` and binaries of `nebra compile` give a program for an older target the globals of that version, such as `unpack`, `loadstring`, `table.getn` and `math.pow` for `5.1`, `bit32` for `5.2` and `bit` for `jit`. They were `nil`, as the built-in Lua is 5.4. `setfenv`, `getfenv`, `module`, `newproxy`, `jit` and `ffi` are still missing. ([Lua targets](getting-started/lua-targets.md))
- Hover, completion, go to definition, references, rename and signature help work on the static members behind a variable, a field or a call that holds a class, and hover tells `class Animal` from `Animal`.

### Changed

- `match` expressions, `??`, `?.`, optional calls and interpolated strings are written as plain statements and operators instead of functions that are created and called on the spot, which makes them several times faster.
- The accessors and operators of a class are looked up through one metatable for the class instead of functions created for each object. Creating and using objects with accessors is about eight times as fast on Lua 5.4 and far faster with LuaJIT.
- The runtime helpers a file does not need are not written into it, and calls inside of `async` functions no longer run out of stack after many `await`s that are answered at once.
- Projects with many files compile faster. The time for the types of imports grew with the square of the number of files.
- Files with many numbers are parsed faster. Every number literal made the parser look at the rest of the statement.
- The released `nebra` starts faster, as its code is compiled ahead of time. A small project builds in about half the time. The download is about 11 MB larger.
- `minify` strips whitespace and comments only, as documented. It also renamed locals, to names that were longer than the original ones. Set `[mangle] enabled = true` as well for the smallest output.
- `local before = x++` compiles to `local before = x` and `x = before + 1`, without a temporary variable in between.
- Assigning a static field through an object, as in `counter.total = 5`, is a warning (`E407A`): the object gets a field of its own and the class keeps its value. Write `Counter.total = 5`.
- `keyof`, `Partial`, `Required`, `Pick` and `Omit` leave out the `local` and `protected` fields of a class. An object of the class did not fit such a type, and the fields could be read through it.
- The type of `...` counts when a method overrides or implements another: `log(...: string)` does not replace `log(...: number)`.
- `nebra build` only removes what an earlier build of the project wrote. Files you put into the output directory yourself, other projects in it and what your scripts create stay there. Nebra keeps a record of its output in `.nebra/` in the project root for that, which git ignores by itself. What an older version of Nebra left in the output is not in the record: the first build names such files, delete them once. ([`output`](advanced/configuration.md#output-string-default-out))
- `==` and `~=` between types that have nothing in common warn (E2030) for tables, functions and objects as well, and for two literals of different types such as `1 == "a"`. Only strings, numbers, booleans and enums were compared.
- `function constructor()` in a class is a warning (E407B). It declares a method with that name, which `new` does not call. Write `constructor()` without `function`.
- An overload with typed varargs such as `(...: number)` takes only values of that type when the overload is chosen at runtime. It caught everything the others did not take.
- An operator that a subclass adds for another operand type is called by its name where Lua would run the inherited one, as in `money:__add__number(amount)`.

### Fixed

#### Names and modules

- `local x = x`, `for i = i, 5 do` and other uses of a name next to a new declaration of it work with mangling and minification.
- `function name()` assigns a local, parameter or outer function of that name instead of being reported as a second declaration, and a global function declared inside a block or function can be used after it.
- Using an enum or an import before it has run is reported like using a class or function too early.
- An overload declared below a local can use that local.
- A label declared twice, a `goto` to an unknown label and a `goto` into the scope of a local are reported. The generated Lua used to fail when it was loaded.
- Types in default values of parameters and in the types of anonymous functions are resolved in every case.
- Overloads, type checks and subclasses work in files that have a function or variable called `type`, `pairs` or `setmetatable`.
- In tests, a module imported by its name and by a relative path is loaded once.
- On Linux, `Player.neb` and `player.neb` are two modules.
- A module of the project is used before a package of the same name, as at runtime.
- `nebra run` with a single file finds the modules its imports import.
- A class named like a built-in type apart from the case, such as `Thread` or `Any`, is its own type.
- `import { x } "lib"` without `from` is one error that says so.
- A file can declare and import any number of names, and its functions can use all of them. Beyond the limits of Lua the generated code did not load ("too many local variables", "too many upvalues"). A function with more than 200 local variables is an error of Nebra now.
- Mangled names are short (`a`, `b`, `c`) and the same in every build. They were random and mostly longer than the names they replaced. ([Mangling](advanced/configuration.md#mangle---symbol-name-mangling))
- `mangle_params` takes effect. Parameters followed `mangle_locals`.
- Mangling keeps the names of global functions and of declared classes and enums, which other files and the host know them by.
- An import path with a zero byte is reported like any other module that does not exist. It crashed the compiler.
- A function that has or uses more variables than Lua allows is an error in every case, also when it is a helper or temporary variable of the compiler that is one too many. The generated file did not load. ([Limits of Lua](getting-started/lua-targets.md#limits-of-lua))
- A variable named like a class or enum that an `is`, `instanceof` or `match` beside it tests for, or like a name the default method of an interface uses, no longer changes what the generated code reads. The variable gets another name in the output.
- Imports work inside of functions and other blocks: they are typed, `new` works with an imported class, the path in the Lua is that of the module, and going to the definition finds it. An import in a function is loaded when the function runs, so two modules can use each other that way.
- `auto_imports` works with several modules, with modules that import others and with the `init.neb` of a directory, which all ended in a cycle (E1003). A name means the same module in every file, files that happen to have the same name get the import too, and an own declaration of the name wins. A module that does not exist is reported once, in `nebra.toml`.
- The `init` module of a directory in a package is loaded once, whether the import ends in `/init` or not, and it is found in a generated declaration both ways. With an `import_extension` its path names the file, such as `lib/sub/init.lua`, for `import_path = "package"` and `"relative"` as well.
- An `import_statement` that is no plain call, such as `MODULES[%s]`, gives valid Lua for imports without a name.
- `import { x } from "./b"` and `export { x } from "./b"` can stand in one file.
- The default import of a module that returns an overloaded function takes the arguments of every overload. It was an error (E2004).
- A call with an argument of type `any` picks the same overload through a named import as in the file of the function.
- A re-export of a name that the file also imports and does not use is no longer `nil`.
- A class that extends one it imports with `import type` is an error (`E100A`), as `new` is. It compiled, and the program failed when it started.
- `local _ENV = ...` and a parameter `_ENV` are kept as they are written for Lua 5.2 to 5.4. `strip_unused` removed the variable and `[mangle]` renamed it. Text interpolation, classes, `match`, `try` and imports work beside it, whatever the table holds, and in functions changed by `setfenv`. ([The environment](getting-started/lua-targets.md#the-environment))
- An import in a file that declares a function `require` of its own loads the module instead of calling that function.
- `x++` and `++x` give the right value for a variable that has another name in the generated Lua.
- A class implementing an interface of a package with a `runtime_global` takes its default methods from the global, also for interfaces of other modules than the root module. Before, the first call tried to load a file of the package and failed. Build the package again for this. ([Packages loaded through a global](language/modules.md#packages-loaded-through-a-global))
- `import` in a function or class with an annotation is found. The module was not loaded and its names were unknown.
- The names of an import that cannot be resolved cause no further errors, and neither do the members of a class with an unknown parent.
- A name of the file that equals the `runtime_global` of a package, such as the class `Orm` imported from a package with the global `Orm`, no longer hides that global from later imports, which gave `nil`. The same goes for the globals an `import_statement` of its own uses.
- Every overload of a function that is the `return` of a module can be called after a default import. Only the first one was known when the package came with a declaration file.
- A module that is listed twice in `auto_imports` counts once. Every file was reported to declare its names twice (E1001).
- E2020 names the module of a missing extension by the path to import it by, also when a package comes with its sources.
- A statement starting with `(` behind an `import`, an `export { ... } from` or an automatic import is a statement of its own. It was read as a call of the imported value. The same goes for the statement a `runtime_export` template adds, and for the first statement of a file that replaces `_ENV`.
- `local _ENV = ...` works on Lua 5.2 to 5.4 when the value needs statements, as with `match` or `??`. The same goes for assignments to `_ENV`, and for a parameter `_ENV` with a default. The value was computed with the globals already gone.
- `local same = shapes` for a module imported as a whole keeps its enums: `same.Color.Red` was reported as a missing field.
- With `auto_imports_emit = false`, mangling keeps the names of the modules the host loads. The generated code read names that did not exist.
- An `import_statement` that ends in a comment, such as `require(%s) -- loaded`, is written correctly for the default methods of interfaces of other modules. The Lua was invalid.
- An interface imported from a module or package is no longer merged with a global interface of the same name. The import hides the global one in its own file, and other files keep the global one.

#### Expressions and statements

- A statement such as `f(1)(2):m(3)` is one chain of calls. It was taken apart into the statements `f(1)` and `(2):m(3)`.
- A `match` expression, `x as T` and `x!` have one value, as their types say. A call returning several values in one of them passed on all of them, for example to `print` or into a table.
- `tonumber(text:match("%d+"))` and other calls whose last argument gives an unknown number of values are accepted when the parameters they may not reach are optional.
- A line that starts with a parenthesis below a number, such as `(value)++` below `local x = 1`, is read as a statement of its own.
- A `{` in an interpolated string that nothing closes gets a warning (`E1018`). It was silently taken as text. ([Escaping](language/strings.md#escaping))
- `operator >`, `operator >=` and `operator ~=` say which operator to declare instead, and `print(1 + )` says that a value is missing.
- Conditions with hundreds of `and` compile in a fraction of the time.
- `~a` on Lua 5.1 and 5.2 is an error like the other bitwise operators. It used to compile to `nil`.
- `...` in a function without `...`, an unknown attribute such as `local x <foo>`, and two `<close>` variables in one `local` are errors of Nebra. They used to end up in Lua that does not load, or were ignored.
- Hexadecimal numbers with a fraction or an exponent, such as `0xA.8p0`, work on Lua 5.1.
- A source file that is not UTF-8 keeps the bytes of its strings.
- Long chains of `??` compile to one `if` after the other instead of ever deeper ones.
- `strip_unused` works: local functions nothing calls, local variables nothing reads and imported names nothing uses are no longer in the generated Lua. An import still loads its module, and a variable whose value is a call stays. ([`[code]`](advanced/configuration.md#code---codegen-tweaks))
- One analysis decides whether code can reach the end of a function. It follows labels, `break N`, `continue`, `try` and matches that handle every case, and is behind missing returns, the warning about unreachable code, functions returning `never` and constructors that leave fields empty, so these no longer contradict each other.
- A type pattern with a base class or interface fits a value whose type is a union of classes, and a value pattern one of a union that contains it.
- `await` in a plain function inside of an `async` one is reported, and `defer` is allowed there on Lua 5.1.
- An `async` function works as a callback that is given more arguments than it takes. The first one too many was called as a function.
- An `await` takes only the first call of its callback. A second one, as events make, continued the next `await` instead.
- `await` on an `async` function with varargs works when parameters before them are left out.
- An `async` function that raises an error closes its `<close>` variables on Lua 5.4.
- `...` can be used in a deferred block that contains another `defer`.
- A `goto` to a label at the end of a block can stand in front of a `<close>` variable of that block on every target with `goto`.
- `deep_freeze` without `immutable_default` no longer freezes tables of variables that are not immutable. ([Deep freeze](language/variables.md#deep-freeze))
- The messages on jumps, non-exhaustive matches and Lua versions say what is wrong with names as they are written in the code and in `nebra.toml`.
- `continue` in a `repeat` loop no longer hides classes, enums and functions declared behind it from the condition, and a `<close>` variable the condition reads is closed on every target.
- The function of a call is looked up before its arguments run, also when an argument is a `match`, a `??` or another expression that needs statements: `handlers.save(match reload() ...)` calls the function from before the reload.
- A function made in the guard of a `match` arm keeps the variable the pattern binds. It read the matched variable, which may have changed since.
- An enum member with the smallest integer or `-0.0` as its value is no longer `nil`.
- `typeof (function() ... end)()` behind a call no longer continues that call.
- A malformed number such as `0x`, `1e` or `12px` is reported where it stands, not at the start of the next line.
- One mistake gives one error: `x += 2`, `x == 1`, `x ? 1 : 2` and `f()++` no longer report the correct line after them as well. `%=`, `??=` and a `==` in place of `=` get advice of their own.
- A keyword such as `match` or `new` used as the name of a variable or parameter is reported once, and the rest of the file is checked with it as that name. It led to errors at each use and hid others.
- The errors for `new Box<number>()`, for statements behind the `else` of a `guard` and for `case n when n > 5` say what to write instead, and lead to no further ones.
- A method of a class written with `method`, `func` or no word at all in place of `function` is explained once, without errors in the lines below that only follow from it.
- `await f(g())` works when `g` gives more results than `f` has parameters. The further ones are dropped, as in a call without `await`, instead of taking the place of the callback, which left the function waiting forever or raised an error. The same holds for methods, `super`, static and extension methods, async functions held as values, async functions taking `...`, optional parameters left out, functions taking a callback, and an async function called without `await`.
- The generated code no longer calls operators of the program by itself. An awaited function can give objects with an `operator ==`, and values of the program are compared with internal ones by identity in the async runtime, in iteration and in the test library.
- Async overloads with different numbers of parameters find the callback of `await` when they are picked at runtime.
- `call() ?? value`, `call() or value` and `match` arms count as one value when they are the argument of an overloaded function (false E4046 and E403F).
- `call()!` with `strict_nil` takes `nil` away from the first result of a call with several, such as `string.find(...)!`, and gives one value.
- A key computed by an operator of a class is not shifted by `index_base` when it is no number: `names[point * 2]`.
- `text["len"]` finds the methods of a string like `text.len`, with an error for an unknown name, and assigning a getter of an extension is an error instead of invalid Lua.
- Uses of a function, class or variable before its definition are found through constructors, methods, field defaults, operators and accessors as well (`E403A`). A function that is only stored or passed on is no longer reported, nor is what a `defer do ... end` block uses, as it runs when the function is left.
- `readEntry() as (number, string)` keeps both values. It was cut to the first.
- `for value in collection` calls `iterator()` for nullable types, unions, type parameters and tables with such a function too. It failed at runtime.
- A file can have any number of overloads, extension members, default methods of interfaces, imported names, and statements at the top level that need temporary variables. More than 200 of them, or more than 60 used in one function on Lua 5.1 and LuaJIT, gave a file Lua cannot load. The Lua of files within the limits stays the same.
- A list or table with hundreds of entries that need statements, such as `{ a++, a++, ... }`, no longer exceeds the limits of Lua.
- An interpolated or joined text with about 100 parts or more no longer ends in `C stack overflow`.
- A guard that changes the name of its pattern, as in `case n: number when n++ > 0`, no longer changes the matched variable.
- A `repeat` loop whose body ends in `return` or `break` gives valid Lua when its condition needs statements.
- `continue`, and `goto` to the end of a block, close every `<close>` variable of the blocks they leave on Lua 5.4. On Lua 5.1, 5.2, 5.3 and LuaJIT, `continue` out of a nested block with a second `<close>` variable no longer goes on with the rest of the loop body.
- In `print(p.x, i++)` the getter behind `p.x` runs before the step when it can see the variable.
- An object in an interpolated or joined text becomes text before the next part runs.
- With `concat_operator = "//"`, a string on the left joins on Lua 5.1, 5.2 and LuaJIT as well when the right side is an object with an `operator //`.
- Hexadecimal numbers can stand in front of a range and a member, as in `0x1..0x3` and `0x2.hour`.
- `1.5.2` and `127.0.0.1` are reported as one malformed number, and a value that is no statement, such as a lone `5`, where it is written instead of at the next line.
- Messages do not mention names and values the compiler made up for missing ones, and errors that only follow from a syntax error are left out. While a line is being typed, the editor shows the syntax error of the line alone.
- Syntax errors name what is missing for a method written without parentheses (`user:name`), `defer print` and a `catch` with a type, with several names or without parentheses.
- After an endless loop, the code knows what its `break` statements tell. `while true do if a then break end a = next() end` gave a false E2006 for `a` behind the loop.
- An arm of a `match` may bind a name equal to the variable the result is stored in. `index = match 5 case index: number then index + 1 end` changed the name of the arm, and the variable kept its old value. The same goes for fields and elements, as in `t.x = match ... case t`, for defaults of parameters, and for a `match` in a guard.
- `f()!` and `f() as T` in an arm of a returned `match` give one value, also when `f` returns several.
- `i, v[i] = 5, 7` with an `operator []=` of an extension evaluates the object and the key of every target before any value is stored, and before the values on the right are evaluated.
- Long chains of extension calls, of operators of an extension, and of `//` or bitwise operators on targets without them, may have any length. From about 200 on, Lua could not load the file, or E4090 was reported.
- E4090 also counts the object of a method call, open tables, and the second value a call takes on LuaJIT. Lua refused to load some files without a diagnostic.
- `(string, ...number, boolean)` binds the values behind the first one to `number | boolean`, as nobody knows where the last one is.
- Lines that end with `\r`, or with `\n\r`, are counted as Lua and editors count them. Errors and positions pointed to the first line.
- Errors and tracebacks tell the right line for everything behind a `<close>` variable at the top of a file below Lua 5.4, and for a `match` arm, a parameter default or the value of a `guard` on a line of its own.
- `%` of two very small constants of different sign gives what Lua 5.4 computes, as in `1e-200 % -1e-150`.
- A mistake inside the arguments of a call is reported where it is. `if check(a b) then` said that `then` was missing, now it says `expected , or ) here` at `b`.
- `=` where a value belongs is explained: `if x = 1 then` suggests `==`, `print(name = 1)` says that an argument has no name, and `a = b = c` that an assignment has no value.
- Syntax errors name a `match` without a `case`, a `repeat` without its `until`, a name that begins with a digit, a module written without quotes, a missing import name, and a value given to a field of an interface.
- An unfinished expression at the end of a function no longer makes the compiler take the `end` for a mistake and report the next function as well.
- What a condition tells about a getter, an entry such as `names[i]` and what `operator []` gives counts for the next read of it. `if item.label ~= nil then print(#item.label) end` was an error with `strict_nil`. ([Types](language/types.md#narrowing-a-type))
- A loop, a `goto` that leads back, and the `catch` and `finally` of a `try` keep what is known about a variable they assign as long as every value fits. `while n < 5 do n = n + 1 end` was an error for `n: number?` behind a check for `nil`.
- The enum shorthand also works beside `<`, `>`, `<=` and `>=`, as in `level > Low`. ([Enums](language/enums.md))
- `x ^ 2` between constants gives the same digits as Lua 5.4, which multiplies.
- `E403A`, a use before the definition has run, is also found through `__call`, default methods of interfaces, and functions kept in variables and tables. ([Functions](language/functions.md#definition-order))
- A call with arguments typed `any` picks the overload at runtime also when the types leave a single one that the values may not fit.
- Functions, methods and constructors may differ only in the type of their varargs: `(...: number)` and `(...: string)`.
- A member of an enum can be written without the enum as an argument of an overloaded function, method or constructor, as in `show(High)`.
- With an overload for `table` beside one for a list or a struct type, the order in which they are written no longer decides. A list goes to its own overload, a value typed `table` and an object of a class to that for `table`.

#### Types

- Plain Lua code has far fewer type errors:
  - `local t = {}` takes list elements and any keys, and `local M = { a = 1 }` also has the fields and functions the file gives it later, by name or through `self`. ([Fields added later](language/tables.md#fields-added-later))
  - A call may leave out parameters without a type, as in `f(1)` for `function f(a, b)`. ([Arguments of a call](language/functions.md#arguments-of-a-call))
  - `local x = nil` and a field that starts as `nil` take any value later.
  - Arithmetic on values of unknown type keeps their result unknown, so `x * 2 .. y` joins text, and `for i in 1..n` counts up to an `n` without a type.
  - `"a" .. b .. c` with two numbers at the end joins text.
- `select(2, f())` has the type of the second result, `(loadstring or load)(code, name, mode, env)` takes the arguments of either function, and `{ ... }` of a function without types takes any key.
- A function that returns a value of unknown type on one way and `nil` or a number on another has a result of unknown type. It was taken for the known one.
- `list["name"]` with a name written as text is the same as `list.name`.
- Table literals, functions and empty tables are typed for the place they are written for: in arguments, assignments, lists, maps, unions, `match` arms and the branches of `and`, `or` and `??`. Literal types, enum members and parameters of callbacks are known there, and the rules of contracts are checked.
- A narrowed type is right after `elseif`, early returns, loops, `try` and closures: it is kept where it holds and dropped after an assignment.
- `is` and `match` keep the members of the narrower type with a base class, look at type arguments, and give the binding of a type pattern its type.
- A call with several results as the last argument or list entry gives all of them, and one where a single value is taken gives the first, as in `map[key()]`.
- Overloads: the compiler picks the one that runs, a function with overloads keeps them all when it is stored or passed on, `nil` picks the overload that names it, and a type parameter in one overload is told by its arguments.
- Classes, interfaces, structs, lists, maps and `table` fit each other by one set of rules. A class instance fits a struct with its fields, a list fits `{ [number]: T }`, anything made of a table fits `table`, a `T` fits `Partial<T>`, and a function with optional parameters fits a shorter function type.
- A named vararg `...names: string` is a `string[]` in methods, constructors and interface methods too, and their default values are checked.
- Values of an enum with a number or string behind them work with `#`, `<`, `>`, `<=` and `>=`.
- `string | number` values can be concatenated, and comparing with `nil` works for classes with `operator ==`.
- A parameter with a default value takes `nil` with `strict_nil`.
- `T` is inferred from arguments for `Partial<T>`, `Required<T>` and `Pick<T, K>`.
- `await get(url)` works for a function with optional parameters in front of its callback.
- A type parameter that is bounded by itself is reported (E2032) and no longer hangs the compiler. Large nested types take less time and memory.
- A mistake is reported once and where it is: the argument or field that does not fit is underlined, with the name of the parameter or field. Unknown fields of unions and primitive types are reported, and the advice of many messages fits the place.
- In a declared enum, members without a value stand for whatever the host gives them; the compiler no longer takes them for 0, 1 and 2 in constant expressions.
- `self` in `function string:trim()` is a string.
- Messages about the operands of `#`, `..` and `<` no longer recommend `as string or table`, which is no type, and those about the rules of a contract name the type of the field.
- Calls of generic functions, `new`, static functions and recursive calls are inferred inside of generic functions and classes, too: `function wrap<U>(value: U): U return identity(value) end` compiles. ([Generics](language/types.md#generics))
- The bound of a type parameter may name others: `function get<K extends keyof T>(key: K): T[K]` works in a `class Record<T>`, `<T, C extends Container<T>>` tells `T` from the container, and `<T implements Comparable<T>>` is checked with the class it stands for.
- The names of the fields of `User` fit `keyof T` for a `T extends User`, and `T["name"]` has the type of that field.
- In `condition and x or y`, `y` knows that the condition was false when `x` is never `nil` or `false`: `a is number and 1 or #a` and, with `strict_nil`, `list == nil and 0 or #list` compile. ([Narrowing](language/types.md#narrowing-a-type))
- `local isNumber = function(x: any): x is number ... end` narrows like a declared function, also as a field, and a wrong parameter name in it is reported. ([Type predicates](language/types.md#type-predicates-custom-guards))
- A list of tables with different fields has the fields of all of them, those that one table lacks as optional ones. So do functions returning different tables, `cond and a or b` and `match`. ([Tables with different fields](language/tables.md#tables-with-different-fields))
- A table with fields takes list elements later, as in `local stack = { top = 0 }` and `stack[1] = "a"`, a key such as `rule["primary-output"]` is a field like any other, and `local b = a` is another name for the table in `a`. A table with fields added later can be replaced by one without them. ([Fields added later](language/tables.md#fields-added-later))
- A value of a type parameter bound to a function type can be called, and one of a union when each of its types can be called: `function run<F extends (number) -> string>(f: F)` calls `f(1)`.
- `//`, `#`, comparisons and bitwise operators call the metamethods of a table with `meta` fields on 5.1, 5.2 and LuaJIT, too.
- An extension applies to every value that fits the type it names: `extend { x: number }` to tables and objects with more fields, `extend (number) -> number` whatever the parameters are called, `extend "left" | "right"` to those literals and `extend table` to every table. Extension operators work on a `T extends Vector`. ([Extended types](language/classes.md#extended-types))
- Of several extensions that fit, the most specific one is used, whatever the order of files. For a `string` with extensions of `string?` and `string | number` it depended on which file was read first.
- A value of a type parameter whose bound is a union fits that union: `<S extends "left" | "right">` can be given to a `"left" | "right"`.
- Tables that hold others many levels deep no longer stop the compiler when they are assigned, listed together or exported, and messages show long types only as deep as they stay readable.
- `typeof x` gives `"nil"` for a variable that holds `nil`, whatever type it is declared with. ([typeof](language/operators.md#typeof))
- Comparisons are reported as never true (W2030, E2030) only when they are: two literals, enums and values that may both be `nil` are told apart. ([Literal types](language/types.md#literal-types))
- An enum with a value such as `-0` or the smallest integer keeps it; the generated code held `nil`.
- An operator beside an operand of unknown type has a known result only if every operator that could be meant agrees, and is `any` otherwise (false E2012).
- A class naming itself in the type arguments of what it implements or extends, such as `class Money implements Comparable<Money>`, no longer makes the compiler run without end when the project checks for an instantiation like `value is Box<number>`.
- With `strict_nil`, a check such as `if name ~= nil` after `name = nil` and a call that may set it again gives the declared type back.
- A type parameter that no argument tells is `any`, and one that gets its value from `...` or from the results of a call has the type of that value. The result kept the open type `T`, which led to errors at each use.
- A table with list elements next to named fields fits a type with these fields: `local options: { size: number } = { 1, 2, size = 3 }`.
- `a and b` has the type of the falsy part of `a` or of `b`, and `a or b` that of the truthy part of `a` or of `b`: `boolean and string` is `false | string` instead of `boolean | string`, so `if text then` leaves a `string`. `x and error(...)` and `x or error(...)` follow the same rule. A variable that starts with such a value and is assigned again takes any `boolean`.
- `nil ?? value`, also with a variable known to be `nil` or a `match` whose arms are all `nil`, has the type of `value` instead of `any`, so mistakes are found and extensions and text joining work. `x!` keeps the declared type of `x` where a test told that it is `nil`.
- `await` works on a method that every type of a union has, and on a variable holding one of several async functions, instead of the false error E200C. The functions have to take their callback after the same number of parameters (E2050). Using the value of such a call without `await` is an error, as for a single function.
- `return 1, call()` with a call typed `any` fits a declared result such as `(number, string)`, and so do `return table.unpack(list)` and `return ...` with typed varargs. How many values they give is not known, so only their types are checked.
- A value of a type parameter stays one after a test. `if value is string then return value end` in `<T>(value: T): T` was a false `E2001`, and so were such values as arguments, in arms of `match`, in assignments and in `table.insert`. A new string, such as `value:upper()`, is still no `T`.
- An enum member may be written without the enum as an operand of an operator that takes the enum: `board[Up]`, `board[Up] = Big`, `step * Down`, `board == Up`, and the operators of extensions.
- With `strict_nil`, `map.key = nil` removes an entry like `map["key"] = nil` does, also in a union of maps and where a type parameter is bounded by a map.
- A function returning `(number?, string?)` may end without a `return`, since each of the values may be `nil`.
- A `return` may leave out values at the end that may be `nil`: `return 1` fits `(number, string?)` and `(number, ...string)`. This was a false `E2001`.
- `deep_freeze` reports assignments through imported names (`settings.width = 1`, `lib.settings.width = 1`) and, with `immutable_default`, through the variables of `for` loops. What a module exports as `local mut` may still be changed.
- A type parameter named `self` is reported with its place.
- The help for a key of a table without fields says how to give the table a type.
- Two `declare interface` blocks for one generic interface may name its type parameters differently, and a generic type declared twice keeps those of the first declaration.
- With `allow_any = false`, the type `table` is allowed again.
- A value of the type `keyof T`, with `T` a type parameter, can be used like text: as a `string`, a key, with `#`, `..` and the string methods.
- A call after a check may change the checked variable or field. The generated code relied on the check, so `typeof`, `is` and overloads could go by a type the value no longer had. It looks at the value again now.
- A test of a variable that was tested before gives the part of its declared type that fits. After `if mode == nil then load() ...`, `mode is string` made `mode` a plain `string`, which did not fit its own type `"on" | "off" | nil`.
- `typeof` tells `"nil"` for a missing entry held in a variable under `strict_nil`. It gave the declared type.
- With `declare string: any`, `self` in methods of other untyped tables is no longer a `string`, and methods of strings are not unknown.
- A member of a `declare enum` without values is found when a local variable has the name of the enum, and when the enum is imported under another name.
- In an assignment to several variables, the values are checked with what was known before it. `node, list = node.next, { node.value }` was checked as if `node` had its new value already, which gave false errors with `strict_nil` (E2001, E2006).
- Without `strict_nil`, `typeof (count or "none")` and `text or false` in an interpolated string look at the value when the type of the left side has no `nil`. The first gave `"number"` for a missing `count`, the second failed with a concatenation error. An overload is found for such a value as well (E4046).
- `for i in (1..3) do` runs over the range as without the parentheses. It was an error (E2031).
- `reflect.Of(kept)` gives the entry of the enum when the variable `kept` holds an enum itself, as it does for a class. It described the table of its members.
- `(string, number)?` as the type of what a function returns makes each result nullable, and `(Config, nil) | (nil, string)` joins the results position by position. The first value had the whole group as its type, so `local text, count = read(path)` could not be used.
- `...number | string` in a function type and a list of results means `...(number | string)`, as it does for a parameter. The union contained the `...`, and no value fitted.
- With reflection, functions and variables declared behind a `<close>` variable at the top of a file are recorded.
- `<T implements T>` and other bounds with `implements` that lead back to themselves are reported (E2032). They crashed the compiler.
- The overload a call takes is chosen at runtime where an argument comes from a getter, since the getter may give another value than when it was tested.
- `value is Node` with a contract that refers to itself answers for a table that contains itself, instead of overflowing the stack.

#### Classes, interfaces and annotations

- The operators of a class work the same on every target, including `//`, `#`, `>`, `>=`, the bitwise operators and `==` with a value of another type. Some were left out or failed on Lua 5.1, 5.2 and LuaJIT.
- `__pairs`, `__call` and `__gc` methods work on instances, also inherited ones. `pairs(x)` calls `__pairs` on Lua 5.1 and LuaJIT as well.
- An `operator []` sees every key. Names such as `new` used to give the function of the class.
- An object belongs to its class while the constructor of its base class runs, so a method that constructor calls is the one of the subclass.
- Overriding only the getter or only the setter of a property keeps the other one.
- `++` on a property that cannot be written is an error, and `value["name"]` finds accessors and methods like `value.name`.
- An abstract method that a class in between implements is not asked for again.
- A getter and a setter can implement a field of an interface, and a field typed `T?` may be left out of a class as it may of a table.
- A default method of the more specific interface wins over one the base class took from another interface. Defaults can use classes, extensions and enums declared anywhere in their file.
- Functions in a table written for an interface are checked against its methods.
- Extensions of the same name in different modules do not overwrite each other, and `get_hour` and the getter `hour` are different members.
- Types of the same name in different modules are told apart by `is`, `instanceof` and overloads.
- `super` as a value, a second `super(...)`, `super.x`, `instanceof` with something that is no class, `static get`, `method` in a class and `new Box<number>()` are explained instead of causing a crash or errors about something else.
- `Player.new()`, `this`, `self` in the default value of a field, an abstract method with a body and a field in an `extend` block are explained with what to write instead.
- `super(...)` inside of a `return` is an error with its place instead of a crash of the compiler.
- Using an operator a class does not have names the operator that is missing, once.
- `value is Box` without type arguments no longer warns about them.
- A type parameter whose bound names it, as in `T extends Comparable<T>`, no longer crashes the compiler, and its argument is checked.
- Reflection lists overloads and local functions and describes structs, literal types and varargs. Very large types no longer use up the memory.
- Problems of annotations name the file, the line and the reason. An annotation that never ends is stopped, and wrong results of `apply` no longer crash the compiler.
- A class rewritten by an annotation keeps its reflection id.
- An annotation on a function with `try` keeps the `catch`.
- An annotation file or a file of `globals` that cannot be read is reported. It was passed over.
- Annotations keep the bytes of a string that is not valid UTF-8, such as `"\xff"`, in their arguments and in the code they are given. They became replacement characters.
- Annotations can be read while the program runs, as [Annotations at runtime](advanced/reflection.md#annotations-at-runtime) says: `reflect.annotationsOf`, `reflect.annotation` and `reflect.hasAnnotation` tell about every annotation of a class, interface, enum, function or variable and of their members, with the arguments `apply` received. They only found those of the compiler and those an annotation had added.
- A parameter or variable named like its class or the base class, such as `constructor(node: number)` in `class node`, no longer breaks the constructor and `super`. The same goes for classes called `t`, `k` or `v` with an `operator []`, and for a variable called `rawset`.
- `@side` counts for each overload of a constructor, for constructors a class inherits, and for the methods, getters and operators of an `extend` block. They could be used from a file of the other side. ([Sides](advanced/sides.md))
- Annotations in the project's own declaration files are checked like those in its sources. A misspelled `@side(sever)` or an unknown annotation went unnoticed there.
- A syntax error in a file listed under `globals` is the only error reported, not every use of what the file declares.
- `@side(client, server)` can be used everywhere, and modules that run on both sides can be imported by both.
- `operator ==` is called for a value that is no table as well, also in `match` and where the right side may be `nil`.
- A method of an interface taken as a value has its `self` parameter: `local size = shape.size` and `size(shape)`.
- With `strict_nil`, a constructor that always ends in an error and one that assigns `self["name"]` do not leave the field `name` unset. ([Strict nil mode](language/nilability.md#strict-nil-mode))
- A class cannot be replaced through `Box++`, `shapes.Box = nil` or `Box["make"] = nil` either. ([Replacing classes](language/classes.md#replacing-classes))
- Two overloads never share a Lua function. Those for `"a"` and `"b"`, for `A_B` beside `A, B` and similar ones overwrote each other or were rejected (E1010).
- A function, method or field of the program that has the name of a generated one, such as `format__number`, keeps it, and the overload gets another name. Generated declarations write that name down, so projects using the library as a declaration find it.
- A method that replaces an overload of a generic base class is called through the base class as well.
- Arguments typed `any`, calls from other modules and functions held as values reach the overload for a literal type or an enum by the value, whatever the order of the declarations. With `f(value: "a")` beside `f(value: string)`, every string went to the first one.
- Literal operands and keys pick overloads for literal types: `door + "open"` and `settings["mode"]` reach `operator +(state: "open")` and `operator [](key: "mode")`.
- Overloads called that way drop further arguments as Lua does, so callbacks given more arguments than they take and `f(("a"):gsub("a", "b"))` no longer end in "no overload takes these arguments". An overload with a parameter for every argument goes first.
- An object reaches the overload for its class, or the one for `any`, instead of one for a list, a map or a struct type whose fields it does not have.
- Overloads for a class of a package installed with its sources find its objects when the project has a class of the same name, or imports only one of two such classes of the package.
- The error of an operator no overload fits names it as `operator ()` instead of `__op_call`.
- Default methods of interfaces have names of their own among the exports of a module. `A.b_c` beside `A_b.c`, a method `m_2` beside two overloads of `m`, or an export with such a name overwrote one another.
- An `override` with further optional parameters replaces the method completely. The one of the base class stayed as an overload and was called with fewer arguments.
- The default methods of an interface keep the imports, variables and `index_base` of their own file when a class in another file takes them over, and the source map no longer gives them lines of the wrong file.
- Calling a function held by a field, a static field or a getter with `:` no longer crashes the compiler. When the function has no parameter for the object, the call is reported with the advice to use `.` (W402C), for classes, interfaces and maps as it was for tables before. A first parameter that takes the object is as good as one called `self`. `super:field()` is an error, since `super` only reaches methods.
- A method with overloads can be called on a union of classes: each class picks its own overload, where all arguments were checked against the last one. The results of functions returning several values are joined one by one.
- Default values of constructor parameters may use members of `extend` blocks, as those of functions and methods could.
- Getters of extensions work on maps whose keys are not strings, such as `{ [number]: string }`. On a map with string keys `map.name` reads the key, as before, and a getter declared for such a map is reported (`W4098`); declare a method instead.
- The value assigned through an `operator []=` is checked when it is a table or function literal. `board[1] = { x = "a" }` passed for a parameter `{ x: number }`.
- A method call that only fits an overload of another side is reported as that (`E6002`) instead of as arguments no overload takes.
- Functions with overloads of different sides can be called in the files of each side, not only in those of the first overload.
- `a[i]++`, `++a[i]`, `a[i]~~` and `~~a[i]` read through the `operator []` of an extension and write through its `operator []=`. They called the second one for both.
- Calls with varargs that are resolved at runtime reach the same overload as those resolved by the compiler. The types of the varargs are tested where they decide.
- `@overrideInherit` takes its arguments in any order, by place or by name. With a named one in front, that one was used as the template.
- The message for too many arguments of an annotation tells how many it takes.
- An overriding method without a return type takes the one found for the method it overrides. With `allow_any = false` this was a false E2015.
- The message for `instanceof` with something that is no class shows the type with its spaces.
- A getter or an operator of an `extend` block is always one value. When its body returned several, all of them reached the arguments of a call and the entries of a table, and when it ended without one, `tostring(text.missing)` failed with `value expected`.
- A variable without a type that starts with a class can be assigned a subclass of it: `local kind = Animal` and then `kind = Dog`. This was E2001.
- Assigning a static field through a variable that holds the class, as in `Kind.count++`, no longer warns that it gives one object a field of its own (W407A).
- A getter of an extension is still called where its value was tested before, as in `if type(text.size) == "number" then return text.size + 1 end`. The second read took a field that does not exist.
- `self` in the default value of a field is an error also in a class written inside of a method. The checker took it for the object of the method, while the code read the new one. The same goes for `super:method()` there. ([Classes](language/classes.md))
- The table of a class that extends another no longer counts as an object of the base class: `typeof Dog` is `"table"`, and `value is Animal`, `instanceof`, `match`, overloads and contracts agree.
- A class implementing two interfaces that both declare a member is checked against both, not only against the first one.
- `get constructor()` and `set constructor(value)` declare a property of that name. They were read as a field `get` and a constructor.
- A subclass that adds an overload to an inherited method, static function or operator no longer changes what calls through the base class or an interface run. `printer:show(new Square())` ran the overload for `Square` of a subclass although `Printer` only has `show(shape: Shape)`, and gave a value of another type.
- On a value typed as the subclass the inherited overload is found by the types of the arguments, also with a missing value under a type without `nil`, which raised an error.
- Inside a class, `read(value)` for an overloaded static function picks the overload by the types of its arguments, as `Reader.read(value)` does.
- An interface method with a parameter typed `any` or one that may be `nil` is implemented by the overload that takes these values, if there is one, not by one for a narrower type.
- An extension of a union or of a class with other type arguments, such as `extend Dog | Cat` or `extend Bag<any>`, comes before one of the base class or an interface, as documented. The more general one was used.

#### Declaration files and the standard library

- The generated declaration file can be used in place of the sources of a library. It imports the types of other modules, keeps re-exports, overloads, `async`, inferred types, operators, enum values, default methods, annotations and documentation, and gives the same types and errors as the sources.
- Names passed on by `export { ... } from` keep their type and their overloads, whatever the order of the files.
- Every declaration of an overloaded `declare function` counts, not only the last one.
- Every `declare module` has a scope of its own: its members can use its types, modules can have the name of a global such as `math`, several blocks can make up one module, and types of the same name in two modules are different.
- `export { a }` without `from`, `type X = ...` in a declaration and other broken declarations are explained instead of crashing the compiler.
- A `...T` at the end of a function type, as in `(text: string, ...any) -> nil`, takes any number of arguments, and callbacks with any number of fitting parameters. It used to stand for exactly one. ([Function types](language/types.md#function-types))
- A default method of an interface can use the local functions, locals and imports of its file, also for classes in other files.
- A package that ships only its build output is found by its declarations even when it has a `nebra.toml`.
- Modules of a package import from the source directory of the package, not from that of the project using it.
- Types of a package are reflected under the name the package registers them by, and `reflect.get` with such a name no longer causes a warning.
- Generated declarations keep that a function handed out by another one, or stored in a table or field, is `async`: its type names the callback `await` passes.
- The declarations of Lua's library cover the manuals of Lua 5.1 to 5.4 and LuaJIT: `utf8`, `warn`, `getfenv`, `setfenv`, `debug.setcstacklimit`, `table.foreach`, `bit.rol`, `bit.ror`, `bit.bswap`, `jit.opt` and others were missing.
- Valid calls such as `debug.sethook()`, `debug.sethook(f, "", 1000)`, `error()`, `collectgarbage("incremental", 100, 200, 10)` and `string.gmatch(s, pattern, init)` are accepted.
- `[stdlib] disabled` also removes the libraries of the embedded runtime, such as `json`, `fs` and `http`, or single functions of them.
- A library function can fail any number of times. The second error caught with `pcall` used to end the process, and so did `json.encode` of a table containing itself.
- Library functions called in a coroutine return their result. They used to return their argument.
- Text outside of ASCII is no longer replaced with `?` in errors, arguments, files, requests and JSON. `fs` and `http` keep binary data as it is.
- Integers keep their precision in `json`, `http` and `project`, `nil` stands for an omitted argument, and an empty table is accepted as a list.
- The fields of `HttpOptions` are optional. Timeouts above 60 seconds work, an expired one is named in the error, headers of the body such as `Content-Type` are sent, and query values do not depend on the language of the system.
- `json` encodes and decodes deeply nested values, and its errors name the line and column.
- Output of `io.write` appears before later output of `console` and before errors.
- `project.writeGitignore` accepts a directory, and `project.runShell` passes quotes and backslashes unchanged.
- Generated declarations: an untyped `...` takes any arguments (also in `nebra docs`), an exported alias of an overloaded function has all overloads, types another package keeps to itself are written along instead of breaking the declaration, and modules that end in a `return` can be imported with the type of their value.
- A package with a `runtime_global` can be imported by its generated declaration, and a global such as `"MyStudio.Orm"` works.
- `project.writeConfig` writes empty lists as lists, and every setting in the form `nebra build` reads.
- `http.download` replaces an existing file only when the download is complete.
- Compatibility code such as `if not table.unpack then table.unpack = unpack end` and wrappers around `unpack` work as in Lua. What a program assigns to `unpack`, `table.unpack` or, for Lua 5.1 and LuaJIT, to `pairs` is what its code calls. An assignment used to change a local variable of the compiler. ([Library functions](getting-started/lua-targets.md#library-functions))
- With another `index_base` than 1, a file that assigns `ipairs` uses its own function in `for` loops as well.
- A package can ship its generated declarations together with the declaration files it was built with, and packages built for the same host can be used together. Classes, enums and members of modules were reported as declared twice. ([Auto-generation](language/declarations.md#auto-generation))
- The declaration files in the source directory are read when it is the output directory as well, as in a package with `source = "."` and `output = "."`.
- A `types_only` package with `source = "."` no longer reports its classes as declared twice.
- `nebra build` no longer replaces a `<name>.d.neb` written by hand with the generated declarations, but reports it. ([`generate_declarations`](advanced/configuration.md#generate_declarations-bool-default-true))
- The generated declarations of a project whose `name` ends in `/` or holds characters such as `:` get a name every system can hold.
- `os.execute` gives the exit code or the signal of the command, as Lua 5.4 does, and no longer the raw status such as 768 for 3.
- `os.tmpname` creates the file it names, so nobody else can take the name.
- Commands started by `os.execute` end silently when a pipe is closed, as they do in Lua.
- `os.exit` with something that is no exit code reports the line of the call.
- `console.confirm` asks again after an answer that is neither yes nor no, instead of taking it for the default. When the input ends there, it raises an error.
- A list in the `query` of an `http` request repeats the parameter: `{ tag = { "a", "b" } }` is sent as `tag=a&tag=b`.
- `json.encode` and every other function that takes a table raise an error for a key that is not valid UTF-8, and for a table with both `1` and `"1"` as a key, instead of losing an entry.
- `http.download` leaves no temporary file behind when the program is interrupted.
- `? super X` is kept in generated declaration files. It was written as `any`, so wrong arguments were accepted.
- Markers that an annotation leaves on a declaration with `ir.annotation` are not written to generated declaration files. A project that loads such a file through `globals` failed with E5006 or E5007. Build the library again to get a file without them.
- `reflect.get("model/player::Player")` no longer warns about an unknown id (E7002) when the declaration file of the library is loaded through `globals`.
- The documentation says which functions Lua written by hand has to export for an `extend` in a `declare module`, how to declare methods it adds to `string`, and that a Lua file beside its declaration file needs an entry in `[assets]`. ([Declaration files](language/declarations.md))
- A package that exports a value holding a generic class, such as `{ pool = Pool }` for a `class Pool<T>`, can be used by other projects. Its declaration file named a `T` that does not exist.
- `reflect.create`, `invoke`, `annotationsOf`, `annotation` and `hasAnnotation` take the `nil` of a query that found nothing, as with `mode = "none"` or without `@reflect` in mode `annotated`, and give an empty result. They failed.
- Errors of `fs`, and of `http` and `project` when they write files, name the path that is wrong. `fs.move` into a missing directory named the source. `fs.copy` of a missing file no longer creates the directory of the destination, and `fs.remove` deletes a link to nothing.
- `fs.basename("a/b/")` is `"b"`. It was empty.
- A member of an enum that a `declare module` describes without its values, as in `case Red`, is read from the module where the file imports the enum only as a type or not at all. It read a global that does not exist.

#### Building, running and testing

- Errors in modules imported with `./` and in projects whose path contains a space name the `.neb` line. Setup scripts of `nebra create` do so too, and show compile errors with their source.
- Error objects are reported with their `message` instead of an address.
- Source maps and error positions are exact with `minify = true`, and for field initializers, `until`, `elseif` and tables over several lines.
- `nebra run file.neb` and `nebra test` leave no temporary files behind, also after `os.exit` or Ctrl+C.
- `nebra watch` notices directories moved into the sources and changes made during a build, and removes the output of deleted and renamed files.
- `nebra build` reports an output directory it cannot write to instead of crashing, and keeps hidden entries in it, such as `.git`.
- `nebra test` runs the remaining files after an error outside of a test, and always prints the summary. `test/` and `tests/` can be used side by side.
- Errors in `beforeEach` and `afterEach` are shown, a test does not run after a failed `beforeEach`, and hooks end with their file.
- `toBeNear` fails for nan, `toEqual` compares tables that contain themselves, `toThrow` looks into error objects.
- Programs of `nebra compile --aot` have the runtime libraries.
- `nebra watch` quotes the current line in an error after a file has changed, not the one from its first build.
- Files in directories such as `src` and `src2` are no longer lost when they are named together on the command line.
- `nebra build` no longer crashes for a package named `@scope/name` or an asset whose target is a directory.
- Sources in directories named `bin` and `obj` are compiled, unless a .NET project next to them builds into these.
- A file of the project wins over a module of the same name that a library declares.
- `version` and `[assets]` of extended files are no longer lost.
- `semicolons = "required"` ends loops and `do` blocks with a semicolon as well.
- Changing the target of an asset from a file to a directory or back no longer fails until the output is removed by hand.
- Wrong values of `semicolons`, `exhaustive_match`, `reflection.mode` and `linker` are reported with their line, and `nebra build` warns about an `entry` that does not exist.
- `nebra watch` goes on after the source directory or `nebra.toml` was deleted and created again, for example by checking out another branch, and follows a changed `source`.
- `nebra run` and `nebra compile` choose the same file when there is no `entry`, name every file that would do, and never start one that an earlier build left behind.
- With `nebra use` on Linux and macOS, signals such as the one of Ctrl+C reach the chosen build, and nothing keeps running when `nebra` is ended.
- The cursor of the terminal comes back after Ctrl+C, an error or `os.exit` during a spinner, progress bar or prompt, and an error message starts on a line of its own.
- An asset whose target is the asset itself, by a link or in another case, is no longer deleted.
- `nebra watch` no longer deletes a Lua file you wrote yourself together with the `.neb` file of the same name.
- Annotation files that lie in the source directory, as in a package with `source = "."`, are no longer compiled, tested or documented as sources, and get no Lua in the output. They can import helper modules there, and a package shipped as Lua together with its annotations keeps its types. ([Registering annotation files](advanced/annotations.md#registering-annotation-files))
- `nebra test` runs every test file once, also with `source = "."`, when it is named twice, or when the test directory is a link into the sources.
- A `source` with a trailing slash, such as `"src/"`, no longer leaves the generated documentation empty or a `runtime_global` unset.
- `[sides]` patterns no longer apply to files of a directory next to the project whose name starts like that of the project.
- `nebra run`, `nebra test` and `nebra compile` work in a project with an `import_statement`, `import_extension` or `runtime_export` for its host. They load modules with `require`; before, not even `nebra:test` was found. `nebra run` leaves the output directory of such a project alone. ([`[code]`](advanced/configuration.md#code---codegen-tweaks))
- `nebra build` fails when an asset would replace a page of `generate_docs`, `nebra.toml`, `nebra.lock`, a source, an installed package or another asset, and when two generated files need the same path. Nothing is written then; before, one silently replaced the other. ([`assets`](advanced/configuration.md#assets-table-optional))
- An `import_statement` that is no Lua expression and a `runtime_export` that is no Lua statement are errors of the configuration, with what Lua says about them. `runtime_global = "_G"` is one too. An `import_extension` that cannot work and a `runtime_global` that replaces a library of Lua give a warning. ([`[code]`](advanced/configuration.md#code---codegen-tweaks))
- `nebra test` reports errors of an async test for that test, also when another one makes it continue.
- `toThrow` compares the field `message` of an error object as documented, and takes callable tables.
- `toHaveLength`, `toMatch` and `toThrow` report the line of the test when they are given something they cannot work with.
- `toBeNear` passes for two equal infinities.
- A value of the wrong type in `nebra.toml` is reported with the name of its setting: `'name' has to be a string, but it is a list`.
- `nebra compile` and `nebra upgrade` remove their temporary directory when they are interrupted, and `nebra compile` ends the `dotnet publish` it started.
- `nebra compile` prints no NuGet warnings about its launcher project when there is no network.
- Lua built for `5.1` and `jit` that uses `try`, `defer`, `await` or `<close>` also runs on Lua 5.3 and 5.4, as in `nebra run`, `nebra test` and `nebra compile`. It failed with `attempt to call a nil value (global 'unpack')`.
- A setting of `nebra.toml` written as a section, such as `[target]`, is reported at its own line with what it has to be.
- `console.input`, `io.read`, `io.lines` and `io.stdin` share a piped input, in `nebra run`, `nebra test`, the REPL and compiled programs. Lines were lost when a program used more than one of them.
- `nebra test` says when the `source` directory does not exist.
- `minify = true` removes all white space and comments Lua does not need. It only removed the indentation and empty lines. Every statement still has a line of its own, so positions in errors and source maps stay exact.
- `nebra compile` fails, as `nebra build` does, when an asset is missing or cannot be copied. It printed a warning and built a binary without the file.

#### Packages

- Security: a dependency could delete and replace any directory of the user by the name it gave one of its own dependencies. Names that are paths are refused, links in `nebra_modules` are never followed, and lockfile entries are checked before use.
- `nebra pm update` leaves the lockfile alone when it fails, and `nebra add` leaves `nebra.toml` alone when the package cannot be installed.
- `nebra add` and `nebra remove` edit every form of dependency table, keep comments, and no longer join lines in a file without a final line break.
- `nebra remove` finds a package by what it was added as, such as `@scope/name` or `github:owner/repo`.
- `file:` dependencies of a dependency start from the directory of that dependency; in a package from git they mean a directory of the same repository.
- Scripts with quotes and variables reach the shell as they are written.
- Invalid specifiers in `nebra.toml` are reported with the name of the dependency instead of a crash.
- Two repositories with the same name in different groups no longer share one clone.
- Lockfiles no longer hold absolute paths, installing with `--no-dev` keeps the entries of development dependencies, and packages changed by their install scripts can be installed again.
- `nebra create` says that a local template does not exist instead of asking the registry, leaves no empty directory behind when it fails, and a `setup.neb` can import modules next to it.
- `nebra init` adds `out/` to a `.gitignore` that contains a similar name.
- `nebra publish` and the other registry commands report a missing network instead of crashing.
- The sources of an installed package are read with the `target`, `[rules]` and `[code]` of its own `nebra.toml`, or the defaults, and not with those of the project. A project with `strict_nil`, `string_interpolation = false`, `index_base = 0` or a lower target can use packages written without them, and mistakes inside of a package no longer break its build.
- `nebra install`, `add`, `remove` and `pm update` work completely or not at all: when a script of a package fails or you press Ctrl+C, `nebra.toml`, `nebra.lock` and `nebra_modules/` are as they were.
- Several installs can run at once and share one cache, as on a build server. One that was killed does not stand in the way of the next.
- Missing peer dependencies are named also when nothing else is installed, and the advice about conflicting versions fits packages the project declares already.
- Install scripts change only the project that allows them. Before, every project with the same package got the changed files, also when a script failed.
- `nebra install` checks the files of packages with install scripts too, and says when they were changed in the store or after the scripts ran.
- With `linker = "copy"` a package keeps every directory when some of them are links to others.
- `nebra publish` and `nebra unpublish` without a login start it when the name has no scope and `--scope` is missing, instead of ending with an error.
- The warning about an outdated registry index is printed once per command.
- `nebra add`, `install` and `remove` recognize a repository however its address is written: `github:own/lib`, `https://github.com/own/lib.git`, `git@github.com:own/lib.git` and the name in the registry are one package and no longer a conflict.
- `http.download` and `nebra upgrade` give up when the server sends nothing for 60 seconds. They waited forever. A slow download that keeps sending may take as long as it needs.
- With `source = "."`, `is` and `match` with an interface and `reflect.Of` know the types of installed packages, which they missed without a message. A library built with `source = "."` and packages of its own has to be built again.

#### REPL, documentation and other commands

- The REPL waits for the end of every construct: `for` and `while` loops, classes with constructors and methods, long strings and comments used to run too early or never. `:reset` drops an unfinished input.
- Classes, enums, interfaces, extensions and `declare` statements last between the inputs of the REPL, with their types. `import` and `:load` work there with the modules and packages of the project.
- The REPL shows every value of an expression, prints text outside of ASCII, and names the input and its line in errors.
- Doc comments keep their Markdown, in the editor, in `.d.neb` files and in the pages of `nebra docs`, whose HTML renders it. Lists, code fences and paragraphs used to be joined into one line.
- `@param a The first` describes `a` instead of giving it the type `The`; the declared type is shown. `@throws`, `@field`, `@generic T text` and unknown tags are no longer dropped, and the text of a tag may go on in the next line.
- `nebra docs` shows class and interface members with their real return types, type parameters and modifiers, lists `export extend` blocks, and documents types-only packages.
- `nebra docs` fails with exit code 1 for a project with errors or without sources, and for unknown arguments. It used to write incomplete pages.
- `generate_docs = true` works: `nebra build` writes the pages to `docs/` in the output directory.
- A binary of `nebra compile` finds every module `nebra run` finds: directories with an `init.neb`, scoped packages, names with dots, relative imports, and modules whose names end alike, which used to be mixed up.
- `nebra compile` works on Linux distributions that ship their own .NET, creates the directory of `--out`, and always removes its temporary files.
- In a binary, `arg` is there without arguments too and takes any text, and errors name the `.neb` file and line.
- `nebra compile --aot` makes working binaries. The native Lua library is written next to them.
- `nebra migrate` leaves your own names such as `sensor.lux` or `FLUX_LIMIT` alone, keeps the bytes of files that are not UTF-8, does not follow symbolic links, and checks for conflicts before it changes anything.
- `nebra <command> --help` and `nebra help <command>` show the arguments and flags of a command instead of running it, and `nebra --version` works.
- Commands that take no arguments refuse them. `nebra init my-app` used to ignore the name.
- `nebra use` only accepts a build of Nebra, and a selected build that can no longer be started gives a message instead of a crash.
- `nebra upgrade` refuses unknown arguments, verifies the checksum of the download, and no longer replaces the `dotnet` program when Nebra was started from its sources.
- `nebra version` and `nebra help` look for a new release at most once a day, and never when their output is redirected.
- A template with a link to one of its own directories can be used by `nebra create`.
- Overloads have links of their own in the pages of `nebra docs`, and a package name such as `@scope/name` no longer breaks the header of the Markdown pages.
- The installers replace only the files of Nebra in a directory that exists already. `install.ps1` deleted everything in `NEBRA_INSTALL_DIR`, and closed the window on an error.
- `install.sh` no longer fails on slow connections while it looks up the newest version, and `install.fish` stops at the first failure.
- The installers and `nebra upgrade` say on a Mac with an Intel processor that there is no prebuilt version and how to build one.
- The installation guide names the right directories, shows where `NEBRA_VERSION` belongs, and how to uninstall Nebra completely. The quick start shows what the compiler prints.
- Pages `generate_docs` wrote for a module that is gone are removed by the next build.
- `nebra docs` no longer writes outside of its directory for a module declared with `../` in its name, and `:` in the name of a module becomes `-` in the name of its page.
- `nebra build` with `generate_docs` works for a package that holds only annotations.
- `nebra upgrade` on Windows replaces `neb.exe` as well. Versions up to 0.5.25 still replace only themselves, so after upgrading from one of them run `nebra upgrade --force` once, or `neb upgrade`.
- `nebra upgrade` ends with an error and exit code 1 when the program cannot be replaced, for example on a read-only file system, and no longer says that the update will land shortly.
- `nebra docs` documents names a module re-exports, and what a module returns: a class, a function or the members of its table (`function M.go()`, `M.version = "1.0"`). Such modules had an empty page or none.
- `nebra docs` of a types-only package lists every module once, shows what `export declare` declares and leaves out types marked `local`.
- `nebra init` works in a directory whose name holds a line break or another control character.
- `nebra create` says that the project was created for templates without a setup script too.
- The installer for Windows keeps variables such as `%USERPROFILE%` in the `PATH` of the user.
- An `extend` member declared again in the REPL replaces the earlier one. Using it was ambiguous (E4065). `:load` reads a changed file again when a class or an extension already uses it.
- A failed `nebra init` leaves no files behind, a failed `nebra create` no directories above the new one, and a failed `nebra migrate` puts the project back as it was.
- `nebra migrate` stops with exit code 1 when `lux.toml` cannot be read. It ignored the file and could change the output directory.
- The REPL reads an enum member written on its own, such as `paint(Green)` or `case Green`, as in a file. It was a global without a value, so the call got `nil` or reported E2007. A name that has a value in the session still means that value. ([REPL](toolchain/repl.md))
- In the REPL `new Missing()`, `class A extends Missing` and other uses of a type that does not exist, and `self` in a static function, are errors as in a file. `declare` can use the types of earlier inputs, and every overload of a declared function stays.
- `nebra docs` writes a page for a module that returns a function without a name, a call or a plain value. The entry has the name of the module and the comment above the `return`. The members of `return setmetatable(M, { ... })` are documented too.
- `nebra create`, `nebra add file:...`, `nebra build`, `nebra run` and `:load` in the REPL say when a path is a file instead of a directory or the other way around. They said that it does not exist.
- `nebra test --quiet` and `quiet = true` show the messages of the tests that fail, as `nebra test --help` says. Only their names were shown.
- An error object without a text is reported as `(error object is a table value)`, or with the name of its class, by `nebra run`, `nebra test` and compiled binaries. They showed an address such as `table: 0x55d0c8a3f2b0`. The REPL shows the field `message` of an error object like the others do.

#### Editor

- Rename changes every place the name is written at, in all files: behind `await`, in `catch (name)`, in default values, casts, `is`, `extend` blocks and `match` arms, in imports with `as`, and in every overload. It covers fields, methods, accessors, enum members, extension methods, type parameters and labels, together with their overrides, the interfaces they implement and the tables written for them. See [Rename](getting-started/editor-setup.md#rename).
- A rename that would break the program is refused with the reason: a keyword or an invalid name, a name that is taken, a name that belongs to a package or the standard library, or a field that is also read from an `any`.
- Find references lists the uses of members, and the uses of an import under another name.
- Hover and go to definition work in `extend` blocks, behind `await`, on the names of a `catch` and of an import with `as`. `super:method()` goes to the method of the parent, `self` to its class.
- A mistake inside of a chain of members or calls, such as `jit.opt.start("x")`, is reported once instead of three times, and long chains of calls with `.` no longer take the compiler seconds or minutes.
- Diagnostics in the editor show the code the command line prints, such as `E2001`, and its help and notes.
- Completion offers the members after `self.` and `super:` on a line of their own, and after a call, an index, a `new` or parentheses, and those of a module imported with `* as`. In a method it offers the parameters and variables of the method on an empty line too. An unfinished line elsewhere in the file does not get in the way.
- Completion offers what can be used at that place: static members after the name of a class and the others after an instance, methods after `:`, private and protected members only inside of the class. Nothing is offered in comments and strings.
- Signature help stays open behind a comma and without the closing parenthesis, over several lines and in arguments with strings. It lists every overload, with the one that fits the arguments selected.
- A character such as an emoji in the code is reported with its place instead of `Preparsing did not return a valid HIR file`.
- Every request of the editor is answered while the code is broken: an unfinished statement no longer hides the rest of the file, very long expressions and deep nesting no longer end the language server, and when the compiler itself fails the editor goes on with the last version it could read.
- Parameter hints name the parameters of the overload that is called, and none is shown for an argument that is not written yet.
- "Compile this file" writes the Lua of the file and of the modules it imports, as `nebra build <file>` does, and says where. Before, it reported success and wrote nothing.
- Mistakes in `nebra.toml` and in the files it `extends` are shown in the editor, and the last configuration that worked stays in use. Before, the editor went on with the defaults without a word. A changed file that `nebra.toml` extends is noticed.
- The error about an invalid `target` in `nebra.toml` names the line and column.
- The language server ends when the editor closes its input or is gone, so a crashed editor no longer leaves a server running. Requests after `shutdown` are refused, and `exit` without `shutdown` ends with exit code 1.
- Completion offers exactly the names the compiler finds at the cursor: no local that is declared further down, and the types declared in the blocks around it.
- "Go to implementation" and the type hierarchy work for generic classes and interfaces.
- Classes, interfaces and enums declared inside a function are in the outline and found by the symbol search.
- A source file that cannot be read, such as a broken link, no longer stops the language server from answering for the rest of the project.
- Renaming works in VS Code, Neovim and Zed: the language server answers the request these editors send before they ask for the new name. Names that come from the standard library, a declaration file or an installed package cannot be renamed.
- Semantic highlighting no longer shows types, interfaces, type parameters, methods and enum members written without their enum as variables. `get`, `set` and `operator` are keywords, functions called inside of an interpolated string are highlighted as functions, and a comment of several lines keeps its colour.
- The refactorings "Inline", "Extract to a local variable" and "Extract to a local function" are offered only where the program does the same afterwards. They used to move calls into loops or past each other, to read a variable after it had changed, to lose assignments, `defer` and type parameters, and to write code that did not compile.
- "Organize imports" keeps every import that is used, such as names that only appear after `is` and `as`, in `extend` or in the types of a function, and leaves code and comments on the same line, quotes and line endings alone. An import nothing of which is used stays as `import "module"` when loading the module does something.
- The import quick fix and auto-import add the name to an import that is written over several lines without changing its layout, and keep the line endings of the file.
- "Implement missing members" writes stubs that compile, indented like the class: with variadic parameters and with imports for the types of other modules. It is no longer offered for members a base class already has.
- The quick fix that turns `.` into `:` works with spaces and comments around the dot.
- VS Code: every language feature works after each start. Some of them, such as inlay hints, folding, rename or completion, used to be missing, different ones each time.
- VS Code: the next line is indented after everything that opens a block, such as `local f = function()`, `constructor()`, `get name()`, `try` and `extend string`, and no longer after blocks that end on the same line. `end)`, `})`, `until`, `catch` and `finally` move back on their own. Backticks are closed automatically.
- VS Code: highlighting follows the language. `\{` in an interpolated string and a string that is not closed yet no longer colour the rest of the file, `==`, `->`, `//`, `??`, `<<`, `>>`, `&`, `|` and `~` are operators of their own, methods in `obj:method()` are no types, and `get`, `set`, labels and attributes such as `<const>` are highlighted.
- VS Code: the command palette shows `Nebra: Compile this file` without repeating `Nebra:`.
- The editor completes the names a declared module passes on.
- Two builds at the same time in one process, such as in the editor, no longer fail now and then while an annotation runs.
- Hover, completion and rename tell the name of a class or enum from a value of it.
- Hover, "Go to definition" and the call hierarchy use the overload a call picks also when the function comes from another file or a declaration: through named imports, `import * as`, default imports, methods, constructors and extensions. A hover on a class or interface shows every overload of its methods.
- Completion puts the members of an enum first wherever a value of the enum is expected: assigned to a field or `self.color`, compared, passed, returned, as a default, after `??`, in a `match` and in tables, lists and maps.
- The language server keeps showing errors while a name is not written yet, such as in `function :foo() end`. It lost all of them (EFFFB). A missing name no longer causes further errors besides the one about the syntax.
- The language server no longer ends when a function or variable is named `self`. "Go to definition" finds a variable of this name, as in `local self = setmetatable({}, Class)`.
- The language server ends on `exit` at any time, with exit code 1 without a `shutdown` before it. A request before `initialize` is answered with its `id`, and a second `initialize` is refused.
- Highlighting of a part of a file (`textDocument/semanticTokens/range`) is no longer shifted.
- The outline stays while a name in the file is missing. A block that ends with a string over several lines can be folded, and errors and symbols that end with one end in the right line. A string that is not closed is marked in its own line only.
- "Organize imports", "Extract" and "Inline" are not offered while a file has syntax errors. "Organize imports" used to remove names that were used behind the mistake.
- Names a package exports are not renamed while a file of the package is open.
- "Implement missing members" is offered with `strict_nil` also when the interface has a field that must not be nil.
- The quick fixes for a value that may be nil are right at the start of a statement, where `(value!)` called the end of the line above, and on the left side of an assignment, where `?.` is not possible. The fix that turns `.` into `:` drops the receiver of `value.method(value)`. The fix that changes an annotation imports the type and turns `string` into `string?` for `nil`.
- The editor analyzes all files of a project whose output directory holds its sources, such as `output = "."`.
- "Extract to a local variable" is no longer offered for an expression that a check in the same statement protects, such as `power < 3` in `if power == nil or power < 3`. It moved the expression in front of the check, where it failed. "Inline" no longer moves an expression that may fail past other code.
- Rename changes the ids given to `reflect` together with the class, interface, enum, function or member they name, such as `reflect.get("main::Person")`. It is refused where an id is put together at runtime and may be the one of the renamed name.
- Rename refuses the key of a table typed `any` or `table` when the table is used as a typed value elsewhere. It changed only the key and broke the program. Uses through the same variable are renamed along.
- Rename refuses the key of a map, such as `a1` in a `{ [string]: string }`. Such keys are data, which the program can list or put together.
- Members of a class with `operator []` can be renamed when the program uses `grid[2]`. A number never names a field.
- "Go to definition", references, highlights and rename of a variable in a `match` arm concern that arm, also when other arms use the same name.
- "Implement missing members" is offered for methods with default values and writes them. It also keeps `protected`, type parameters and the names of variadic parameters, writes the overloads that are missing, and adds the setter or getter a field of an interface still needs.
- Hover and signature help show type parameters with their bounds, such as `swap<T, U extends Named>(first: T, second: U)`, for functions, methods, constructors, extensions, classes and interfaces. The hover of a class lists its setters, and a function that returns `value is string` is shown with it.
- Rename refuses an enum member or an export the program compares as text with the names `pairs` gives, and the key of a table the program puts into `_G` or `package.preload` for a `declare` with a member of the name.
- Signature help shows the class that is created as the result of an inherited constructor, not the one that declares it.
- The language server offers "Extract" and "Inline" in projects with several files. They disappeared as soon as another file declared a type.
- Rename accepts a new name for a global function that only a parameter in the declarations of a library has, such as `value`. It refuses the name of a `declare class` or `declare enum` of the host, which it took before.
- Quick fixes write `override`, `abstract`, `export` and `local` where they belong next to `async`, `sealed`, `static`, annotations and doc comments. "Mark the method 'override'" gave `async override function`, which does not parse.
- The language server uses the last of several changes an editor sends at once, not the first.
- Signature help appears for a method of a literal, such as `("x"):rep(`, also below another line and at the start of a function.
- While a line is unfinished, the editor adds no messages that only follow from it, neither in the file itself nor in the files that import it. The messages that were there before stay. ([Editor Setup](getting-started/editor-setup.md))
- The hover shows the side a declaration gets from `[sides]` in `nebra.toml` or from the `declare module` around it, not only that of its own `@side`.
- Hover, go to definition and go to type definition work on the keys of a table literal and lead to the field they fill, also for quoted keys such as `["name"]`, for `order["name"]`, `Pick<Order, "name">` and the fields of `Partial<Order>`. Tables with the same fields lead to their own keys and types, not to those of the first one in the program.
- In an annotation file the second parameter of `apply` is a parameter of its own for hover, references and rename. It was mixed up with the last field it has.
- The names of arguments in an annotation, as in `@tag(caption = "x")`, have a hover, a definition and references.
- A documentation comment belongs only to the first declaration of the line below it, in the editor, in `nebra docs` and in generated declaration files. The members of `enum Level Low High end` took over the comment of the enum. An annotation of several lines no longer separates a comment from its declaration.
- The hover knows the getters and operators of an `extend` block, operators of classes, static fields, type parameters and labels. Type parameters have a definition.
- The outline, the workspace symbols and the call hierarchy show getters and operators of an `extend` block as what they are, and the call hierarchy finds where operators and those getters are used. It showed names such as `__add`.
- A parameter of a function type without a name, as in `(string) -> number`, is no longer shown as `arg0` in hovers, inlay hints and signature help.
- Completion offers types in the key of a map type, in the type arguments of a call or a `new`, in types of several lines, after `instanceof` and `extend` and in lists of interfaces. It offers none in long texts such as `[[up: n]]`, and no annotations in texts.
- Completion and signature help for the arguments of an annotation work when they take several lines.
- The language server notices packages that `nebra install` puts into the project while a file is open.

## 0.5.25 (2026-12-30)

### Breaking

- `export function` no longer creates a global as well. Two modules exporting the same name used to overwrite each other's function. Code that reached such a function without importing it, such as a plain Lua file, has to import it, or the function has to be declared without `export`.
- An `override` has to fit the method it replaces: the same parameter types, apart from added optional ones, a return type that fits, and `async` on both or neither. Other parameter types used to add an overload silently, and another return type failed at runtime. See [Override](language/classes.md#override).
- `allow_any = false` is enforced: `any` as a type and locals inferred as `any` are errors. `preset = "strict"` turns it off as documented; set `allow_any = true` under `[rules]` to keep using `any` with the preset.
- `goto` is an error on Lua 5.1, which does not have it. It used to be left out of the output.

### Fixed

- The `[rules]` of a project win over `preset` and `extends`. A rule set to its default value, such as `strict_nil = false`, used to be ignored.
- `is`, `instanceof` and `typeof` recognize the base classes of a class with accessors.
- An annotation file can declare its function as `export local function apply`.

## 0.5.24 (2026-11-10)

### Breaking

- An import of a module that runs on a side the importing file does not run on is an error under `[sides]`, as it would fail at runtime on that side. `import type` stays allowed. ([#231](https://github.com/nebra-lang/nebra/issues/231))
- The variables of `for ... in ipairs(t)` and `pairs(t)` take the types of `t`, and values declared before a class are checked inside its fields, constructors and methods. Both were `any`, so code that was wrong can now report errors. ([#236](https://github.com/nebra-lang/nebra/issues/236), [#232](https://github.com/nebra-lang/nebra/issues/232))
- `nebra build` removes what earlier builds left in the output directory; `--no-clean` keeps it. A directory that is not one of its own, such as the project root or one containing the sources, is left alone with a warning. ([#230](https://github.com/nebra-lang/nebra/issues/230))

### Added

- Runtime errors of `nebra run` and failures of `nebra test`, tracebacks included, name the `.neb` file and line instead of the generated Lua. ([#238](https://github.com/nebra-lang/nebra/issues/238))
- `source_maps = true` writes a `.lua.map` next to every generated file, mapping its lines to the `.neb` source, so a host can translate tracebacks. ([#229](https://github.com/nebra-lang/nebra/issues/229))
- Parameters of function types can be named, in any number: `(entity: number, value: string?) -> nil`. ([#237](https://github.com/nebra-lang/nebra/issues/237))
- [`contract`](language/contracts.md) declares a strict interface: a table with any other field is a type error, and fields can carry the rules `@range`, `@integer`, `@length`, `@nonEmpty` and `@pattern`, checked for literals at compile time and by `is` and `match` at runtime. ([#234](https://github.com/nebra-lang/nebra/issues/234))

### Fixed

- A method without a return type takes it from its body, like a function does, instead of reporting its `return` as returning a value from a function that returns `nil`. ([#235](https://github.com/nebra-lang/nebra/issues/235))
- Classes, interfaces and enums of one name in different files are different types. They used to be merged, so the members of one were accepted on the other, even with an explicit import. ([#233](https://github.com/nebra-lang/nebra/issues/233))

## 0.5.23 (2026-11-09)

### Added

- `import "models/*.neb"` imports every matching file, like one side-effect import per file; `**` reaches nested directories. ([#228](https://github.com/nebra-lang/nebra/issues/228))
- Completion and the import quick fix offer the exports of installed packages from `nebra_modules/`, as `import { Model } from "nanos-orm"`, and the types of the other modules of a `runtime_global` package through `import type`. ([#227](https://github.com/nebra-lang/nebra/issues/227))

### Fixed

- The exports of other files are completed from the start of a word. A request sent before its first letter, such as after a space, left them out, and editors kept filtering that list, so they never appeared. ([#227](https://github.com/nebra-lang/nebra/issues/227))
- The import quick fix finds every exported declaration, such as `export abstract class`, and no longer suggests a file that only mentions the name in an `export local` line. Adding a name no longer merges it into an `import type` or `export { } from` line. ([#227](https://github.com/nebra-lang/nebra/issues/227))

## 0.5.22 (2026-11-09)

### Added

- `operator []` and `operator []=` work on classes created through `@overrideInherit` when the annotation names the methods of the host with `index` and `newindex`, so in nanos world they run as the `index` and `newindex` hooks of an inherited class. ([#225](https://github.com/nebra-lang/nebra/issues/225))
- The builtin annotation `@overrideIs("template")` lets a class decide how `is`, `instanceof` and type patterns test against it and the classes extending it, which in nanos world go through `IsA`. ([#225](https://github.com/nebra-lang/nebra/issues/225))

## 0.5.21 (2026-11-09)

### Added

- The builtin annotation `@overrideInherit("template")` lets a declared class decide how classes extending it are created, for hosts with their own inheritance: such a class is created through the template, constructs through `Constructor`, reaches the host through `self.Super` and is spawned like its base. With it, `class Crate extends Prop` works in nanos world through `Prop.Inherit`. ([#224](https://github.com/nebra-lang/nebra/issues/224))

## 0.5.20 (2026-11-05)

### Fixed

- Completion works in Zed and other clients that require a title on every command: functions completed as a call no longer send their command without one, which made Zed drop the whole list. ([#223](https://github.com/nebra-lang/nebra/issues/223))

## 0.5.19 (2026-10-29)

### Added

- The utility types `Partial`, `Required`, `Pick` and `Omit` are declared in the standard library with the new `declare type Name<T>` form, so they are completed, hovered and documented. ([#221](https://github.com/nebra-lang/nebra/issues/221))
- Completion knows where a type is written: after `:`, `->`, `extends`, `implements`, `keyof`, `as` and `is`, inside type arguments, unions and function types it offers only types and `keyof`, and completes a generic type with its type argument list. ([#221](https://github.com/nebra-lang/nebra/issues/221))
- The keys of `Pick<User, |>`, `Omit<User, |>` and `User[|]` complete as the field names of `User`, and a value whose type takes literals, such as `keyof Events` or `"fill" | "line"`, completes with those literals first, also inside a string being typed. ([#221](https://github.com/nebra-lang/nebra/issues/221))
- The code between the braces of an interpolated string is highlighted like code, and completes values, members and the keywords an expression can use; the text around it completes nothing. ([#222](https://github.com/nebra-lang/nebra/issues/222))

### Fixed

- Hover, go to definition and diagnostics find the code inside an interpolated string, which used to be placed at the start of the file. ([#222](https://github.com/nebra-lang/nebra/issues/222))
- `sealed`, `keyof`, `try`, `catch` and `finally` are highlighted as keywords, also after a `:` in a type annotation, while a keyword used as a member name, such as `promise:catch(...)`, is highlighted as a plain name. ([#219](https://github.com/nebra-lang/nebra/issues/219))
- A file of the standard library opened from the compiler's sources, such as `stdlib/test.d.neb`, takes the place of its embedded copy instead of declaring its names twice, and hovering a `declare module` shows the module with its members. ([#220](https://github.com/nebra-lang/nebra/issues/220))

## 0.5.18 (2026-10-28)

### Added

- `function a.b(...)` takes the types of unannotated parameters from the field `b`, like an assignment of a function literal does, so `function love.update(dt)` types `dt`. ([#215](https://github.com/nebra-lang/nebra/issues/215))

### Fixed

- A package published since the registry index was cached is found right away: a name the cached index does not have refreshes it. ([#217](https://github.com/nebra-lang/nebra/issues/217))
- `function T:method(...)` declares `self`, typed as `T`, and takes the types of its parameters from the member `method` of `T`; a parameter named like a type no longer hides the type in its annotation; a declared class needs no `super()` call. ([#216](https://github.com/nebra-lang/nebra/issues/216))
- An overload taking a union of literals, such as `mode: "fill" | "line"`, is picked for a literal argument, and a call no overload takes is reported with the overloads there are. ([#214](https://github.com/nebra-lang/nebra/issues/214))

## 0.5.17 (2026-10-28)

### Added

- A `declare interface` whose name is already declared as an interface adds its members to it, so a declaration file can extend an interface another one declares, such as the standard library's `MathLib`. ([#213](https://github.com/nebra-lang/nebra/issues/213))

### Fixed

- A missing member of an interface or enum is reported as such instead of as a type that cannot be indexed. ([#213](https://github.com/nebra-lang/nebra/issues/213))

## 0.5.16 (2026-10-28)

### Breaking

- `try`, `catch` and `finally` are keywords and can no longer name a variable or function; they still work as member names, such as `promise:catch(...)`. ([#181](https://github.com/nebra-lang/nebra/issues/181))

### Added

- Utility types `Partial<T>`, `Required<T>`, `Pick<T, K>` and `Omit<T, K>` make a struct type from the fields of a struct, class or interface. ([#210](https://github.com/nebra-lang/nebra/issues/210))
- Completion puts what fits the expected type first: the members of an expected enum as the shorthand, then values and functions of that type, in an annotated local, an argument, an assignment, a `return`, a comparison, a `match` case and a field or element of a table literal. ([#211](https://github.com/nebra-lang/nebra/issues/211))
- `target = "luajit"` is accepted as another name for `"jit"`. ([#209](https://github.com/nebra-lang/nebra/issues/209))
- `try ... catch (err) ... finally ... end`. A `return` inside `try` or `catch` returns from the enclosing function, `try` without `catch` raises the error again after `finally`, and a bare `try ... end` ignores it. ([#181](https://github.com/nebra-lang/nebra/issues/181))
- A member of an enum may be written without the enum where a value of that enum is expected: `local color: Color = Red`, as an argument, in an assignment, a `return`, a comparison, a `match` case or a table field. ([#165](https://github.com/nebra-lang/nebra/issues/165))
- A class may declare several constructors with different parameter types. `new` and `super(...)` pick the one the arguments fit, at compile time where it is known and through `new` at runtime otherwise. ([#182](https://github.com/nebra-lang/nebra/issues/182))

### Fixed

- An empty table literal fits a struct type whose fields are all optional, and a missing field of a struct is reported with the fields it has. ([#210](https://github.com/nebra-lang/nebra/issues/210))
- A half-written `case` of a `match` no longer drops the whole file from the language server, which left it without completion, hover and diagnostics. ([#211](https://github.com/nebra-lang/nebra/issues/211))
- A `nebra.toml` that cannot be read, such as one with an unknown `target`, stops the build instead of building with every setting at its default. ([#209](https://github.com/nebra-lang/nebra/issues/209))

## 0.5.15 (2026-10-27)

### Breaking

- The members of a generic class or interface now have the type arguments of the instantiation they are used through, so a mismatch such as `local name: string = new Box(1).value` is an error where the erased `T` let it pass before. ([#204](https://github.com/nebra-lang/nebra/issues/204))

### Added

- Generic classes and interfaces are fully substituted: each instantiation such as `Box<number>` has its type arguments filled into its fields, methods, getters, operators, base class and interfaces, `new` infers them from the constructor's arguments, and an instantiation fits another of the same class when its type arguments do. ([#204](https://github.com/nebra-lang/nebra/issues/204))
- `is` and `instanceof` against an instantiation, such as `value is Box<number>`, compare the type arguments at runtime. A generic class without type arguments, `value is Box`, matches every instantiation. ([#204](https://github.com/nebra-lang/nebra/issues/204))
- Generated declaration files keep type parameters with their bounds and the type arguments of `extends` and `implements`. ([#203](https://github.com/nebra-lang/nebra/issues/203))
- Literal types such as `"fast" | "slow"`, `1 | 2` and `true`, `keyof T` and indexed access types `T[K]`, so an event map types each callback by the name it is registered under. Interface and struct fields may be named by a string such as `"user:login"`. ([#206](https://github.com/nebra-lang/nebra/issues/206))
- A function literal without parameter annotations takes its parameter types from the function type it is passed or assigned to. ([#207](https://github.com/nebra-lang/nebra/issues/207))

### Fixed

- A generic method implementing a generic interface method is compared with it key by key, a union fits a union holding each of its members, and errors in code an annotation generates point at the annotation. ([#208](https://github.com/nebra-lang/nebra/issues/208))
- `nebra test` no longer hangs when a test directory contains a link back to the project, such as a fixture's `nebra_modules/` linking to the package it tests. The CLI walks directories like the language server does, without following directory links or entering `nebra_modules/`, and test discovery skips nested projects that have their own `nebra.toml`. ([#205](https://github.com/nebra-lang/nebra/issues/205))

## 0.5.14 (2026-10-27)

### Breaking

- A generic class or interface used without its type arguments, such as `Box` instead of `Box<number>`, is an error, in annotations as well as in `extends` and `implements`. ([#190](https://github.com/nebra-lang/nebra/issues/190))
- Inside the body of a generic function, class, method or interface default, a type parameter only accepts a value of itself and fits only what its bounds fit, so `local value: T = 0` or `a + b` on unbounded `T` values are errors. Call sites still infer type parameters as before. ([#177](https://github.com/nebra-lang/nebra/issues/177))
- Member names Nebra reserves are errors: the metamethods `operator` declares (`__add`, `__eq`, `__len`, ...), `__index`, `__newindex`, `__name`, `__interfaces`, `__metatable` and names starting with `__nebra`, `__get_`, `__set_`, `__op_` or `__ext_`. `__tostring`, `__close`, `__gc`, `__pairs` and `__call` stay allowed. ([#198](https://github.com/nebra-lang/nebra/issues/198), [#187](https://github.com/nebra-lang/nebra/issues/187))
- A class written in Nebra, its constructor and its methods cannot be replaced from outside (`A = ...`, `function A.new() end`). ([#201](https://github.com/nebra-lang/nebra/issues/201))
- A second constructor in a class is an error instead of silently replacing the first. ([#185](https://github.com/nebra-lang/nebra/issues/185))
- `super()` outside a derived class's constructor is an error instead of producing invalid Lua. ([#194](https://github.com/nebra-lang/nebra/issues/194))
- Two unrelated interface defaults for the same method must be resolved by overriding it in the class. ([#188](https://github.com/nebra-lang/nebra/issues/188))
- Operators, constructors and getters/setters cannot declare type parameters, and operators other than `()` cannot declare several return values. ([#199](https://github.com/nebra-lang/nebra/issues/199), [#200](https://github.com/nebra-lang/nebra/issues/200))
- A getter takes no parameters, a setter exactly one, and a property with only a setter cannot be read. ([#177](https://github.com/nebra-lang/nebra/issues/177))

### Added

- Code that runs while a file loads and reaches a class, function or `extend` block defined further down the same file is an error, including `class B extends A` above `A`, which left `B` without `A`'s methods. ([#154](https://github.com/nebra-lang/nebra/issues/154))
- Under `strict_nil`, an instance field whose type does not allow nil must be initialized by a default value or on every path of the constructor. ([#186](https://github.com/nebra-lang/nebra/issues/186))
- `sealed class` prevents a class from being extended. ([#180](https://github.com/nebra-lang/nebra/issues/180))
- `local constructor` limits creating instances to the class itself, for factories and singletons. ([#173](https://github.com/nebra-lang/nebra/issues/173))
- A warning for an extension that is never used because the extended type has a member of the same name. ([#189](https://github.com/nebra-lang/nebra/issues/189))

### Changed

- Expressions made only of literals are computed while compiling and written as their result, with Lua's integer and float semantics. ([#19](https://github.com/nebra-lang/nebra/issues/19))
- A derived class whose constructor only creates the base instance compiles to a single `return setmetatable(Base.new(...), Class)`, and `...` is forwarded only when the inherited constructor takes parameters. ([#195](https://github.com/nebra-lang/nebra/issues/195))
- A subclass copies only the metamethods its base classes actually declare; the copying loop is left out when there are none. ([#192](https://github.com/nebra-lang/nebra/issues/192))

### Fixed

- A subclass keeps `__tostring`, `__call`, `__close` and `__pairs` declared as methods on its base class; before, only operator metamethods were carried over. ([#192](https://github.com/nebra-lang/nebra/issues/192))
- The named varargs example in the documentation uses the named parameter. ([#169](https://github.com/nebra-lang/nebra/issues/169))
- Warnings of a successful build are printed. ([#202](https://github.com/nebra-lang/nebra/issues/202))
- A constructor ending in varargs accepts any number of further arguments. ([#197](https://github.com/nebra-lang/nebra/issues/197))
- Loop variables take the types the iterator returns, so `for _, v in next, values` no longer types `v` as possibly nil. ([#171](https://github.com/nebra-lang/nebra/issues/171))
- A table keyed by numbers, such as `{ [1] = n }`, fits an array type. ([#179](https://github.com/nebra-lang/nebra/issues/179))

## 0.5.13 (2026-10-25)

### Fixed

- Packages from a repository subdirectory are installed without the subdirectory's prefix and under a store path of their own, so their `nebra.toml` and dependencies are read again. ([#164](https://github.com/nebra-lang/nebra/issues/164))

## 0.5.12 (2026-10-25)

### Fixed

- A class operator picks the overload whose parameter takes the right operand, and reports operands no overload takes. ([#162](https://github.com/nebra-lang/nebra/issues/162))
- A class operator taking a string wins over string concatenation, in type checking and in the generated Lua. ([#163](https://github.com/nebra-lang/nebra/issues/163))

## 0.5.11 (2026-10-25)

### Added

- Index, index assignment and call operators (`operator []`, `operator []=`, `operator ()`) for classes and extensions. ([#158](https://github.com/nebra-lang/nebra/issues/158))

### Fixed

- An optional function type no longer shares its key with a function returning an optional value, which crashed the compiler. ([#160](https://github.com/nebra-lang/nebra/issues/160))
- Table literals fit struct types and interfaces by their fields; fields typed `T?` may be left out. ([#161](https://github.com/nebra-lang/nebra/issues/161))
- A subclass with getters but no constructor of its own keeps its getters and inherited methods. ([#159](https://github.com/nebra-lang/nebra/issues/159))

## 0.5.10 (2026-10-20)

### Breaking

- `..` between two numbers is an inclusive range instead of a concatenation; `1.` is no longer a number literal. ([#153](https://github.com/nebra-lang/nebra/issues/153))
- Extensions are local to their module; `export extend` shares them with importing modules. ([#149](https://github.com/nebra-lang/nebra/issues/149))

### Added

- Getters, operators and `export extend` for type extensions, and member access on number literals such as `1.hour`. ([#149](https://github.com/nebra-lang/nebra/issues/149))

### Fixed

- Overloads of the same arity are told apart by their parameter types, the known overload is called directly, and duplicate signatures are reported. ([#150](https://github.com/nebra-lang/nebra/issues/150), [#151](https://github.com/nebra-lang/nebra/issues/151), [#152](https://github.com/nebra-lang/nebra/issues/152))

## 0.5.9 (2026-10-17)

### Added

- `super:method()` calls the overridden method of the base class. ([#148](https://github.com/nebra-lang/nebra/issues/148))
- Type arguments of generic calls are inferred, and bounded type parameters get the members of their bounds. ([#145](https://github.com/nebra-lang/nebra/issues/145))
- `nebra publish`, `unpublish`, `scope` and `login` for the package registry. ([#135](https://github.com/nebra-lang/nebra/issues/135), [#136](https://github.com/nebra-lang/nebra/issues/136), [#137](https://github.com/nebra-lang/nebra/issues/137))
- `import_path = "root"` writes imports of own modules as their path from the output root. ([#133](https://github.com/nebra-lang/nebra/issues/133))
- Packages load through a runtime global, and `export { ... } from` re-exports names. ([#127](https://github.com/nebra-lang/nebra/issues/127))
- Type imports may form cycles, top-level classes and local functions are hoisted, and loops iterate values through their `iterator()` method. ([#124](https://github.com/nebra-lang/nebra/issues/124), [#125](https://github.com/nebra-lang/nebra/issues/125), [#126](https://github.com/nebra-lang/nebra/issues/126), [#130](https://github.com/nebra-lang/nebra/issues/130))
- `nebra create` from local setup scripts and template directories.

### Fixed

- `defer` works like Go: arguments are evaluated when reached, each loop pass defers its own call and deferred calls run on errors. ([#134](https://github.com/nebra-lang/nebra/issues/134))
- Local dependencies skip links, nested projects and build output when hashed and loaded. ([#146](https://github.com/nebra-lang/nebra/issues/146), [#147](https://github.com/nebra-lang/nebra/issues/147))
- Further fixes for map types, method scopes, deep annotation targets, keyword method names, syntax errors in imported modules, `while` narrowing, empty table arguments, `from` and `operator` as contextual keywords, untyped locals, class annotations and async errors. ([#122](https://github.com/nebra-lang/nebra/issues/122)–[#144](https://github.com/nebra-lang/nebra/issues/144))
