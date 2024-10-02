Functional Programming is supported within the compiler internals based on the semantics of **System F<: with Specialization**.
When using functional programming in applied contexts it often becomes necessary to use a variety of data structures that may have runtime costs.

# Closures

* Open [Data Representation for Closures](https://github.com/andrew-johnson-4/lambda-mountain/issues/341)
* Open [Calling Convention for Higher Order Functions](https://github.com/andrew-johnson-4/lambda-mountain/issues/550)

# Evaluation Order

LM is not explicitly eager or lazy, it just generates code to follow whatever pattern you ask for.
The compiler itself is eager, but that doesn't mean your code needs to be the same.

# Gradual Typing

* [Implicit Coercions](https://github.com/andrew-johnson-4/lambda-mountain/issues/772)
- Implicit Coercions could be used to implement Gradual Typing.

