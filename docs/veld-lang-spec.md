# Veld Language Specification

Veld is a dynamically typed, lexically scoped scripting language. This specification defines the behaviour of the core language. The *Veld Language Grammar* defines the accepted source forms. The [final section](#unresolved-semantics) identifies decisions that remain open.

- **[Source files](#source-files)** · [Names](#names)
- **[Bindings and scope](#bindings-and-scope)** · [Definitions](#definitions) · [Visibility](#visibility) · [Destructuring](#destructuring)
- **[Types](#types)** · [Nil and booleans](#nil-and-booleans) · [Numbers](#numbers) · [Strings](#strings) · [Vectors](#vectors) · [Lists](#lists) · [Maps](#maps) · [Functions](#functions)
- **[Expressions and operators](#expressions-and-operators)** · [Spreading](#spreading) · [Precedence and associativity](#precedence-and-associativity) · [Arithmetic](#arithmetic) · [Equality and ordering](#equality-and-ordering) · [Nil fallback](#nil-fallback)
- **[Assignment](#assignment)** · [Writable locations](#writable-locations) · [Assignment order](#assignment-order) · [Compound assignment](#compound-assignment)
- **[Function calls and closures](#function-calls-and-closures)** · [Parameters and arguments](#parameters-and-arguments) · [Variadic parameters](#variadic-parameters) · [Return](#return) · [Closures](#closures) · [Recursion](#recursion)
- **[Control flow](#control-flow)** · [If](#if) · [Switch](#switch) · [Collection traversal](#collection-traversal) · [Numeric traversal](#numeric-traversal) · [Loop scope](#loop-scope)
- **[Modules](#modules)** · [Imports](#imports) · [Namespaces](#namespaces) · [Exports](#exports) · [Module initialization](#module-initialization)
- **[Errors](#errors)**
- **[Unresolved semantics](#unresolved-semantics)**

## Source files

A file consists of [imports](#imports), a body of statements and an optional [export](#exports). Each file has its own lexical scope. Its body contains zero or more statements executed in source order.

Spaces, tabs, carriage returns and newlines count as whitespace. Indentation has no grammatical significance. A line comment begins with `//` and extends to the end of the line or file.

Statements may span lines or share a line. A newline alone never ends an expression. The adjacency rules for [calls and access](#calls-and-access) also apply across line breaks.

### Names

An identifier begins with an ASCII letter or underscore. Subsequent characters may also be decimal digits. Builtin names and `_` are ordinary identifiers.

The following words are reserved.

```text
nil true false
def var fn return
if else switch case for in end
break continue
and or not
import export
```

## Bindings and scope

### Definitions

A definition associates one or more names with values in the current scope. A binding can hold a value of any type.

`def` creates an immutable binding. It requires an initializer and retains the value it receives.

`var` creates a mutable binding. Reassignment may replace its value with one of a different type. A single name declared with `var` defaults to `nil` when the initializer is omitted.

```veld
def capacity = 8
var remaining = capacity
var selected

remaining -= 1       // 7
selected = "rope"    // Previously nil
```

Both forms accept [destructuring patterns](#destructuring). A definition using a pattern always requires an initializer.

Mutability governs assignment to the name. A list or map held by an immutable binding can still change.

```veld
def player = {hp: 100}
player.hp -= 10       // Valid. This updates a map entry.
player = {hp: 100}    // Compile-time error. The binding is immutable.
```

### Visibility

Bindings become visible in definition order. A definition evaluates its initializer before introducing any of its names. This rule applies at file scope and in every nested scope, including the bodies of [function literals](#closures).

Reading a name yields the current value of its nearest visible binding. A child scope can shadow an outer binding. Defining a name twice in the same scope or using a name with no visible binding is an error.

```veld
def scale = 2
var result

if true
    def scale = scale * 3
    result = scale
end

// result is 6. The outer scale is still 2.
```

Function parameters share a scope with definitions in the outermost part of the function body. Each conditional branch, switch branch and loop iteration has its own child scope.

### Destructuring

A pattern in a definition binds names to parts of a collection. The initializer is evaluated once, and the pattern takes its values directly from the resulting collection. Every name in the pattern inherits the mutability of the definition.

Each target in a pattern is a name or another pattern. A pattern must contain at least one target. Names must be distinct throughout the pattern, including nested patterns. Patterns introduce names in definitions and [collection traversal](#collection-traversal). An assignment requires a [writable location](#writable-locations).

#### List patterns

A list pattern binds consecutive items starting at index zero. Extra items are ignored. Matching a value of another type or a list with too few items is an error.

```veld
var [x, y] = [3, 4, 5]
x += y    // x is 7, y is 4
```

#### Map patterns

A map pattern requires a map and takes values by key. In `key: target`, the key is an identifier, string literal, numeric literal or boolean literal. An identifier denotes a string key. A numeric key may have a leading minus. The target on the right receives the corresponding value. A missing entry supplies `nil`. Other entries are ignored.

```veld
def player = {name: "Rook", hp: 80}
def {hp: health, target: enemy} = player

// health is 80. enemy is nil.
```

Duplicate keys in the same pattern are errors under [map key equality](#map-keys).

```veld
def window = {"client-size": [800, 600]}
def {"client-size": [width, height]} = window
```

Nested patterns apply the same rules at each level. If `"client-size"` were absent, the inner pattern would receive `nil`, which is an error for a list pattern.

## Types

### Nil and booleans

The only value of type `nil` is `nil`. It represents absence. The values of type `bool` are `true` and `false`.

A condition is false for `nil` and `false`. Every other value is true in a condition, including `0`, `""`, `[]` and `{}`. These are the truthiness rules for [boolean operators](#boolean-operators), `if`, conditional `for` and a `switch` without a subject.

### Numbers

An `int` is a signed 64-bit integer in the range −2⁶³ through 2⁶³ − 1. A `float` is an IEEE 754 binary64 number. Its values include positive and negative zero, infinities and NaN.

A decimal integer is `0` or a sequence of digits beginning with a nonzero digit. A hexadecimal integer begins with `0x` and has at least one hexadecimal digit. A float literal has a decimal integer part, a point and one or more fractional digits. The same leading-zero rule applies to its integer part.

```veld
def count = 42
def mask = 0xFF
def ratio = 0.5
def unit = 1.0
```

A leading minus applies [negation](#arithmetic). Integer literals must fit the signed 64-bit range. The magnitude 2⁶³ is permitted directly after unary `-` to express the minimum integer, `-9223372036854775808`.

Conversions to binary64 and binary32 round to the nearest representable value, with ties to even. The exact decimal value of a float literal is rounded to binary64. A nonzero literal may round to zero. A literal that rounds to infinity is a compile-time error.

[Arithmetic](#arithmetic) and [comparison](#equality-and-ordering) have different rules for mixed numeric types.

### Strings

A `string` is an immutable sequence of arbitrary bytes, including invalid UTF-8. String equality compares the bytes exactly.

Double quotes enclose string literals. The escapes `\n`, `\r` and `\t` denote newline, carriage return and tab. `\\` denotes a backslash and `\"` a double quote. An unknown escape or an unescaped newline or carriage return is an error.

### Vectors

A vector contains two, three or four numeric components of a single type. Its type depends on its dimension and the type of its components.

- `vec2i`, `vec3i` and `vec4i` have signed 32-bit integer components.
- `vec2f`, `vec3f` and `vec4f` have IEEE 754 binary32 components.

A vector literal encloses two to four comma-separated numeric expressions in braces. If all results are integers, the vector is an integer vector. If any result is a float, the vector is a float vector. A non-numeric result is an error.

```veld
def tile = {12, 7}             // vec2i
def point = {12, 7.5}          // vec2f
def axis = {0, 1, 0}           // vec3i
def colour = {1.0, 0, 0, 1}    // vec4f
```

An integer component requires an `int` in the range −2³¹ through 2³¹ − 1. A float component accepts an `int` or `float` and rounds it to binary32. These requirements apply when constructing a vector and when assigning a component.

Vectors are copied when bound to names, assigned, passed as arguments or returned. Each copy can change independently.

```veld
def origin = {10, 20}
var pos = origin
pos.x += 5

// pos is {15, 20}. origin is {10, 20}.
```

#### Components

Integer indices start at zero. Each index has two equivalent names for dot access.

| Index | Names |
| --- | --- |
| 0 | `x`, `r` |
| 1 | `y`, `g` |
| 2 | `z`, `b` |
| 3 | `w`, `a` |

Reading a component yields its stored value as an `int` or `float`. An unknown name or a component outside the vector’s dimension is an error.

A component write updates the vector held in a mutable binding, list item or map entry. It preserves the type and all other components of the vector present [at the time of the write](#assignment-order).

```veld
def player = {pos: {10, 20}}
player.pos.y += 5
def height = player.pos[1]    // 25

def pos = player.pos
pos.y += 5    // Error. pos is immutable.
```

The first write updates the `pos` entry of a mutable map. The second would change a vector held directly by an immutable binding.

### Lists

A `list` is a mutable, ordered collection that can grow or shrink. Items may have different types and may include `nil`. Each evaluation of a list literal creates a new list. A [spread](#spreading) contributes its items in place.

List indices are integers starting at zero. Reading or writing outside the current bounds is an error. Assigning an item replaces the value at that index.

Binding, assignment, argument passing and return preserve list identity. All references to the same list observe changes to its items.

```veld
def items = ["rope", nil]
def alias = items
def copy = [items...]

alias[1] = "key"

def current = items[1]    // "key"
def previous = copy[1]    // nil
```

Two lists compare equal only when they are the same list. A list constructed by spreading another list has its own identity. Any lists or maps among the copied items remain shared.

### Maps

A `map` is a mutable, unordered collection of key-value pairs. Each key identifies a single entry. Keys and values may have different types. Each evaluation of a map literal creates a new map. The literal `{}` creates an empty map.

A bare identifier in key position denotes a literal string. A string, numeric or boolean literal denotes its own value. A numeric key may have a leading minus. A bracketed key evaluates the enclosed expression. In a literal, entries are assigned in source order, with each key evaluated before its value. A later assignment to an equal key replaces the earlier value.

```veld
def field = "hp"
def player = {field: "name", [field]: 100, hp: 80}

def label = player.field    // "name"
def hp = player["hp"]       // 80
```

```veld
def labels = {42: "answer", -1: "invalid", true: "enabled"}
def window = {"client-size": [800, 600]}
def tiles = {[{1, 2}]: "grass"}
```

Indexed access accepts any valid key. Dot access uses the identifier as a string key. Thus `player.hp` and `player["hp"]` refer to the same entry.

Reading a missing entry yields `nil`. Assigning `nil` removes the entry if present. This rule also applies inside a map literal. A map can store `false` as an ordinary value.

A map keeps its identity through binding, assignment, argument passing and return. Two maps compare equal only when they are the same map. Changes through one reference are visible through all others.

```veld
def settings = {sound: false}
def alias = settings
def before = settings.sound ?? true    // false

alias.sound = nil
def after = settings.sound ?? true    // true
```

#### Map keys

Using `nil`, NaN or a vector containing NaN as a key is an error. All other values are valid keys.

Keys use the same [equality](#equality-and-ordering) as `==`. Equal keys identify the same entry for lookup, assignment and deletion.

Maps normalize numeric keys on insertion.

- A `float` exactly representable as a signed 64-bit integer is stored as an `int`.
- A float vector whose components are all exactly representable as signed 32-bit integers is stored as an integer vector of the same dimension. Otherwise the key remains a float vector.

[Map traversal](#map-traversal) yields the stored key. Its type is independent of the order in which equal keys are assigned.

```veld
def cells = {}
cells[1.0] = "first"
cells[1] = "second"
def label = cells[1.0]    // "second"

def key = [1, 2]
cells[key] = "stone"
def missing = cells[[1, 2]]    // nil
```

The list used for the final lookup is a different list from the stored key.

```veld
def point = {1.0, 2.0}
def tiles = {}
tiles[point] = "grass"
def tile = tiles[{1, 2}]    // "grass"

for pos in tiles
    // pos is {1, 2} (vec2i). point remains {1.0, 2.0} (vec2f).
end
```

### Functions

Functions have type `fn`. Binding, assignment, argument passing and return preserve function identity. A function can be called directly through a list item or map entry.

A [closure](#closures) retains access to the bindings it captures. Every [call](#function-literals-and-calls) returns one value on normal completion.

## Expressions and operators

### Evaluation order

Operands and call arguments are evaluated from left to right. Each expression in an argument list, list literal or vector literal is evaluated once, in source order. [Map literals](#maps) evaluate entries in the same order, key before value.

`and`, `or` and `??` can skip their right operand. [Assignment](#assignment) evaluates the target before the right side.

### Calls and access

Calls, indexing and dot access may follow a name, literal or parenthesized expression. Each successive operation applies to the preceding result.

- A call requires a function.
- Indexing applies to lists, maps and vectors.
- Dot access selects a string key in a map, a component of a vector or an [exported binding](#exported-bindings) in a namespace.

Other combinations are errors.

The opening `(` of a call or `[` of an index must immediately follow the expression. A dot must be adjacent to both the expression and the name. Whitespace or a comment breaks adjacency.

```veld
def primary = nil
def backup = {pos: {8, 5}}
def x = (primary ?? backup).pos[0]    // 8
```

An adjacent call or access continues the same expression, including in a statement or assignment target. In `get_handler()(event)`, the second call invokes the function returned by the first.

A call is the only expression that can stand alone as a statement. Its result is then discarded.

### Spreading

A spread is valid only in a call argument list or a list literal. In a call, `expr...` supplies each item of a list as a separate argument. In a list literal, it inserts those items into the new list. Spreading any other type is an error. Ordinary expressions and spreads may occur in any order. Whitespace and comments may precede `...` in both spreads and [variadic parameters](#variadic-parameters).

A spread takes the current items in index order before the next expression runs. An empty list contributes nothing. Each item contributes one value, even if it is `nil` or another list.

```veld
def source = [1, 2]
def change = fn()
    source[0] = 9
    return 3
end

def result = [source..., change(), source...]
// result is [1, 2, 3, 9, 2].
```

Replacing or removing source items after expansion leaves the supplied values intact. Each supplied value follows its type’s ordinary copying rules. In particular, a nested collection keeps its identity.

### Precedence and associativity

Precedence decreases down the table. Operators on the same row group in the direction shown. Parentheses override the grouping.

| Operators | Associativity |
| --- | --- |
| Calls, indexed access, dot access | Left to right |
| Unary `-`, `not` | Right |
| `*`, `/`, `%` | Left |
| `+`, binary `-` | Left |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | Non-associative |
| `and` | Left |
| `or` | Left |
| `??` | Right |

Comparisons cannot be chained without grouping. In `a < b and b < c`, the two comparisons are independent. The expression `a < b < c` is an error.

### Arithmetic

The arithmetic operators accept numbers and [vectors](#vector-arithmetic). A string operand is an error, even if its contents spell a number.

For scalar operands, `+`, `-`, `*` and `%` produce an integer when both operands are integers. Otherwise they produce a float. Scalar division always produces a float. Mixed arithmetic converts the integer operand to a float.

Integer addition, subtraction, multiplication and negation wrap in the signed 64-bit range using two’s-complement arithmetic. Negating the minimum integer therefore yields the minimum integer.

A minus sign in operand position negates its operand. Between operands it denotes subtraction. Spacing has no effect on this distinction. Unary `-` preserves its operand’s type.

```veld
def a = 8
def b = 3
def difference = a -b    // 5
def sum = a - -b         // 11
def quotient = 8 / 2     // 4.0
def wrapped = 9223372036854775807 + 1
// wrapped is -9223372036854775808.
```

Floating-point arithmetic follows IEEE 754 subject to the division and modulo rules below. Floating-point overflow produces signed infinity.

#### Division and modulo

Division and modulo by zero are errors, including division or modulo by positive or negative floating-point zero.

For finite operands and a nonzero divisor, `%` uses floor division to determine the remainder. A nonzero remainder has the sign of the divisor. Float modulo with a non-finite operand and a nonzero divisor produces NaN.

```veld
def a = -1 % 5     // 4
def b = 1 % -5     // -4
def c = 7.5 % 5    // 2.5
```

#### Vector arithmetic

With two vectors, `+`, `-`, `*`, `/` and `%` act on corresponding components. The vectors must have equal dimensions. A scalar on either side applies to every component in the original operand order.

The result has the same dimension as the vector operands. Division produces a float vector. The other binary operators produce a float vector if either operand is a float or a float vector, and an integer vector otherwise. Unary minus negates each component and preserves the vector type.

When the result is an integer vector, a scalar operand must fit in the signed 32-bit range. An out-of-range operand is a runtime error. Integer component addition, subtraction, multiplication and negation wrap in the signed 32-bit range.

Float vector operations [convert](#numbers) their operands to binary32 and perform the arithmetic in binary32. The [division and modulo rules](#division-and-modulo) apply to each component. A zero in any divisor component makes the operation an error.

```veld
def offset = {3, 4} + {1, 2}      // {4, 6}
def reverse = 10 - {2, 3}         // {8, 7}
def half = {3, 6} / 2             // {1.5, 3.0}
def scaled = {2, 3} * 0.5         // {1.0, 1.5}
def edge = {2147483647, 0} + 1    // {-2147483648, 1}
```

In `edge`, the first component wraps. In `{1, 2} + 2147483648`, the scalar itself is out of range, so the addition fails.

### Equality and ordering

`==` and `!=` return booleans. The latter negates the result of the former.

- `nil` equals only `nil`. Booleans compare by value.
- Numbers compare by their exact represented values, including comparisons between an integer and a float.
- Strings compare byte for byte.
- Vectors are equal when their dimensions agree and every corresponding pair of components is numerically equal.
- Lists, maps and functions compare by identity.

Values of unrelated types are unequal. Ordering operators `<`, `<=`, `>` and `>=` require two numbers and return a boolean. Ordering any other values is an error.

Mixed comparisons retain the full precision of the integer, even beyond the range of consecutive integers representable in binary64.

```veld
def same = 1 == 1.0                                   // true
def larger = 9007199254740993 > 9007199254740992.0    // true
def equal = 9007199254740993 == 9007199254740992.0    // false
def match = {1, 2} == {1.0, 2.0}                      // true
def separate = [1, 2] == [1, 2]                       // false
```

Positive and negative zero compare equal. Negative infinity precedes every finite number, and positive infinity follows every finite number. NaN is unequal to every value, including itself. All four ordering comparisons involving NaN return `false`.

### Boolean operators

`and`, `or` and `not` apply the [truthiness rules](#nil-and-booleans) and always produce a `bool`.

- `a and b` returns `false` if `a` is falsey. Otherwise it evaluates `b` and returns its truth value.
- `a or b` returns `true` if `a` is truthy. Otherwise it evaluates `b` and returns its truth value.
- `not a` returns `true` exactly when `a` is falsey.

### Nil fallback

`a ?? b` evaluates `a` once. If the value is `nil`, it evaluates and returns `b`. Otherwise it returns the value of `a` immediately. Consecutive fallbacks group from the right.

```veld
def a = nil or 12      // true
def b = nil ?? 12      // 12
def c = false ?? 12    // false
def d = 0 ?? 12        // 0
def e = not 0          // false
```

## Assignment

The statement `target = expr` writes a value to a name or to a location selected by indexed or dot access.

### Writable locations

A name must resolve to a mutable binding. This includes [captured bindings](#closures) and [qualified exports](#exported-bindings). Assignment to an undeclared name or an immutable binding is an error.

A list item or map entry can be assigned through any expression that yields the collection. This includes a call, a grouped expression or another access.

```veld
def active = nil
def spare = {hp: 50}
def choose = fn()
    return active ?? spare
end

choose().hp += 10
(active ?? spare).hp += 5
def health = spare.hp    // 65
```

A [vector component](#components) is writable when the vector occupies a mutable binding, list item or map entry. A function result alone provides no writable location. For example, a call returning a map permits `get_player().hp = 80`. A call returning a vector by value cannot serve as the storage for `get_pos().x = 80`.

### Assignment order

An ordinary assignment proceeds in three steps.

1. Resolve the target once. For a collection, retain the collection and the index or key. For a vector component, retain the location holding the vector and the component index.
2. Evaluate the right side.
3. Write the result to the location resolved in the first step.

```veld
var items = [10]
def original = items

def replace = fn()
    items = [20]
    return 30
end

items[0] = replace()

// original[0] is 30. items[0] is 20.
```

A list write replaces the item at the retained index, even if items have shifted during evaluation of the right side. An index outside the list’s bounds at the time of the write is a runtime error.

A component write updates the vector currently held at the resolved location. That vector determines the [component type](#vectors) and retains its other components. If the location no longer holds a vector with the selected component, the write is a runtime error.

```veld
var pos = {10, 20}
def reset = fn()
    pos = {30, 40}
    return 5
end

pos.x = reset()    // pos is {5, 40}.
```

If `reset` assigned `{30.0, 40.0}` to `pos`, the result would be `{5.0, 40.0}`.

### Compound assignment

`+=`, `-=`, `*=`, `/=` and `%=` use the same writable locations and [write rules](#assignment-order) as ordinary assignment.

1. Resolve the target once and read its current value.
2. Evaluate the right side.
3. Apply the corresponding [arithmetic operator](#arithmetic) to the saved value and the result of the right side, in that order.
4. Write the result back to the original location.

```veld
var hp = 100

def damage = fn()
    hp = 50
    return 10
end

hp -= damage()    // 90
```

The subtraction uses the value of `hp` read before the call. The final write replaces the value assigned inside `damage`.

In the [vector example](#assignment-order), `pos.x += reset()` in place of `pos.x = reset()` gives `{15, 40}`. The addition uses the original `x` of `10` and the write preserves the `y` of `40` set by `reset`.

## Function calls and closures

### Function literals and calls

A `fn` literal creates a function. Its parameters are names enclosed in parentheses. Its body runs when the function is called.

A call invokes the function with the supplied arguments and yields its single return value. Calling a value of any other type is an error.

```veld
def double = fn(x)
    return x * 2
end

def operations = {scale: double}
def value = operations.scale(6)          // 12
def same = operations.scale == double    // true
```

### Parameters and arguments

Fixed parameters receive arguments by position. An omitted argument supplies `nil`, exactly as an explicit `nil` would. All argument expressions are evaluated, including those whose results are discarded.

Fixed and variadic parameters are mutable local bindings. Parameter names must be distinct. Defining a parameter’s name again in the outermost scope of the function body is an error.

```veld
var calls = 0
def tick = fn()
    calls += 1
    return calls
end

def pair = fn(a, b)
    return [a, b]
end

def short = pair(10)               // [10, nil]
def long = pair(10, 20, tick())    // [10, 20]
// calls is 1.
```

Reassigning a parameter leaves the caller’s binding unchanged. A function can modify a shared list or map through the parameter. Updating a vector parameter changes the local copy.

```veld
def move = fn(pos, log)
    pos.x += 1
    log.last = pos
end

def start = {4, 8}
def history = {}
move(start, history)

// start is {4, 8}. history.last is {5, 8}.
```

### Variadic parameters

A function may have one variadic parameter, written `name...`. It must come last and may be the only parameter.

The variadic parameter receives a fresh mutable list of the remaining arguments in order, including explicit `nil` values. If no arguments remain, the list is empty. A function without a variadic parameter discards excess arguments.

[Spreading](#spreading) expands lists into positional arguments in both source and native calls. Expansion occurs before arguments bind to parameters. The variadic list is independent of the lists spread at the call site.

```veld
def collect = fn(first, rest...)
    return [first, rest]
end

def a = collect()                        // [nil, []]
def b = collect(1, nil, 3)               // [1, [nil, 3]]
def c = collect([1, 2]..., 3, [4]...)    // [1, [2, 3, 4]]
```

### Return

`return expr` exits the current function with the value of `expr`. A bare `return` and reaching the end of the body both yield `nil`. A return outside a function is an error.

A return must be the final statement of its immediate body. A return inside a branch or loop may be followed by statements outside that branch or loop. A newline after `return` still allows an expression on the following line.

```veld
def divide = fn(a, b)
    if b == 0
        return [nil, "division by zero"]
    end
    return [a / b, nil]
end

def result = divide(6, 2)          // [3.0, nil]
def [value, err] = divide(6, 0)    // value is nil, err is "division by zero"
```

Both calls return one list. The second definition [destructures](#destructuring) that list.

### Closures

A function can capture an outer binding visible where the function literal occurs. The binding keeps its original mutability and stays live after the enclosing function returns. Closures that capture the same binding observe each other’s assignments.

```veld
def make_counter = fn()
    var count = 0
    def read = fn()
        return count
    end
    def advance = fn()
        count += 1
    end
    return {read: read, advance: advance}
end

def a = make_counter()
def b = make_counter()
a.advance()

def first = a.read()     // 1
def second = b.read()    // 0
```

Each call to `make_counter` creates a separate `count`. The two functions created during one call share that call’s binding.

### Recursion

A function uses the same visibility rules for its own name as for any other name. In `def f = fn() ... end`, the new `f` is outside the scope of the initializer. A reference to `f` in the body resolves to a visible outer binding if one exists. Otherwise it is an error.

A prior `var` definition makes the binding available for capture. Assigning the function to that binding enables recursive calls.

```veld
var factorial

factorial = fn(n)
    if n == 0
        return 1
    end
    return n * factorial(n - 1)
end

def result = factorial(5)    // 120
```

Mutually recursive functions can capture previously declared bindings in the same way. Each call through a captured binding uses its current value.

## Control flow

Conditionals, switches and loops are statements. Each ends with `end`. A body may be empty.

### If

An `if` tests conditions in source order using [truthiness](#nil-and-booleans). The first true condition selects its branch. If every condition is false, the optional `else` branch runs. Each branch has a separate child scope.

```veld
def status = fn(hp)
    if hp <= 0
        return "dead"
    else if hp < 25
        return "wounded"
    else
        return "healthy"
    end
end
```

An `else if` continues the same conditional. One `end` closes the entire chain.

### Switch

With a subject, `switch` evaluates the subject once. Each case expression is compared with that value using [equality](#equality-and-ordering).

```veld
def classify = fn(command)
    switch command
        case "q", "quit": return "exit"
        case "h", "help": return "help"
        else: return "unknown"
    end
end
```

Without a subject, `switch` tests the truthiness of each case expression.

```veld
def sign = fn(x)
    switch
        case x < 0: return -1
        case x > 0: return 1
        else: return 0
    end
end
```

Each `case` has one or more alternatives. Both forms examine cases in source order and alternatives within a case from left to right. The first match ends the search immediately. Only the selected body executes. A matching empty branch completes the switch.

```veld
var tests = 0
def probe = fn(n)
    tests += 1
    return n
end

switch probe(2)
    case probe(1), probe(2), probe(3):
    else: tests = 0
end

// tests is 3. The subject and the first two alternatives ran.
```

If no case matches, execution enters the final `else:` branch if present or continues after `end`. A switch may have no branches. It still evaluates its subject if present.

Each branch has a child scope. A switch inside a loop leaves the targets of `break` and `continue` unchanged. A `return` exits the enclosing function.

### Conditional loops

A conditional `for` evaluates its condition before every iteration. A falsey result ends the loop. The condition `true` permits an unconditional loop.

```veld
var n = 1
for n < 10
    n *= 2
end
// n is 16.
```

### Collection traversal

A traversal evaluates the expression following `in` once before the first iteration. The result must be a list or map. The number of targets determines which values each iteration receives.

| Collection | One target | Two targets, in order |
| --- | --- | --- |
| List | Item | Index, item |
| Map | Key | Key, value |

Each target may be a name or a [destructuring pattern](#destructuring). All names across the targets must be distinct. Reassigning an iteration binding changes only that binding. Modifying a shared list or map through it changes the collection itself.

#### List traversal

Indices run from zero up to, but excluding, the length at the start of traversal. Each iteration reads the current item at its index.

```veld
def items = [2, 4, 6]
var sum = 0

for i, item in items
    if i == 0
        items[1] = 10
    end
    sum += item
end

// The loop reads 2, 10 and 6. sum is 18.
```

Items appended beyond the initial range are skipped. Removal shifts later items. If a subsequent traversal index is out of bounds, reading it is an error.

#### Map traversal

Traversal visits live entries in unspecified order. Each iteration receives the [stored key](#map-keys) and, with two targets, the current value. Updating an existing value and deleting an existing entry are permitted.

```veld
def stock = {rope: 2, torch: 0}
for key, amount in stock
    if amount == 0
        stock[key] = nil
    else
        stock[key] += 1
    end
end

// stock contains only the entry rope: 3.
```

Adding a new entry during traversal is an error. Reinserting a deleted key counts as adding a new entry. This restriction applies through every reference to the map, including references used by called functions. Nested traversals are allowed. The restriction remains in force until all active traversals of that map have ended.

```veld
def stock = {rope: 2}
def alias = stock
for key in stock
    alias[key] = nil
    stock[key] = 1    // Error. This would reinsert the deleted key.
end
```

### Numeric traversal

`for i in start, limit, step` introduces one name. The start, limit and optional step expressions are evaluated once before traversal. Each must yield an `int`. The default step is `1`. A zero step is an error.

The start is inclusive and the limit exclusive. A positive step visits values less than the limit. A negative step visits values greater than the limit. If the start fails the corresponding comparison, the body never runs.

```veld
var total = 0
for i in 5, 0, -2
    total += i
end
// The loop visits 5, 3 and 1. total is 9.
```

Each iteration binds the current progression value. Reassigning the binding leaves the progression unchanged. If advancing would overflow the signed 64-bit range, traversal ends before that step.

```veld
def limit = 9223372036854775807
var visits = 0
for i in limit - 1, limit, 2
    visits += 1
end
// visits is 1.
```

### Loop scope

Each iteration creates a fresh child scope. Collection and numeric traversal introduce fresh mutable bindings there. The header expressions use the enclosing scope. The iteration bindings are visible only in the body.

Closures created in different iterations capture distinct bindings.

```veld
def by_index = {}
for i in 0, 3
    by_index[i] = fn()
        return i
    end
end

def first = by_index[0]()    // 0
def last = by_index[2]()     // 2
```

### Break and continue

`break` exits the nearest enclosing loop. `continue` skips the remainder of its current iteration. Both require an enclosing loop in the same function or file body. A function defined inside a loop cannot use either statement to control that outer loop.

## Modules

A source module consists of one file. Native modules use the same import syntax and qualified access as source modules.

### Imports

An `import` loads a module and introduces a namespace at file scope. Imports precede the file body. The path is a string literal. The default namespace name comes from the final component of the path. An explicit identifier before the path supplies the name instead.

```veld
import "tools/counter"
import second "tools/counter"
```

Both names refer to the same module instance. A namespace name must be a valid identifier distinct from all other namespaces and bindings in that file scope.

### Namespaces

A namespace serves only to qualify an exported name. Reading the namespace itself as a value or assigning to it is an error. Members resolve during compilation. A private or unknown member is an error.

A child scope may shadow the namespace. In the following function, `counter.value` accesses the argument’s map entry.

```veld
import "counter"

def read = fn(counter)
    return counter.value
end

def result = read({value: 7})    // 7
```

### Exports

A file may end with one `export` declaration. Omitting it keeps every binding private. A bare `export` exposes every binding defined at file scope in that module. A manifest exposes only the names it lists. It must name one or more distinct bindings defined at file scope in the module.

```veld
// counter.veld
var count = 0
def increment = fn()
    count += 1
    return count
end

export {count, increment}
```

Imported namespaces and bindings belonging to another module cannot appear in the manifest. A module may define and export its own binding initialized from an imported value.

### Exported bindings

An export exposes the binding itself, with its declared mutability. Each qualified read returns its current value. Ordinary and compound assignments through a namespace update the shared binding and require it to be mutable.

```veld
// main.veld
import "counter"
import other "counter"

def initial = counter.count
other.count = 10
def next = counter.increment()

// initial is 0. next, counter.count and other.count are all 11.

export {initial}
```

`initial` holds the value read when the definition ran. The exported function still sees the current `count`. Reassigning `counter.increment` would be an error because its defining module used `def`.

Exported lists, maps and functions keep their identity. Mutation of an exported collection is visible through every reference to it. Exported functions retain their captured bindings, including private ones.

### Module initialization

A source module processes imports in declaration order. Each imported module initializes its own dependencies and executes its body before the importing module proceeds to the next import. The importing module executes its body last.

A source module initializes once per instance. Repeated imports share the same instance and bindings, including imports under different names. Cyclic imports are errors.

## Errors

A compile-time error prevents the affected file’s body from running. Syntax, literal validity, binding and namespace resolution, and the placement of declarations and control statements are checked throughout the file, including in branches that never run and functions that are never called.

Duplicate definitions, references to undeclared names and direct assignments to immutable bindings are compile-time errors. The same checks apply to [qualified exports](#exported-bindings).

An error that depends on the values supplied to an operation occurs only when that operation executes. Examples include division by zero, an out-of-bounds index and a call to a non-function. A runtime error terminates execution.

```veld
if false
    def ratio = 1 / 0
end
```

The division never runs. Replacing `1 / 0` with an undeclared name would make the file fail to compile.

## Unresolved semantics

The following rules for module resolution remain open.

- How import paths resolve to modules and which module takes precedence when a path matches both a source module and a native module.
- How to derive a default namespace name when the final path component has an extension or is an invalid identifier.
- When different paths identify the same module instance and how long that instance is shared.
