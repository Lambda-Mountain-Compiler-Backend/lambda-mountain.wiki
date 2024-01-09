
# Desugared Functions

A function may be declared without any arguments.
This does not mean that the function accepts no arguments,
but rather that the function does not specify what arguments that it accepts.
This is similar to the the concept of variable arguments from other languages.

```λ☶
f := λ. 123;
```

# Sugared Functions

When arguments to a function are specified, the function will expect that number and type of arguments.

```λ☶
f := λx y z. z;
```