`compile.lm` defines how AST expressions are to be transformed in order to produce intermediate fragments.

### `compile-expr`

The `compile-expr` function accepts a context list of atom/term bindings and a term.
The function returns the intermediate fragment resulting from compilation of the input term under this given context.