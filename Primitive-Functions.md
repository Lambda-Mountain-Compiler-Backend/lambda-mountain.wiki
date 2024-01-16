Primitive functions are features that must be present on all platforms for the bootstrap compiler to function.

# `==` equality comparison

The binary equality operator compares two terms and returns `True` if they are lexically equivalent atoms,
otherwise it returns `()` nil.

# `not` negation operator

The unary negation operator returns `True` if the argument is `()` nil,
otherwise it returns `()` nil.

# `head` cons operator

The unary head operator returns the head of a cons cell.
If the argument is not a cons cell then it returns `()` nil.

# `tail` cons operator

The unary tail operator returns the tail of a cons cell.
If the argument is not a cons cell then it returns `()` nil.