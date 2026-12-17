# Veld Language Grammar

This document describes the syntax of Veld. The language reference specifies the semantics of the source forms defined here.

## Metasyntax Notation

This grammar uses Wirth Syntax Notation:

- `name = expression.` defines a production called `name`.
- `.` ends a production.
- Unquoted names refer to other productions.
- `"text"` denotes literal source text.
- `"""` denotes a double quote character.
- `"\t"`, `"\r"`, and `"\n"` denote tab, carriage return, and newline characters.
- `a b` means `a` followed by `b`.
- `a | b` means either `a` or `b`.
- `[a]` means zero or one `a`.
- `{a}` means zero or more `a`.
- `(a)` groups grammar terms.
- `"a".."z"` denotes any character in the inclusive range from `"a"` to `"z"`.

## Lexical Elements

Whitespace and comments separate tokens. Newlines are whitespace, and indentation has no grammatical meaning. Adjacency is specified under Expressions.

```ebnf
whitespace = " " | "\t" | "\r" | "\n".

lineComment = "//" {commentCharacter}.
```

`commentCharacter` is any source character except carriage return or newline. A line comment may end at the end of the file.

Tokens use the longest matching spelling. The ellipsis `...` is a single token distinct from `.`. Whitespace and comments may occur between tokens except where adjacency is required.

The following words are reserved and cannot be used as identifiers:

```text
nil true false
def var fn return
if else switch case for in end
break continue
and or not
import export
```

Builtin names are ordinary identifiers.

```ebnf
ident = (letter | "_") {letter | "_" | digit}.

letter = "A".."Z" | "a".."z".

digit = "0".."9".
```

An `ident` must not match a reserved word.

```ebnf
numberLiteral = intLiteral | floatLiteral.

intLiteral = decimalInt | hexInt.

decimalInt = "0" | nonZeroDigit {digit}.

hexInt = "0x" hexDigit {hexDigit}.

floatLiteral = decimalInt "." digit {digit}.

nonZeroDigit = "1".."9".

hexDigit = digit | "A".."F" | "a".."f".
```

A numeric literal cannot be immediately followed by a letter, digit, or underscore.

```ebnf
stringLiteral = """ {stringCharacter | escapeSequence} """.

escapeSequence = "\" ("n" | "r" | "t" | "\" | """).
```

`stringCharacter` is any source character except double quote, backslash, carriage return, or newline. Escape sequences are the five forms specified above.

## Expressions

`expr` describes a value-producing expression. A chain consists of a primary expression followed by zero or more calls, indexed accesses, or dot accesses.

```ebnf
expr = unaryExpr {binaryOp unaryExpr}.

unaryExpr = unaryOp unaryExpr | chainExpr.

chainExpr = primaryExpr {postfix}.

primaryExpr =
    ident |
    basicLiteral |
    groupedExpr |
    fnLiteral |
    listLiteral |
    vecLiteral |
    mapLiteral.

groupedExpr = "(" expr ")".

postfix = callPostfix | accessPostfix.

accessPostfix = indexPostfix | fieldPostfix.

callPostfix = "(" [valueList [","]] ")".

indexPostfix = "[" expr "]".

fieldPostfix = "." ident.

basicLiteral =
    "nil" |
    "true" |
    "false" |
    numberLiteral |
    stringLiteral.

listLiteral = "[" [valueList [","]] "]".

vecLiteral = "{" expr "," expr ["," expr ["," expr]] [","] "}".

mapLiteral = "{" [mapEntryList [","]] "}".

mapEntryList = mapEntry {"," mapEntry}.

mapEntry = mapKey ":" expr.

mapKey = ident | "[" expr "]".

fnLiteral = "fn" "(" [paramList [","]] ")" body "end".

paramList = ident {"," ident} ["..."].

valueList = valueItem {"," valueItem}.

valueItem = expr ["..."].

exprList = expr {"," expr}.

identList = ident {"," ident}.

binaryOp =
    "+" | "-" | "*" | "/" | "%" |
    "==" | "!=" | "<" | "<=" | ">" | ">=" |
    "and" | "or" | "??".

unaryOp = "-" | "not".
```

A parameter list may mark its final identifier with `...`. Call argument lists and list literals use `valueList`, in which any expression may be followed by `...`. The ellipsis is contextual syntax and is not an expression operator.

### Precedence and Associativity

Expression grouping follows the precedence and associativity in the following table, from highest to lowest:

| Operators | Associativity |
| --- | --- |
| Calls, indexed access, dot access | Left to right |
| `-` (unary), `not` | Right |
| `*`, `/`, `%` | Left |
| `+`, `-` (binary) | Left |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | Non-associative |
| `and` | Left |
| `or` | Left |
| `??` | Right |

Higher-precedence operations bind more tightly than lower-precedence operations. Operations at the same precedence group from the left or right according to their associativity. Parentheses override precedence and associativity.

Comparison operators are non-associative. Comparisons separated by lower-precedence operators are independent.

```veld
2 + 3 * 4       // 2 + (3 * 4)
a - b - c       // (a - b) - c
a ?? b ?? c     // a ?? (b ?? c)
a < b < c       // error
a < b == c      // error
a < b and b < c // valid
(a < b) == c    // valid syntax
```

### Adjacency

The opening parenthesis of a call and the opening bracket of indexed access must immediately follow the preceding expression. A dot access requires adjacency on both sides of `.`. These rules apply to each operation in a chain. The ellipsis has no adjacency requirement with the preceding identifier or expression.

### Expression Boundaries

Expressions consume their continuations according to the precedence and adjacency rules. An expression ends when the following tokens do not continue it or when its enclosing production requires a delimiter. A newline alone does not end an expression.

A chain consumes every following postfix operation permitted by the adjacency rules, including when the chain occurs in a call statement or assignment target. An adjacent call or index postfix cannot instead begin a new statement.

## Destructuring

```ebnf
bindingTarget = ident | pattern.

pattern = listPattern | mapPattern.

listPattern = "[" bindingTarget {"," bindingTarget} [","] "]".

mapPattern = "{" mapPatternEntry {"," mapPatternEntry} [","] "}".

mapPatternEntry = patternKey ":" bindingTarget.

patternKey = ident | "[" patternKeyLiteral "]".

patternKeyLiteral =
    stringLiteral |
    ["-"] numberLiteral |
    "true" |
    "false".
```

Patterns contain at least one target. Nested patterns use the same productions.

## Statements and Bodies

```ebnf
body = {stmt} [returnStmt].

stmt =
    definition |
    assignStmt |
    compoundAssignStmt |
    callStmt |
    ifStmt |
    switchStmt |
    forStmt |
    breakStmt |
    continueStmt.

definition =
    "def" bindingTarget "=" expr |
    "var" ident ["=" expr] |
    "var" pattern "=" expr.

assignStmt = assignTarget "=" expr.

compoundAssignStmt = assignTarget compoundAssignOp expr.

assignTarget = ident | primaryExpr {postfix} accessPostfix.

compoundAssignOp = "+=" | "-=" | "*=" | "/=" | "%=".

callStmt = primaryExpr {postfix} callPostfix.

ifStmt =
    "if" expr body
    {"else" "if" expr body}
    ["else" body]
    "end".

switchStmt = "switch" [expr] {switchBranch} [switchElse] "end".

switchBranch = "case" exprList ":" body.

switchElse = "else" ":" body.

forStmt = "for" (expr | collectionFor | numericFor) body "end".

collectionFor = bindingTarget ["," bindingTarget] "in" expr.

numericFor = ident "in" expr "," expr ["," expr].

returnStmt = "return" [expr].

breakStmt = "break".

continueStmt = "continue".
```

Bodies may be empty. A return, if present, is the final statement of its immediate body.

An assignment target is an identifier or a chain ending in indexed access or dot access. A call statement is a chain ending in a call.

An `else` immediately followed by `if` introduces the next conditional branch of the same `if` statement.

A `for` header containing `in` after one or two binding targets uses traversal syntax. A comma after the collection expression introduces numeric traversal, which requires a single identifier target. Other `for` headers use conditional syntax.

## Source Files

```ebnf
sourceFile = {importStmt} fileBody [exportStmt].

fileBody = {stmt}.

importStmt = "import" [ident] stringLiteral.

exportStmt =
    "export" |
    "export" "{" identList [","] "}".
```

Imports precede the file body. An export, if present, follows the file body. An explicit export manifest contains at least one name.

## Contextual Rules

The following restrictions depend on enclosing constructs, binding resolution, or literal values:

- A definition introduces distinct names in its current scope. The same rule applies to parameter lists and the combined binding targets of a traversal.
- Names resolve to visible bindings. Initializers and function literals follow the ordered visibility rules in the language reference.
- Assignment and compound assignment require a mutable binding, a list item, a map entry, or a component of a vector stored in one of those locations. A qualified binding retains its declared mutability.
- A `return` is valid only within a function body, including bodies nested within that function.
- A `break` or `continue` requires an enclosing loop within the same function body or file body.
- Map pattern keys must be distinct according to map key equality.
- Integer literals must fit the signed 64-bit range. The magnitude of the minimum signed integer is permitted directly after unary `-`.
- Imported namespace names must be valid identifiers and must be distinct from other namespaces and bindings in the same file scope.
- A namespace name is used to qualify an exported binding. A qualified member must exist and be exported by that module.
- An explicit export manifest names distinct bindings defined at file scope in the current module.

The language reference specifies runtime value requirements, evaluation, scope, mutation, and module loading semantics.
