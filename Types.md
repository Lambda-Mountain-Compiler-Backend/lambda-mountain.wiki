### Function Types

Typed functions can be declared with ascription notation for the arguments.

```
f := λ(: x X). x;
f := λ(: y Y). y
```

When a function is applied that has multiple candidates, the appropriate candidate will be chosen based on the inferred type of arguments.

```
(f y)
```

### Data Types