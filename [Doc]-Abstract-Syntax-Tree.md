The `ast.lm` module defines an Abstract Syntax Tree type and some related convenience functions.

### The `Term` Type

AST Terms are mostly simple lambda calculus terms.
There is an exception made for Lambda left-hand-sides to allow for some destructuring.

```
type Term (App( Term Term ))
        | (Literal Atom)
        | (Variable Atom)
        | (Lambda( LHS Term ));
```
