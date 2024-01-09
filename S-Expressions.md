# Nil

Nil is a value that means "nothing", "no value", or "end".
It is represented as an empty parentheses: `()`.

# Atoms
Atoms are string literals.
There is no restriction of what string that they may represent.
Some examples of atoms are `123`, `xyz`, or `"hello world"`.

# Cons Cells
A cons cell is a tree/list primitive with a head and a tail.
A simple cons cell can be represented with two elements in parentheses: `(a b)`.
More complex cons cells can be declared implicitly: `(a b c d)`.
`(a b c d)` is equivalent to `(((a b) c) d)`.