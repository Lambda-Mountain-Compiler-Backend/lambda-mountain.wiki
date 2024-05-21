Fragments are the main data structure in the compiler used to represent output code objects as they are rendered.
A Fragment is modelled as a map from Strings to S-Expressions.
Fragments are available transparently to the type-system, compiler, AND the programmer.
Fragments may be used to model a wide variety of code objects, so the data structure is fundamentally dynamic.
Dynamic pattern matching is then used by the rest of the compiler to manipulate these Fragments.
Functions that manipulate Fragments are also be exposed to the programmer within the rendering context.
This interplay between dynamic and static objects creates the fundamental compilation unit throughout the entire compilation process.

### Declaring a Fragment Type

```
fragment type Reg8 ...;
fragment type Reg16 ...;
fragment type Reg32 ...;
fragment type Reg64 ...;
```