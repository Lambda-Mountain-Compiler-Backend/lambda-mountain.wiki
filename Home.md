λ☶ (pronounced Lambda Mountain) is a compiler backend.
It is a typed fragment assembler, which means it *could* generate machine code, but right now the only backend targets GNU Assembler.

### Dependencies
* PunC provides a Term System
* Relog provides a Type System

### Syntax

```
this-is-an-untyped-binding := λx y z. (x z) (y z)

this-is-a-typed-binding := λ(: x X)(: y Y)(: z Z). (XYZ x y z)
```