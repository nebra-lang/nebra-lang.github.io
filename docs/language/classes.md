---
sidebar_position: 9
title: "Classes & OOP"
description: "Constructors, inheritance, abstract, override, protected, static, getters and setters, operator overloading."
---

# Classes & OOP

Nebra provides TypeScript-like classes that compile to idiomatic Lua metatable patterns.

## Basic Class

```nebra
class Animal
    name: string
    age: number = 0

    constructor(name: string, age: number)
        self.name = name
        self.age = age
    end

    function speak(): string
        return self.name .. " makes a sound"
    end

    static function create(name: string): Animal
        return new Animal(name, 0)
    end
end
```

### Instantiation

```nebra
local a = new Animal("Rex", 5)
a:speak()                         -- instance method (colon syntax)
Animal.create("Buddy")            -- static method (dot syntax)
```

`new Animal(args)` compiles to `Animal.new(args)`.

> **Always use `new` for construction.** Nebra requires `new ClassName(args)` to
> create an instance - even when the underlying runtime expects a
> different call shape (e.g. `ClassName(args)` without a method qualifier).
> The [`@overrideCtor`](../advanced/annotations.md#compiler-builtins) builtin rewrites
> the **codegen** to match the runtime's convention, but the **source** must
> still write `new`. A bare `ClassName(args)` is parsed as a function call
> and rejected by the type checker (`expected 'function', but got 'class Animal'`).
> This makes the constructor call site visually distinct from every other
> function call and keeps the parser unambiguous.

A constructor is written without `function`. `function constructor()` declares an ordinary method with that
name, which `new` does not call, so it is a warning (`E407B`).

The name of a class is a value as well: the class itself, with its static members. It can be kept in a variable, held
in a table or passed on, but it is not one of its instances, so it does not fit where one is expected:

```nebra
local function rename(animal: Animal, name: string): nil
    animal.name = name
end

local kinds = { animal = Animal }
local Kind = kinds.animal
print(Kind == Animal)             -- true
print(Kind.create("Bo").name)     -- Bo
rename(new Kind("Rex", 5), "Bo")
-- rename(Animal, "Bo")           -- E2001: expected 'Animal', but got 'class Animal'
-- rename(Kind, "Bo")             -- E2001 as well
-- print(Kind.name)               -- E4063: 'name' is a field of the instances of 'Animal'
```

A variable, a field, a table, a list or a function result without a declared type knows the class it holds, so all of
this works through it as through the name of the class: static members, `new` with the class in a variable, comparing,
and the errors for members only an instance has. A variable that starts with a class can be assigned a subclass of it.

The type of a class itself cannot be written. `any`, `table` and a type parameter take a class, and so does an
interface the class [implements](./interfaces.md), or a table type, whose members are all static members of the class. A type
parameter with a bound such as `T extends Animal` stands for instances, so it does not take `Animal` itself (E4022). The
[declaration file](declarations.md#auto-generation) of a library writes `table` for a value that holds one, so
a project using the library reads its static members through it but creates instances with the name of the class.

### Lua Output

```lua
local Animal = {}
Animal.__index = Animal
Animal.__name = "Animal"

function Animal.new(name, age)
    local self = setmetatable({ age = 0 }, Animal)
    self.name = name
    self.age = age
    return self
end

function Animal:speak()
    return self.name .. " makes a sound"
end

function Animal.create(name)
    return Animal.new(name, 0)
end
```

## Fields

```nebra
class Config
    -- Instance field (on every instance)
    timeout: number = 30

    -- Static field (on the class table itself)
    static version: string = "1.0"

    -- Private field (on every instance, reachable only inside this class)
    local internalCounter: number = 0

    -- Protected field (on every instance, reachable in this class and its subclasses)
    protected debugMode: boolean = false
end
```

A default is evaluated for every new instance, so `items: string[] = {}` gives each its own list. There is no `self` in
it yet (`E2013`), also not that of a method around the class; keep that one in a local variable. A static
field is read and written through the class: `Config.version`. Using a field, property or static member that
way when only instances have it is an error.

A function written into a class from outside, `function Config:extra() end`, runs as in Lua, but is not one of the members the class declares, so using it is an error. Write it in the class, or as an [extension](#extensions).

Reading a static field through an object gives the value of the class. Assigning one that way, `config.version = "2.0"`,
gives this one object a field of its own and leaves the class as it is, so it is a warning (E407A).

A field may hold a function. It is not a method, so it is called with `.`, unless its first parameter takes the
object:

```nebra
class Button
    text = "OK"
    onClick: (number) -> nil = function(count) print(count) end
    onShow: (Button) -> nil = function(button) print(button.text) end
end

local button = new Button()
button.onClick(1)     -- 1
button:onShow()       -- OK
-- button:onClick(1)  -- warning: the function would get the button as its number
```

## Names of Members

All members of a class share one table with the names of the classes it extends, so a name stands for one
thing only:

- A class cannot declare a field, a method, a property or a static member under a name it already uses for
  another kind. Overloads of a method and the getter and setter of a property belong together.
- A subclass may override a method, a property or a static function. It cannot turn an inherited member into
  one of another kind, nor declare an inherited field again with another type.
- A [private](#private-members) member of a base class takes its name too. The subclass cannot use the
  member, and cannot declare one of that name either.

## Methods

```nebra
class Service
    -- Instance method (uses colon syntax)
    function process(data: string): string
        return data
    end

    -- Static method (uses dot syntax)
    static function initialize(): void
        print("init")
    end

    -- Async method
    async function fetchData(url: string): string
        return await httpGet(url)
    end

    -- Private method (reachable only inside this class)
    local function helper(): void
        print("internal")
    end
end
```

> **Instance methods carry an implicit `self`.** Nebra models every non-static
> class method as if its first parameter were `self: ThisClass`, even though
> you don't write it. That mirrors Lua's runtime: `obj:method(args)` desugars
> to `obj.method(obj, args)`, and Nebra's codegen emits exactly that. Two
> practical consequences:
>
> - Instance methods must be called with **`obj:method(args)`** (colon).
>   Writing `obj.method(args)` is rejected (E4029)
>   because `.` would leave `self` as `nil` at runtime. So is calling one on the class itself,
>   as in `Animal:method()` (E2033), since the class is no instance.
> - Static methods are stored separately and dispatched via **`Class.method(args)`**
>   (dot). Calling them with a colon is an error.
>
> Interface methods are different - see the alert in the [Interfaces](./interfaces.md)
> doc.

## Inheritance

```nebra
class Dog extends Animal
    breed: string

    constructor(name: string, age: number, breed: string)
        super(name, age)         -- must call super in derived constructor
        self.breed = breed
    end

    override function speak(): string
        return "Woof!"
    end
end
```

### Lua Output (Inheritance)

```lua
local Dog = setmetatable({}, { __index = Animal })
Dog.__index = Dog
Dog.__name = "Dog"

function Dog.new(name, age, breed)
    local self = setmetatable(Animal.new(name, age), Dog)
    self.breed = breed
    return self
end

function Dog:speak()
    return "Woof!"
end
```

### Super Calls

`super(args)` can only be used inside a derived class constructor. It must be the first statement;
anywhere else, including methods and interface defaults, it is a compile error. To call the parent's
version of a method, use `super:method(args)` (see [Override](#override)). `super` is not a value: fields
and properties of the base class are read through `self`. The arguments of `super(...)` and the default values of the
constructor's parameters are evaluated before there is an object, so `self` is an error there (`E1022`).

A constructor may end in varargs (`constructor(name: string, ...)`), which take any number of
further arguments.

```nebra
class Cat extends Animal
    constructor(name: string)
        super(name, 0)
    end
end
```

### Order of Construction

`new` runs the constructor of the base class first, then sets the field defaults of the class itself, then runs
the rest of its constructor. The object is an instance of the class it is created from all the time, so a
method the base constructor calls is the overridden one, as in Java. That method runs before the fields of the
subclass are set:

```nebra
class Widget
    constructor()
        self:setup()
    end

    function setup(): nil
        print("widget")
    end
end

class Button extends Widget
    label: string = "ok"

    override function setup(): nil
        print("button", self.label)
    end
end

new Button()        -- button    nil
```

For a base class whose constructor hands out `self` like this, the compiler writes the constructor as a
function of its own, `Widget.__nebra_init`, which `Widget.new` and `Button.new` both call with the object
they created. Other base classes are created with their own `new`, as shown [above](#lua-output-inheritance).

### Constructor Overloads

A class may declare several constructors as long as their parameter types differ, the same way
[functions are overloaded](./functions.md#overloading). `new` picks the one the arguments fit:

```nebra
class Color
    value: string | number

    constructor(name: string)
        self.value = name
    end

    constructor(hex: number)
        self.value = hex
    end

    constructor()
        self.value = 0
    end
end

local red = new Color("red")        -- Color.new__string("red")
local blue = new Color(0x0000FF)    -- Color.new__number(0x0000FF)
local none = new Color()            -- Color.new__none()
```

Each overload is emitted under its own name, and a call whose overload is known at compile time
reaches it directly. `Color.new` remains and picks the overload from the arguments at runtime, for
a value typed `any` and for Lua code calling it. `super(args)` picks among the base class's
constructors the same way, and a subclass without a constructor of its own takes all of them.
Two constructors whose parameter types are the same, or the same at runtime, are an error, and so
are arguments no constructor takes. Under `strict_nil`, a field must be initialized by every constructor.

## Override

Mark methods that override a parent method with `override`:

```nebra
class Circle extends Shape
    override function area(): number
        return 3.14 * self.radius ^ 2
    end
end
```

If you define a method that exists in a parent without `override`, the compiler emits a **warning** about shadowing. If you use `override` but no matching parent method exists, it's an **error**. The same goes for static functions, written `static override function`, and for the getter and setter of a property.

An override has to fit the method it replaces, so code holding the base class can call either:

- It takes the same parameter types. It may add optional parameters, as long as the base class has no other overload of that name. A method with other parameter types is an overload of its own, written without `override`.
- A parameter that may be left out in the base class may be left out in the override: it keeps a default value, which can be another one, or stays optional.
- Its return type fits the one of the base class, such as a subclass or `number` for `number?`. A method the base class declares without a return value may return anything.
- Its `...`, if both have one, takes what the one of the base class takes.
- Both are `async`, or neither is. An `async` method cannot add parameters, except with `...`, as the callback for its result comes behind them.

The same holds for the type of an overridden getter or setter, whether or not it is marked `override`.

An override reaches the method it overrides with `super:method(args)`, which calls the base class's version on the same instance:

```nebra
class User extends Model
    override function onPrePersist(): nil
        super:onPrePersist()      -- the base class sets its timestamps
        self.name = string.lower(self.name)
    end
end
```

It compiles to `Model.onPrePersist(self)`, works with `await` and is only available in a method of a class that extends another. A static function has no instance; it calls the one of the base class by its name, `Model.create()`.

A property may be overridden by half: a class that only overrides the getter keeps the setter of its base class, and the other way round. An override cannot reach the accessor it replaces, so keep what both need in a method or field.

### Overloads of Inherited Methods

A method with other parameter types than the inherited one of its name is a further [overload](./functions.md#overloading),
and an object of the subclass has both:

```nebra
class Item end
class Potion extends Item end

class Bag
    function put(item: Item): string
        return "item"
    end
end

class PotionBag extends Bag
    function put(potion: Potion): number
        return 1
    end
end

local potions = new PotionBag()
local item: Item = new Potion()
local bag: Bag = potions

potions:put(new Potion())    -- 1, potions:put__Potion(...)
potions:put(item)            -- "item", potions:put__Item(item)
bag:put(new Potion())        -- "item", bag:put(...)
```

A call on a value typed as the subclass picks the overload by the types of its arguments and calls it directly. Only an
argument typed `any` leaves the choice to runtime, where the best overload for the value runs.

Code that knows the object by its base class calls `put` and means the one method it knows. So the plain name tries the
overloads in the order they became known:

1. The method of the base class, if that has only one. It also gets a value missing under a type without `nil`, and the
   calls that fit no overload.
2. What the [interfaces](./interfaces.md) the class implements promise.
3. The other overloads, those of a base class before those a subclass adds.

This also holds for calls from Lua code, on a value typed `any`, and on a union of several classes, which use the plain name
too. Static functions and operators follow the same rules.

An overload tried before the one an interface asks for has to return what the interface promises. Otherwise code holding the
interface would get another type for some values, and the class is an error (`E4015`):

```nebra
interface Labelled
    method label(item: Item): string
end

class Counter
    function label(potion: Potion): number
        return 1
    end
end

class Shelf extends Counter implements Labelled
    function label(item: Item): string    -- error: a Potion reaches the 'label' of 'Counter'
        return "item"
    end
end
```

## Abstract Classes

Abstract classes cannot be instantiated directly. They may contain abstract methods (signature only, no body):

```nebra
abstract class Shape
    abstract function area(): number
    abstract function perimeter(): number

    function describe(): string
        return `Area: {self:area()}, Perimeter: {self:perimeter()}`
    end
end

-- ERROR: Cannot instantiate abstract class
-- local s = new Shape()

class Rectangle extends Shape
    width: number
    height: number

    constructor(w: number, h: number)
        self.width = w
        self.height = h
    end

    override function area(): number
        return self.width * self.height
    end

    override function perimeter(): number
        return 2 * (self.width + self.height)
    end
end

local r = new Rectangle(10, 5)  -- OK
```

Abstract methods compile to error stubs:

```lua
function Shape:area()
    error("Abstract method 'area' must be implemented")
end
```

Non-abstract subclasses **must** implement all abstract methods, or the compiler reports an error.

## Sealed Classes

A class marked `sealed` cannot be extended:

```nebra
abstract class Shape
end

sealed class Circle extends Shape
end

class Ring extends Circle      -- error: 'Circle' is sealed
end
```

`sealed` is only a keyword in front of `class`; it stays usable as a name everywhere else.

## Local Constructors

A constructor declared `local` can only be used inside its class, for example by a static factory:

```nebra
class Connection
    local constructor(url: string)
        self.url = url
    end

    url: string

    static function open(url: string): Connection
        return new Connection(url)
    end
end

local direct = new Connection("db")       -- error: the constructor is local
local opened = Connection.open("db")      -- fine
```

A class whose constructors are all local cannot be extended either, since the subclass would have
to call one. With [overloads](#constructor-overloads), each constructor may be local or not on its
own. A subclass calls one of the others then: `super(...)` with the arguments of a local one is the same error.

## Private Members

Fields and methods declared `local` are private: they live on the instance like any other
member and are reached through `self`, but only the methods of the class declaring them may
use them - not subclasses, and not code outside the class.

```nebra
class Counter
    local count: number = 0

    local function bump(by: number): number
        self.count = self.count + by
        return self.count
    end

    function add(by: number): number
        return self:bump(by)          -- OK: inside Counter
    end
end

local counter = new Counter()
counter:add(2)                        -- OK
counter:bump(2)                       -- error: 'bump' is private to Counter
```

Like protected members, private members are compiled as regular members; the restriction is
checked at compile time only.

Every other member is public. There are no words such as `private`, `public` or `readonly`: they
are an error in front of a member, and a value that cannot be assigned is a [getter](#getters--setters)
without a setter.

## Protected Members

Protected fields and methods are accessible within the class and its subclasses:

```nebra
class Base
    protected secret: string = "hidden"

    protected function validate(): boolean
        return true
    end
end

class Child extends Base
    function check(): boolean
        return self:validate()     -- OK: accessing protected from subclass
    end
end
```

Protected members are compiled as regular members (no runtime enforcement, compile-time checks only).

## Getters & Setters

```nebra
class Person
    _age: number = 0

    get age(): number
        return self._age
    end

    set age(value: number)
        if value >= 0 then
            self._age = value
        end
    end
end

local p = new Person()
p.age = 25           -- calls setter
print(p.age)         -- calls getter
```

A getter takes no parameters and a setter exactly one, the assigned value. A property with only a
setter can be assigned but not read; reading it is an error. Getters and setters cannot declare
type parameters and take no modifiers such as `local` or `static`. One that replaces an accessor of the
base class may be marked `override`, but does not have to be.

### Lua Output (Accessors)

Getters and setters are functions of the class. Its instances get a metatable that looks for them first:

```lua
function Person.__get_age(self)
    return self._age
end

function Person.__set_age(self, value)
    if value >= 0 then
        self._age = value
    end
end

function Person.new()
    local self = setmetatable({ _age = 0 }, Person.__nebra_proxy)
    return self
end

Person.__nebra_proxy = __nebra_class_proxy(Person)
```

`__nebra_class_proxy` is a helper at the top of the file. Only classes with accessors or an `operator []` use it,
all others keep the plain class table as metatable.

Assigning a property that only has a getter is an error, at compile time where the class is known and at
runtime elsewhere.

## Implementing Interfaces

```nebra
class Sprite implements Drawable, Serializable
    override function draw(): void
        print("drawing")
    end

    override function serialize(): string
        return "{}"
    end
end
```

See [Interfaces](./interfaces.md).

## Operator Overloading

Classes can define how built-in operators behave on their instances using the
`operator` keyword. Each overload compiles to a Lua metamethod on the class
table, so operator dispatch happens through Lua's normal metatable mechanism.

```nebra
class Vector2
    x: number
    y: number

    constructor(x: number, y: number)
        self.x = x
        self.y = y
    end

    operator +(other: Vector2): Vector2
        return new Vector2(self.x + other.x, self.y + other.y)
    end

    operator -(other: Vector2): Vector2
        return new Vector2(self.x - other.x, self.y - other.y)
    end

    operator -(): Vector2
        return new Vector2(-self.x, -self.y)
    end

    operator ==(other: Vector2): boolean
        return self.x == other.x and self.y == other.y
    end
end

local a = new Vector2(1, 2)
local b = new Vector2(3, 4)
local sum = a + b      -- calls Vector2:__add
local neg = -a         -- calls Vector2:__unm
local eq  = a == b     -- calls Vector2:__eq
```

### Supported Operators

| Operator | Arity  | Metamethod  |
|----------|--------|-------------|
| `+`      | binary | `__add`     |
| `-`      | binary | `__sub`     |
| `-`      | unary  | `__unm`     |
| `*`      | binary | `__mul`     |
| `/`      | binary | `__div`     |
| `//`     | binary | `__idiv`    |
| `%`      | binary | `__mod`     |
| `^`      | binary | `__pow`     |
| `..`     | binary | `__concat`  |
| `==`     | binary | `__eq`      |
| `<`      | binary | `__lt`      |
| `<=`     | binary | `__le`      |
| `#`      | unary  | `__len`     |
| `&`      | binary | `__band`    |
| `\|`     | binary | `__bor`     |
| `~`      | binary | `__bxor`    |
| `~`      | unary  | `__bnot`    |
| `<<`     | binary | `__shl`     |
| `>>`     | binary | `__shr`     |
| `[]`     | key    | `__index`   |
| `[]=`    | key, value | `__newindex` |
| `()`     | any    | `__call`    |

Unary vs. binary `-` and `~` are disambiguated by parameter count: zero parameters means
the unary operator (`__unm`, `__bnot`); one parameter means the binary one (`__sub`, `__bxor`).
An operator always belongs to instances and is public: it takes no `static`, `local`, `protected` or
`override`. There is no operator for `~=`, `>` and `>=`, since Lua derives them: `a ~= b` is `not (a == b)`,
`a > b` calls `operator <` of `b` with `a`, and `a >= b` calls its `operator <=`.

Inside an operator body, `self` refers to the left-hand operand (or the sole
operand for unary overloads). Binary overloads receive the right-hand operand
as the single parameter. The operator belongs to its left operand: `vector * 2` calls
`operator *(factor: number)` of the vector, `2 * vector` is an error.

A binary operator can be declared several times for different right-hand operand
types, like any overloaded method. The compiler picks the one whose parameter takes
the right operand and types the result from it, so with `operator *(other: Quaternion): Quaternion`
and `operator *(other: Vector): Vector`, `rotation * rotation` is a `Quaternion` and
`rotation * direction` a `Vector`. A right operand no overload takes is an error. A class
operator also wins over string concatenation: although `+` concatenates strings by default
(`concat_operator`), a class whose `operator +` accepts a `string` handles `price + "0.03"` itself.

`operator ==` may take a value that is no table, as in `operator ==(other: number): boolean`. Comparing with `nil`
never calls it. Where Lua would not call the operator itself, the compiler does, also in the arms of a `match`.

The operators of a class work on a value typed `Vector2?` too, like its methods. With
[`strict_nil`](./nilability.md#strict-nil-mode) the value has to be known not to be `nil` first (E2006), except for
`==` and `~=`. On a union every type in it needs the operator, and the result is what any of them gives:

```nebra
class Circle
    radius: number = 2
    operator *(factor: number): number return self.radius * factor end
end

class Label
    text: string = "ab"
    operator *(count: number): string return self.text:rep(count) end
end

local function double(value: Circle | Label | number): number | string
    return value * 2
end

print(double(new Circle()), double(new Label()), double(5))    -- 4    abab    10
```

`==` is allowed on a union in which only some types have the operator. If one of them takes a value that is no table,
the others have to take it as well: the compiler cannot tell which operator it would call.

### Operators per Target

Where the compiler knows the class of the operands, every operator and metamethod works the same on all targets.
Lua 5.1, 5.2 and LuaJIT have no `//` and no bitwise operators, so there they are compiled to a call of the
class's method, and so are `#` and `pairs` on Lua 5.1 and LuaJIT, which ignore those metamethods. On a value typed
`any` the compiler does not know that there is a method to call, and the Lua version decides:

| On a value typed `any` | 5.1 | 5.2 | 5.3 | 5.4 | LuaJIT |
|---|---|---|---|---|---|
| `+` `-` `*` `/` `%` `^` `..`, unary `-` | yes | yes | yes | yes | yes |
| `==` `~=` `<` `<=` `>` `>=` between instances | yes | yes | yes | yes | yes |
| `==` `~=` between an instance and a value that is no table | always `false` and `true` | always `false` and `true` | always `false` and `true` | always `false` and `true` | always `false` and `true` |
| `[]`, `[]=`, `()` | yes | yes | yes | yes | yes |
| `//` | fails when it runs | fails when it runs | yes | yes | fails when it runs |
| `&` `\|` `~` `<<` `>>`, unary `~` | compile error | compile error | yes | yes | fails when it runs |
| `#` | counts the table | yes | yes | yes | counts the table |

The metamethods written as [methods](#rules-for-operators) behave like this:

| Method | 5.1 | 5.2 | 5.3 | 5.4 | LuaJIT |
|---|---|---|---|---|---|
| `__tostring`, `__call` | yes | yes | yes | yes | yes |
| `__pairs` | where the class is known | yes | yes | yes | where the class is known |
| `__close`, called for [`<close>` variables](./variables.md) | yes | yes | yes | yes | yes |
| `__gc` | never runs, a warning says so | yes | yes | yes | never runs, a warning says so |

With an [`index_base`](../advanced/configuration.md) other than 1, a number used as the key of a value typed `any` is
taken for the index of a list and shifted, so `operator []` gets `4` for `value[3]` with `index_base = 0`.

The type of the left side also decides about `==` with a value that is no table: on a value typed as an interface, or as
a base class that has no such operator, it is `false` even if the class of the object declares one.

Where the class is not known, tell the compiler with a type annotation, `as` or a type check.

### Index and Call Operators

`operator []` and `operator []=` let an instance be indexed like a table, and
`operator ()` lets it be called like a function:

```nebra
class Store
    data: { [string]: number } = {}

    operator [](key: string): number
        return self.data[key] ?? 0
    end

    operator []=(key: string, value: number)
        self.data[key] = value
    end
end

class Greeter
    prefix: string = "hi"

    operator ()(who: string): string
        return self.prefix .. " " .. who
    end
end

local store = new Store()
store["hp"] = 100        -- calls operator []=
print(store["hp"])       -- calls operator [], 100

local greet = new Greeter()
print(greet("bob"))      -- calls operator (), "hi bob"
```

- `store[key]` is typed by the operator's return type, and `store[key] = value`
  checks the key and the value against its parameters. A class with `operator []`
  but no `operator []=` cannot be assigned to by index.
- The operators only handle keys that are not members of the class. Methods,
  getters and static members are found as usual, and a declared field such as
  `store.data` is read and written on the instance, so constructors and field
  defaults are never routed to the operators.
- The key reaches the operator as written. `index_base` only shifts the indexes
  of arrays, and the keys of values typed [`any`](#operators-per-target).
- `operator ()` takes any parameters and can be overloaded like a method.
  Calling the class itself, as in `Greeter()`, stays an error: instances are
  created with `new`.

### Inheritance

Operator overloads are inherited: a subclass automatically picks up its base
class's operators. Declaring an operator for the same operand type in a
subclass overrides the inherited one, without the word `override`, and its result has to fit that of the base class. For another operand type it adds an
overload, like a [method](#overloads-of-inherited-methods). Where Lua would run another overload than the one the types
pick, the compiler calls that one by its name, as in `money:__add__number(amount)` for `money + amount`.

### Rules for Operators

- An operator returns a single value, since Lua passes on only the first value a
  metamethod returns. `operator ()` is the exception: a call hands on everything.
- Operators, constructors and getters/setters cannot declare type parameters;
  they are never called with type arguments.
- Operators are declared with `operator`, not as methods named after their
  metamethod. Member names Nebra reserves are an error: the metamethods
  `operator` declares (`__add`, `__eq`, `__len`, ...), `__index` and `__newindex`
  (use `operator []` and `operator []=`), `__name`, `__interfaces`, `__metatable`,
  and names starting with `__nebra`, `__get_`, `__set_`, `__op_` or `__ext_`.
- Metamethods without a syntax of their own stay available as methods, since the
  class table is its instances' metatable: `function __tostring(): string`,
  `__close`, `__gc`, `__pairs`, and `__call` as long as the class does not also
  declare `operator ()`. See [Operators per Target](#operators-per-target) for the versions that call them.

## Replacing Classes

A class written in Nebra, its constructor and its methods cannot be replaced from
outside: `A = ...`, `A.new = ...`, `function A.new() end` and `function A:method() end`
for an existing method are errors. Static fields stay assignable, and declared classes,
which describe tables the runtime owns, may still be patched.

## Exported Classes

```nebra
export class User
    name: string
    email: string

    constructor(name: string, email: string)
        self.name = name
        self.email = email
    end
end
```

## Extensions

`extend Type ... end` adds methods, getters and operators to an existing type - a class, an
interface, or a built-in like `string`, `number`, `function` or `thread` - without touching its
original definition. Inside an extension `self` is the receiver.

```nebra
extend number
    function double(): number
        return self * 2
    end

    get hour(): number
        return self * 3600
    end

    get min(): number
        return self * 60
    end
end

extend string
    function shout(): string
        return self:upper() .. "!"
    end

    operator <<(n: number): string
        return string.sub(self, n + 1) .. string.sub(self, 1, n)
    end
end

print((21):double())        -- 42
print(1.hour + 2.min)       -- 3720
print(("hi"):shout())       -- HI!
print("hello" << 3)         -- lohel
```

A number literal can be read from directly: `1.hour` and `1.5.min` read the getters of `1` and
`1.5`. A dot with nothing of the kind behind it belongs to the number: `1.` is `1.0`, as in Lua.

Every use lowers at compile time to a plain call of a local function, such as
`__ext_PrimitiveNumber_get_hour(1)`. Extensions therefore work on **every** type, including
`number` and `boolean`, with no runtime overhead and no metatable tricks. The members of all `extend`
blocks of a module can use each other through `self`, in any order. A real member always wins over an
extension of the same name, and the compiler warns about an extension that is shadowed that way.

The [methods strings have in Lua](./strings.md#methods-of-strings), such as `self:upper()`, can be
called in an extension on `string` as well. An extension declaring one of their names takes its
place, without a warning.

### Extended Types

An extension applies to every value that fits the type it names:

| Extended type | Applies to |
|---|---|
| A class or an interface | Its instances, those of its subclasses, and the classes implementing it |
| `Box<any>` | A `Box` of any type; `Box<number>` names only that one |
| `Shape[]`, `any[]`, `{ [string]: any }` | Lists and maps whose elements fit, such as a list of a subclass of `Shape` |
| `{ x: number }` | Tables and objects with these fields, also when they have more |
| `(number) -> number` | Functions that can be called like that, whatever their parameters are called |
| `"left" \| "right"` | Values of that union and of a part of it, not every `string` |
| `table`, `function` | Every table, every function |
| `string?` | A `string` and `nil`. `self` may be `nil`, and a value that may be `nil` can be used without a check |
| `any` | Every value, including those typed `any`, whose own members the compiler does not know |

```nebra
extend string?
    function orEmpty(): string
        return self ?? ""
    end
end

local name: string? = nil
print(#name:orEmpty())      -- 0
```

Several extensions of one name are told apart by the type they name. The most specific one is used: that of the class
before that of its base class, that of `"left" | "right"` before that of `string`, that of `Dog | Cat` before that of
the `Animal` both extend, and that of `any` last. The order
of the files and imports does not matter:

```nebra
extend { x: number }
    function describe(): string return "x is " .. self.x end
end

extend { x: number, y: number }
    function describe(): string return self.x .. ", " .. self.y end
end

print(({ x = 1 }):describe())                    -- x is 1
print(({ x = 1, y = 2, z = 3 }):describe())      -- 1, 2
```

A value of a type parameter has the extensions of its bound, operators included.

### Getters

`get name(): T` adds a read-only property. An extension cannot declare a setter.

What is read from a map by a name the map takes as a key is that key, so a getter for `{ [string]: number }` or
`table` is never read from a map, and the compiler warns about it (`E4098`). Declare a method instead. Getters
work on maps with other keys, and `table` getters on lists and objects:

```nebra
extend { [string]: number }
    function total(): number
        local sum = 0
        for _, value in pairs(self) do sum = sum + value end
        return sum
    end
end

extend { [number]: string }
    get isEmpty(): boolean
        return next(self) == nil
    end
end

local prices: { [string]: number } = { bread = 2, milk = 1 }
local names: { [number]: string } = {}
print(prices:total())       -- 3
print(prices.total)         -- nil, there is no key "total"
print(names.isEmpty)        -- true
```

### Operators

An extension may declare the same operators a class can, listed under
[Supported Operators](#supported-operators). Overloads of one operator differ by the type of their operand. The extension is used when the
left operand fits the extended type and the right one its parameter.

An extension cannot replace what Lua already does: arithmetic and bitwise operators between numbers,
`..` between strings and numbers, comparing two numbers or two strings, `#` of strings and tables,
indexing strings and tables, calling functions, `==` on anything, and any operator a class declares
itself. These are compile errors. An extension's `[]`, `[]=` and `()` lower to calls like its other
operators: `v[0]` on an extended `Vec` calls the extension's `operator []` with `v` and `0`. With an
`operator []` but no `operator []=` the elements can only be read.

### Sharing extensions between modules

An `extend` block is local to its module. Write `export extend` to let other modules use it: a
module that imports the declaring one, with any form of `import` except `import type`, may use its exported extensions.

```nebra
-- units.neb
export extend number
    get kb(): number
        return self * 1024
    end
end

-- main.neb
import "./units"

print(5.kb)                 -- 5120
```

Using an extension of a module you do not import, or one it does not export, is a compile error.
Different modules may extend a type with members of the same name. The one a module declares itself wins
over an imported one, and using a member that two imported modules export is an error.
Exported extensions are also part of a package's generated declarations, so they reach other
packages the same way.
