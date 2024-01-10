
# Unused Value Elimination

If a value is determined as entirely inconsequential, then it may be elided entirely.
Usually this happens in pure functional code where part of a value is not used.

# Tail Block Pattern

Taking advantage of Unused Value Elimination it is possible to create nice block style code with a simple call to the tail function.

```λ☶
f := λ. tail(
   (side effect 1)
   (side effect 2)
   (return value)
);
```