λ☶ (pronounced Lambda Mountain) is a compiler backend.
It is a typed fragment assembler, which means it *could* generate machine code, but right now the only backend targets GNU Assembler.

### Dependencies
* PunC provides a Term System
* Relog provides a Type System

### Syntax

```
this-is-a-binding := λx y z. (x z) (y z)
```