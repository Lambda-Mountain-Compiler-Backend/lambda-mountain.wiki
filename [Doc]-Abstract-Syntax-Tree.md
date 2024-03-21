The `ast.lm` module defines an Abstract Syntax Tree type and some related convenience functions.

### The `Term` Type

AST Terms are mostly simple lambda calculus terms.
There is an exception made for Lambda left-hand-sides to allow for some destructuring.

```
type Term (App( Term Term ))
        | (Literal Atom)
        | (Variable Atom)
        | (Lambda( LHS Term ))
        | (Ascript( Term Type ));
```

### The `Type` Type

Types are nominal identifiers for types.

```
type Type (Constructor( Atom List<Type> ))
        | (Tuple( List<Type> ))
        | (Arrow( Type Type ))
        | (And( List<Type> ));
```

### The `LHS` Type

The LHS type defines left-hand-sides that can fit into lambdas or patterns.

```
type LHS (Deconstructor( Atom List<LHS> ))
       | (Literal( Atom ))
       | (WithBinding( Atom LHS ))
       | (Wildcard);
```

### The `TopLevelTerm` Type

Top-level Terms have a larger amount of diversity but is still relatively simple.

```
type TopLevelTerm (Type( Type List<TypeCase> ))
                | (GlobalBinding( Atom Term ))
                | (GlobalExpression( Term ));
```

### The `TypeCase` Type

Type-cases define constructors for a type.

```
type TypeCase ( (: case-name Atom) , (: case-parameters List<(Atom?,Type)>) );
```