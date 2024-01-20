LM tries to implement the Simply Typed Lambda Calculus with only several additions or modifications.

### Globally Bound Identifiers

To make programs easier to read, LM introduces the concept of globally bound identifiers.
Globals are attached with the walrus `:=` operator and separated by a semicolon `;`.

```
f := x;
a := b
```

### Sometimes Application is not Application

Application of bound functions follows the standard syntax.

```λ☶
f (g x)
```

Application of anonymous functions also follows the standard syntax.

```λ☶
(λy. y y) x
```

There is however a non-standard syntax when a function is returned as a value of an expression then applied.

```λ☶
(f x) y
```

is equivalent to 
```λ☶
(cons (f x) y)
```

This change is created as a small convenience for the parser and the programmer.