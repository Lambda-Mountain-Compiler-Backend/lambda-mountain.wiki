The compiler is built primarily around two functions: `eval-soft` and `eval-hard`.

### eval-soft

`eval-soft` normalizes an expression.
The evaluation must be referentially transparent.
The order of evaluation should be inconsequential.

### eval-hard

`eval-hard` evaluates an expression with no restrictions.
The evaluation is eager.

### mutate-ast

`mutate-ast` is a function that exposes primitive transformations of the AST.

Current features built on top of this include:
* the hygienic macro system
* the parametric polymorphism system