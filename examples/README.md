# Veld examples

These programs illustrate the current language design. Veld has no implementation
or defined standard library here, so the examples expose results as exported
bindings instead of assuming an output function.

- `player.veld`: maps, vectors, mutation, functions, and conditionals.
- `inventory.veld`: map traversal, missing values, and a structured result.
- `statistics.veld`: vector traversal, variadic arguments, and spreading.
- `closures.veld`: captured state and recursion.
- `commands.veld`: switches, loops, and control flow.
- `modules/main.veld` and `modules/counter.veld`: imports and shared bindings.

Comments beside result bindings show the intended values. Module path resolution
is still a design decision, so the module example assumes `"counter"` resolves
to the neighbouring `counter.veld`.
