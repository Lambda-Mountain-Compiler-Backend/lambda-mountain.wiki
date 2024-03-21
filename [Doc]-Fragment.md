The `fragment.lm` module defines the shape and limited interpreted context used in fragments.
Fragments have their own type definitions, however fragments also have an associated interpreted context.
Below are some functions and forms that are available within these special evaluation contexts.

Here is an example fragment that defines a generic `mov` semantic for sized local variables.
```
mov := λ(: src LocalVariable+Sized<size>)(: dst LocalVariable+Sized<size>). (: (
   (.program ( for byte-offset in (range 0 size) (
      \t 'movb \s (+ byte-offset (.offset-from-base-pointer src)) \[ '%rbp \] , \s '%al \n
      \t 'movb \s '%al , \s (+ byte-offset (.offset-from-base-pointer dst)) \[ '%rbp \] \n      
   )))
) Nil);
```

### `range`

The range function takes a low and high index integer and returns a List of Integers within that range.