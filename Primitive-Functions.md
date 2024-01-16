Primitive functions are features that must be present on all platforms for the bootstrap compiler to function.

### `==` equality comparison

The binary equality operator compares two terms and returns `True` if they are lexically equivalent atoms,
otherwise it returns `()` nil.

### `not` negation operator

The unary negation operator returns `True` if the argument is `()` nil,
otherwise it returns `()` nil.

### `head` cons operator

The unary head operator returns the head of a cons cell.
If the argument is not a cons cell then it returns `()` nil.

### `tail` cons operator

The unary tail operator returns the tail of a cons cell.
If the argument is not a cons cell then it returns `()` nil.

### `print-s` output operator

The unary print-s operator sends the formatted argument to standard output.

### `clone-rope` data operator

The unary clone-rope operator copies all atoms present in an expression into a new single atom.

### `foreach-atom` iteration operator

The binary foreach-atom operator applies a function to all atoms present in an expression.

### `foreach-char` iteration operator

The binary foreach-char operator applies a function to all characters of all atoms present in an expression.

### `if` control flow operator

The ternary if operator returns one of two values conditioned on the first argument.