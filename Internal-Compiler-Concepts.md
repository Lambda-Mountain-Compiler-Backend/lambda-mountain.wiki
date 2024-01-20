The compiler is built primarily around two functions: `eval-soft` and `eval-hard`.

### eval-soft

`eval-soft` normalizes an expression.
The evaluation must be referentially transparent.
The order of evaluation should be inconsequential.

### eval-hard

`eval-hard` evaluates an expression with no restrictions.
The evaluation is eager.