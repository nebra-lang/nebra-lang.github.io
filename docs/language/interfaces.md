---
sidebar_position: 10
title: "Interfaces"
description: "Type contracts, interface inheritance, default methods and implements."
---

# Interfaces

Interfaces define type contracts. They are compile-time only and emit **no Lua code**.

## `method` and `function` Members

An interface member is declared with either `method` or `function`, and the keyword decides
how it is called:

- **`method`** declares an instance method. It receives the value it is called on as `self`,
  so it is called with a colon: `value:area()`. Calling it with a dot is rejected
  (E402E), because `.` would not pass the receiver.
- **`function`** declares a plain function member, called with a dot: `value.describe()`. This
  is how module-shaped declarations are written, such as the stdlib's `declare interface
  StringLib` together with `declare string: StringLib`, whose members are called as
  `string.upper(s)`.

```nebra
interface Shape
    method area(): number
    function describe(): string
end

local function report(shape: Shape): nil
    print(shape:area())
    print(shape.describe())
end
```

In both cases the parameter list is the whole contract: `self` is never written in an
interface signature. `method` is a contextual keyword - it only has this meaning at the start of an interface
member and stays usable as a name everywhere else.

A class implements each kind of member with what is called the same way:

| Interface member | Implemented by |
|---|---|
| `method area(): number` | An instance method, `function area(): number` |
| `function describe(): string` | A `static function describe(): string`, or a field of the type `() -> string` |
| `name: string` | A field, or a getter and setter. A getter alone implements a field the class cannot change, which is an error. A field typed `T?` may be left out |

```nebra
class Circle implements Shape
    radius: number = 1

    function area(): number
        return 3.14 * self.radius ^ 2
    end

    static function describe(): string
        return "a circle"
    end
end
```

Implementing a `function` member with an instance method is an error, since `value.describe()` passes no `self`.
For the same reason its default cannot use `self`, and calling it with a colon is an error.

## Defining an Interface

```nebra
interface Printable
    method toString(): string
end

interface Drawable
    method draw(): void
    method hide(): void
    visible: boolean
end
```

A field whose name is no identifier, such as an event name, is written as a string and read with an index:

```nebra
interface AppEvents
    "user:login": (LoginEvent) -> nil
    tick: (number) -> nil
end

local login = events["user:login"]
```

Together with [`keyof` and indexed access types](./types.md#keyof-and-indexed-access-types) such an interface types an event map.

## Interface Inheritance

Interfaces can extend other interfaces:

```nebra
interface Serializable
    method toJson(): string
end

interface Storable extends Serializable
    method save(): void
    method load(): void
end
```

A class, an enum or a [contract](./contracts.md) cannot be extended by an interface (E406B).

An interface may declare a member again, with a type that fits the one it extends: `kind: "circle"` for
`kind: string`, or a method with a narrower result. Any other type is an error (`E40B5`), and so are two extended
interfaces that disagree about a member. The same goes for contracts, and for `declare interface` blocks of the same
name, which are merged:

```nebra
interface Named
    name: string
end

interface Numbered extends Named
    name: number                 -- error E40B5
end
```

## Implementing Interfaces

Classes declare which interfaces they implement:

```nebra
class Document implements Printable, Serializable
    content: string

    constructor(content: string)
        self.content = content
    end

    override function toString(): string
        return self.content
    end

    override function toJson(): string
        return '{"content":"' .. self.content .. '"}'
    end
end
```

The compiler checks that all methods and fields are present, those of the interfaces an interface extends
included, and that their types fit. Every overload of a method has to be there, a class may
[add others](./classes.md#overloads-of-inherited-methods), and a method is `async` exactly
when the interface says so. A field has the type the interface gives it, not a narrower one: `kind: "circle"` does
not implement `kind: string`, as code holding the interface may set it to any string (`E4017`). Missing members
produce an error:

```
Error: Class 'Document' does not implement interface member 'save' from 'Storable'
```

An interface only exists while compiling. Its name is written where a type is, after `:`, `is` and `implements`, and
is no value: `print(Drawable)` or `Drawable.draw()` is an error (`E4069`), and the same goes for
[contracts](./contracts.md) and type parameters. A `declare interface` describes something the host provides, so its
name can be used. [`reflect.Of(Drawable)`](../advanced/reflection.md) describes an interface at runtime.

## Multiple Interfaces

```nebra
class Widget implements Drawable, Printable, Serializable
    -- must implement all methods from all three interfaces
end
```

## Tables as Interfaces

A table literal fits an interface when it holds every field the interface and the interfaces it
extends declare, with fitting values, and a function for each of their methods. The function of a
`method` gets the table as its first parameter, usually called `self`. A field typed `T?` may be left out:

```nebra
interface Point
    x: number
    z: number?
end

function distance(p: Point): number
    return math.sqrt(p.x * p.x + (p.z ?? 0) ^ 2)
end

distance({ x = 3, z = 4 })    -- 5
distance({ x = 3 })           -- z is optional
```

A plain table has no class to supply a default method, so it must provide every method itself.

A table may have fields beyond the ones an interface asks for. To reject those, and to check values, use a [contract](./contracts.md).

## Exported Interfaces

```nebra
export interface Plugin
    method init(): void
    method destroy(): void
    name: string
end
```

## Default Methods

An interface method **with a body** is a *default*: implementing classes inherit it
automatically and only need to override it when they want different behavior. Methods
**without** a body remain abstract and must be implemented.

```nebra
interface Greetable
    name: string
    -- abstract: every implementer must provide this
    method fullName(): string
    -- default: implementers get this for free
    method greet(): string
        return "hi, I'm " .. self:fullName()
    end
end

class Person implements Greetable
    name: string
    constructor(name: string) self.name = name end
    function fullName(): string return self.name end
    -- no greet(): inherits the default
end

class Robot implements Greetable
    name: string
    constructor(name: string) self.name = name end
    function fullName(): string return "unit-" .. self.name end
    override function greet(): string          -- opt out of the default
        return "BEEP " .. self:fullName()
    end
end
```

Inside a default, `self` refers to the implementing instance, so a default may call other
(abstract or default) interface methods and read interface fields. Defaults declared on a
base interface are inherited through `extends`. At compile time the default body is copied
onto each implementing class that does not override it - no runtime library, no shared state.
A default may also use what the file of its interface has, such as a local function or an import.
A class in another file then calls the default in the module of the interface instead of copying it.

When two implemented interfaces both provide a default for the same method, the more specific one
wins if one interface extends the other, also over a default a base class took over, and the same default
reached through two paths is fine.
Two unrelated defaults are an error: the class must override the method and decide what it does.
