Primitive functions are features that must be present on all platforms for the bootstrap compiler to function.

### `eq` equality comparison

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

### `clone-rope` data operator

The unary clone-rope operator copies all atoms present in an expression into a new single atom.

### `foreach-atom` iteration operator

The binary foreach-atom operator applies an expression to all atoms present in an expression.

### `foreach-char` iteration operator

The binary foreach-char operator applies an expression to all characters of all atoms present in an expression.

### `include-file` packaging directive

The include-file directive moves a file that exists during build time into an atom that will be available at runtime.

### `load-file` file system system call

The load-file operator reads a file from the file system at runtime and moves the contents into an atom.

### `write-file` file system system call

The write-file operator writes data to a named file.

### `argv` get argument vector

The argv command returns a list of arguments supplied to this program.

### `dump-i` integer to string conversion

The dump-i operator turns the integer value of `$_` into an atomic string representation.

### `inc` integer increment

The inc operator increments the integer value of `$_`.

### `dec` integer decrement

The dec operator decrements the integer value of `$_`.

### `print-s` output function

The print-s output primitive formats an S-Expression to be displayed on standard output.