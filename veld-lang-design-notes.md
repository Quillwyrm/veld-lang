# Veld Language Design Notes

Design questions and deferred surface. The language reference describes the current baseline.

## Maps

Explore map pattern shorthand.

```veld
def {name, hp} = player      // {name: name, hp: hp}
```

## Vectors

Explore multi-component swizzles for reading and assignment, including ordering and repeated components (`v.xy`, `v.yx`, `v.xx`, `v.rgb`).

## Operators and Literals

- Compare `and`, `or`, `not` with `&&`, `||`, `!`. Boolean result and short-circuit semantics are specified in the reference.
- Explore string concatenation using `..` or overloaded `+`. String interpolation is deferred.
- Bitwise operators are deferred but remain on the table.
- Explore backtick-delimited raw strings, as in Kiln, with no escape processing and support for literal newlines.

String indexing is omitted for now. Byte, code point, and grapheme indexing have different semantics; explicit string operations can cover these needs.

## Bindings and Assignment

Explore multiple definitions under one keyword (`def x = 1, y = 2`).

Explore multiple assignment (`x, y = y, x`) without introducing multiple-return semantics.

`_` remains an ordinary identifier for now. A dedicated discard target may be explored if ignoring intermediate pattern elements proves useful. Existing list patterns already permit ignoring excess items (`def [data] = result`).

## Functions

- Explore allowing a function literal that directly initializes an identifier to capture the binding being introduced. This would allow self-recursion through an immutable binding. The current form uses a prior `var` definition.
- Default parameters: deferred. Omitted arguments receive `nil`; ordinary `??` expressions provide defaults for now.
- Parameter destructuring: consider accepting ordinary binding patterns in parameter lists, e.g. `fn([x, y])`.

The reference establishes permissive argument binding, variadic parameters, argument and list literal spreading, and single-value returns.

## Control Flow

Explore alternative keywords for `switch`, including `when`. The reference establishes value and conditional selection with `case` branches.

Conditional expressions are deferred. Control flow remains statement-only in the current reference.

### Standalone Blocks

A standalone lexical block is deferred. `if true` already introduces an independent child scope. If dedicated syntax proves useful, consider `begin ... end`. Constant-condition elimination could remove the runtime overhead of `if true`.

## Comments

The reference retains `//` for line comments. `#` and `;` remain possible alternatives. Block comments are deferred until much later, if needed.

## Modules and Core Surface

The reference establishes file-based modules, file-scope imports and exports, statically resolved namespaces, live exported bindings that retain their declared mutability, and once-per-instance initialization.

- Specify import path resolution, including relative and absolute paths, source extensions, and any directory conventions.
- Specify default namespace derivation for paths with extensions or invalid identifier components.
- Specify module identity and cache lifetime, including equivalent paths to the same file.
- Specify native module registration, lookup, and precedence relative to source modules.

The builtin and core-module surface will be designed separately. Calls in language-reference examples do not establish a library contract.

## Grammar and Semantic Contracts

The language grammar specifies source forms, expression and statement boundaries, adjacency, and contextual restrictions. Validate its recognition rules against composed source forms.

Specify runtime error behaviour and the host-facing execution contract.

The grammar must remain free-format. Newlines are whitespace, subject to the adjacency rules in the reference. Earlier language implementations are references, not implicit specifications.
