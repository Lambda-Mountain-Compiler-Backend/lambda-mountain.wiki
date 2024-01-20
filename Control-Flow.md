# If Statements

The simplest control flow operator may be the humble if expression.
`if` is a ternary operator, accepting three arguments.

```λ☶
f := λx. if (== x 123) 456 789;
```

# Pattern Matching

LM supports a fairly robust form of pattern matching on expressions.
Any expression may be symbolically destructured by its shape and literal values.

```λ☶
f := match (A 1 (2 3)) (
   ()
   ((A x (2 y)) (x y))
);
```

# While Loop

While loops permit efficient repetition of an operation.

```λ☶
f := while condition do_something;
```