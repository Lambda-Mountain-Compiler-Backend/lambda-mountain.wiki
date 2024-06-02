LM may seem at first to be object-oriented to a great extent.
This is half intentional and half subtly incorrect.
LM has no object model, unless you are referring to categorical objects.
LM has no class model, unless you are referring to set-theoretical classes.
LM has no inheritance model, unless you make one.

LM is just an assembler with some mathematical abstractions.
If an abstraction is not able to model the entirety of its domain, no more no less, then it should be corrected in that.

### What does LM natively support?

LM Supports Discriminated or Undiscriminated Structs and Unions.
This may look like an inheritance model at first glance, however it is truly only a data representation.
The standard inheritance "Diamond Problem" is a good example that demonstrates the difference.

The *Diamond Problem* is an inheritance problem where a class becomes the subclass of two conflicting superclasses.
This is considered a hard error in many languages.

```
    A
   / \
  B   C
   \ /
    D
```

In LM all subtype relationships can be expanded into plural type notation.

```
A
A+B
A+C
A+B+C
```

In this case all type signatures and representations are unambiguous so there is no error here.
Possibly there could be some unresolved ambiguity in method resolution but that is a separate issue.

### What does LM not support?